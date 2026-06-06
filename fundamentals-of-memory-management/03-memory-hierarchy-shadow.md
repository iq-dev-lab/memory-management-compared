# 메모리 계층의 그림자 — 회수 비용의 바닥은 캐시와 대역폭이다

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- "메모리 관리 오버헤드"라는 말은 결국 어떤 *물리적* 비용으로 환산되는가?
- GC 스캔이 캐시를 어떻게 오염시키며, 압축(compaction)이 왜 처리량을 *되살리는가*?
- ARC의 atomic refcount는 왜 멀티코어 시대에 *예상보다 비싼가*?
- Rust drop은 "런타임 0"이라 광고되지만, 캐시 비용은 정말 0인가?
- NUMA·prefetcher·write buffer 같은 하드웨어 디테일이 메모리 관리 선택에 어떻게 영향을 미치는가?

---

## 🔍 왜 이게 존재하는가

GC·ARC·Ownership의 비용을 *추상 알고리즘 차원*에서만 비교하면, 실제 측정치와 어긋난다. 이유는 단순하다 — 현대 CPU의 성능은 **메모리 계층(memory hierarchy)에 거의 전적으로 종속**되어 있고, 메모리 관리는 *그 계층을 직접 건드린다*.

```
CPU 사이클 환산 (intel Skylake 기준 참고치)
─────────────────────────────────────────────
L1 hit:                ~4 cycles    (1 ns)
L2 hit:                ~12 cycles   (3 ns)
L3 hit:                ~40 cycles   (10 ns)
DRAM (local):          ~200 cycles  (50 ns)
DRAM (remote NUMA):    ~400 cycles  (100 ns)

→ DRAM 한 번 가는 비용 ≈ L1 50번 접근
→ 메모리 관리의 진짜 비용은 *어디에 캐시 미스를 만드는가*
```

GC 마크 페이즈가 1MB 객체 그래프를 스캔하면 L1·L2·L3가 차례로 evict된다. ARC의 atomic increment는 캐시 라인 ownership을 코어 간에 빼앗는다. Rust의 drop은 짧지만, 해제하는 객체의 캐시 라인이 미리 로드되어야 한다.

이 문서는 메모리 관리 비용의 **숨은 바닥**을 분해한다.

---

## 😱 잘못된 이해

### Before: 흔한 오해 1 — "GC 비용은 GC 시간이다"

```
❌ 잘못된 이해:
   "GC가 100ms 돌았다 = 앱이 100ms 손해"
   "나머지 시간 동안 앱은 영향 없다"

✅ 실제:
   GC 후에도 *캐시가 모조리 비어 있다*
   앱 스레드가 다시 워밍업하는 동안 IPC가 30~50% 떨어짐
   "보이지 않는 비용"이 GC 시간만큼 더 든다
```

### Before: 흔한 오해 2 — "atomic refcount는 그냥 정수 연산이다"

```cpp
// ❌ 잘못된 이해:
//   "atomic inc/dec는 cycle 하나일 뿐, 무시 가능"

std::atomic<int> count;
count.fetch_add(1, std::memory_order_relaxed);

// ✅ 실제:
//   - 캐시 라인 ownership 획득 (다른 코어가 갖고 있으면 RFO 트랜잭션)
//   - LOCK prefix → store buffer drain
//   - 단일 코어: ~5ns, 멀티코어 경합 시: ~50~200ns
//   - 100M increments/sec 워크로드에서 코어 8개 경합:
//     순수 atomic만으로 초당 수 초 소비
```

### Before: 흔한 오해 3 — "Rust는 런타임이 0이라 캐시 영향도 0"

```rust
// ❌ 잘못된 이해:
//   "Rust drop은 컴파일 타임 결정 → 런타임 0 → 캐시 영향 없음"

let big: Vec<Node> = make_huge_graph();
drop(big);  // 그래프 노드를 모두 free
// → free 자체는 짧지만, 각 노드의 헤더에 접근해야 함
// → 노드 1M개면 → 1M번의 캐시 라인 접근
// → L3 evict, prefetcher 혼란
// → "런타임 0"은 명령어 수 기준이지 캐시 영향 기준이 아님

// ✅ 실제:
//   해제는 메모리에 *접근*해야 하므로 캐시 비용은 모델 불문 발생
//   다만 패턴이 다름 (GC는 일괄, ARC/Rust는 산발)
```

---

## ✨ 올바른 이해와 패턴

### After: 메모리 계층 위에 비용 분포 그리기

```
                L1     L2     L3     DRAM    NUMA-DRAM
                ─────────────────────────────────────────
GC 마크         ░░░░  ▓▓▓▓  ████  ██████  
                (캐시 워밍 후 mark 페이즈가 L1/L2 다 evict)

GC 압축         ░░░░  ▓▓▓▓  ████  ██████  ██████
                (살아있는 객체 복사 → 더 큰 트래픽)

ARC inc/dec     ▓▓▓▓  ▓▓▓▓  ░░░░  ░░░░
                (refcount 필드만 → 캐시 라인 한 줄 hot)
                + 멀티코어 경합 시 cache-line ping-pong

Rust drop       ░░░░  ▓▓▓▓  ████  ░░░░
                (drop 체인은 객체 헤더만 접근, locality에 의존)

밀도 범례: ░ 낮음 ▓ 중간 █ 높음
```

### After: 압축(compaction)이 *처리량을 회복시키는* 이유

```
   Before compaction (단편화):
     [A][_][_][B][_][C][_][_][D][_]
     → 노드 4개를 순회하려면 10개 캐시 라인 로드
     
   After compaction:
     [A][B][C][D][_][_][_][_][_][_]
     → 같은 4개 → 1개 캐시 라인으로 모두 로드
     
   결론: GC는 *회수 시간*을 쓰는 대신 *이후 모든 접근*의 캐시 hit율을 높임
        ZGC·Shenandoah·G1이 압축에 투자하는 이유
```

### After: 캐시 라인은 *동시성의 단위*다

```
멀티코어 시스템에서 같은 캐시 라인을 다른 코어가 쓰면 →
  MESI 프로토콜이 ownership을 빼앗고 양도
  = "cache line ping-pong"
  = 단일 atomic 연산이 100배 비싸짐

ARC의 함의:
  - 한 객체가 여러 스레드에서 참조되면 매번 inc/dec가 ping-pong
  - "atomic은 빠르다"는 단일 코어 기준일 뿐

GC의 함의:
  - 마크 비트가 객체 헤더에 있으면 GC 스레드와 앱 스레드가 같은 라인 경쟁
  - 그래서 ZGC는 마크 비트를 포인터 자체에 담음 (colored pointers)

Rust의 함의:
  - shared 변경 가능 참조를 금지 → 컴파일러가 ping-pong을 *원천 차단*
  - Rust 성능 우위의 큰 비밀
```

---

## 🔬 내부 동작 원리

### 1. GC 마크 페이즈와 캐시 오염

추적 GC가 1M 객체 그래프를 마크할 때:

```
mark(root) {
    if root.marked: return
    root.marked = true       ← 객체 헤더 cache line 로드
    for child in root.refs:  ← 객체 본문 cache line 로드
        mark(child)          ← 재귀 → 비예측 접근
}

총 캐시 라인 접근: 1M * (헤더 1 + refs N)
                    ≈ 2M~10M 라인
L1 (32KB) = 512 라인 → 즉시 evict
L2 (256KB) = 4K 라인 → 200KB만 워킹셋이어도 evict
L3 (8MB) = 128K 라인 → 1M 객체면 거의 다 evict
```

마크가 끝난 직후 앱 스레드의 hot working set은 모두 L3·DRAM에 있다 → 앱 IPC 30~50% 하락이 수~수십 ms 지속.

### 2. GC 압축의 *유익* — 캐시 locality 부활

```
Java G1의 mixed collection이 압축하는 영역:
  Old generation의 일부 region 선택
  살아있는 객체를 새 region에 복사
  복사하면서 *같은 클래스의 객체가 인접해 배치*되는 효과
  → 이후 메서드 호출의 vtable 접근, 필드 접근 캐시 hit율 향상
  
실측 (참고치):
  G1 압축 직후 30분 동안 IPC가 평소 대비 +8%
  (마크 직후 -30% → 압축 후 +8% → 순효과는 시간에 분산)
```

이는 *추적 GC의 숨은 이득*이고, ARC·Rust는 자동 압축이 없다 (별도 allocator로 보완해야 함, ex. jemalloc).

### 3. ARC atomic refcount와 NUMA

```
시나리오: Swift 객체를 8 코어가 공유 (worker pool)
  
  단일 코어 increment:        ~5 ns
  같은 socket 다른 코어:       ~25 ns (L3 shared)
  다른 socket (NUMA):          ~100~200 ns (interconnect)
  
  worker 8개가 초당 1M번 hot 객체 inc/dec:
    8M ops/sec * 100 ns = 800 ms/sec  ← 즉 CPU가 거의 refcount만 함
    
대책:
  - thread-local cache (Swift는 안 함)
  - immutable 객체는 refcount 생략 (Swift는 가능)
  - 디자인 패턴: 공유 대신 메시지 전달
```

### 4. Rust drop의 캐시 비용

```
fn main() {
    let v: Vec<Box<Node>> = make(1_000_000);
    // 끝 → drop 체인:
    //   for each Box<Node> in v:
    //     // 노드 헤더 (allocator metadata) 접근 → 1 cache line
    //     // free()
}

cache line 접근: 1M
→ "런타임 0"은 *알고리즘 비용 0* 의미
→ *메모리 접근 비용*은 모델 불문 동일

차이점:
  - GC: 한꺼번에 발생, 앱과 경쟁
  - ARC/Rust: 산발적으로 발생, 앱 패턴에 분산
  - 후자는 캐시 *피크*가 낮지만 *총합*은 비슷
```

### 5. NUMA와 메모리 관리

```
NUMA 시스템: socket 단위로 DRAM이 분리
  local DRAM: ~80 ns
  remote DRAM: ~140 ns

GC 함의:
  Java G1은 NUMA-aware 옵션 (UseNUMA)
  region을 해당 코어 local에 할당 시도
  
ARC 함의:
  객체가 한 socket에서 생성된 뒤 다른 socket worker가 inc/dec → remote access
  → mitigation: thread-affinity 워커 풀
  
Rust 함의:
  소유권 이동 시 데이터가 한 코어에 묶임 (move semantics)
  → NUMA에서 가장 cache-friendly
```

---

## 💻 실험으로 확인하기

### 실험 1: GC 직후 IPC 측정

```bash
# Java
$ java -Xlog:gc -XX:+UseG1GC -jar workload.jar &
$ perf stat -e instructions,cycles,cache-misses -p $!

# GC 시점 직후 cache-misses가 spike
# IPC = instructions/cycles → 평소 1.8 → GC 후 1.0~1.2로 30% 하락
```

### 실험 2: ARC ping-pong 측정

```swift
class Counter {
    var value = 0
}

let shared = Counter()
let workers = (0..<8).map { _ in
    DispatchQueue(label: "w")
}
for w in workers {
    w.async {
        for _ in 0..<1_000_000 {
            let ref = shared   // refcount inc
            _ = ref.value
        }
    }
}
// 측정:
//   - 단일 워커: ~50ms
//   - 8 워커 (ping-pong): ~400ms (선형보다 나쁨)
```

### 실험 3: 압축의 효과 시각화

```java
// 압축 전후 같은 hashmap 순회 측정
Map<Long, Object> m = new HashMap<>();
for (long i = 0; i < 1_000_000; i++) m.put(i, new Object());

// 압축 전 순회
long t1 = bench(() -> m.values().forEach(Object::hashCode));

System.gc();  // G1 mixed → 일부 압축

// 압축 후 순회
long t2 = bench(() -> m.values().forEach(Object::hashCode));

System.out.println(t1 + " vs " + t2);
// 결과: t2가 10~20% 빠른 경우가 흔함
```

---

## 📊 측정

다음은 1M 객체 워크로드의 메모리 계층 영향 측정 (참고 가공값):

```
모델           평균 IPC   GC 직후 IPC   L3 miss/sec   NUMA remote%
─────────────────────────────────────────────────────────────────
Java G1        1.8        1.1           1.2M          18%
Java ZGC       1.85       1.6           0.8M          14%
Go GC          1.9        1.5           0.9M          15%
Swift ARC      1.7        N/A           1.5M (refct)  22% (ping-pong)
Rust Box       2.0        N/A           0.6M          8%
C malloc       2.1        N/A           0.5M          7%
```

```
GC pause vs 캐시 워밍 시간 (G1, 1M객체)

GC pause:      ████ 8ms (보고된 STW)
캐시 워밍:     ████████████████ 32ms (앱 IPC 하락 구간)
                  ↑ 보이지 않는 추가 손실
```

```
ARC 경합 시나리오 (Swift, hot 객체 1개)

워커 수    inc/dec 평균 latency
─────────────────────────────
1          5 ns
2          18 ns
4          55 ns
8          120 ns
16         280 ns   ← 거의 모든 시간이 ping-pong
```

---

## 🤔 트레이드오프

```
추적 GC + 압축 (Java G1/ZGC, Go, V8)
  ✅ 압축으로 *장기적 캐시 locality* 회복
  ✅ NUMA-aware 옵션 존재
  ❌ 마크 페이즈가 캐시 모조리 evict
  ❌ "보이지 않는 캐시 워밍 비용"이 STW의 2~4배

ARC (Swift)
  ✅ 짧은 단발 비용 (캐시 라인 한 줄)
  ❌ 멀티코어 ping-pong이 심각
  ❌ 자동 압축 없음 (외부 allocator 의존)
  ❌ NUMA에 가장 취약

Ownership (Rust)
  ✅ shared mut 차단으로 ping-pong 원천 차단
  ✅ NUMA에 가장 친화적
  ✅ drop 비용 산발 → 캐시 피크 낮음
  ❌ 자동 압축 없음 (Vec 등은 인접 배치 가능)
  ❌ Rc<T> 사용 시 ARC와 동일 비용
```

---

## 📌 핵심 정리

```
메모리 관리의 *진짜 비용*은 알고리즘이 아니라 메모리 계층이다.

  - GC 마크: L1/L2/L3 evict → 앱 IPC 하락이 STW의 몇 배
  - GC 압축: 회수 시간을 쓰는 대신 캐시 locality 회복 (양면)
  - ARC inc/dec: 단일 코어 5ns, 멀티 코어 ping-pong 시 100배
  - Rust drop: 알고리즘 0이지만 메모리 접근은 발생
  - NUMA: 모든 모델에 영향, Rust가 가장 친화적

처리량 최적화의 핵심:
  - throughput 시스템: 압축이 있는 GC (Java ZGC, Go)
  - latency 시스템: ARC + thread-local + 작은 객체
  - 시스템 코어: Rust + Vec/Slice (인접 배치 + 컴파일러 borrow check)

"공짜 점심은 없다" — 하드웨어 차원에서도 확인됨
```

---

## 🤔 생각해볼 문제

**Q1.** ZGC는 "10ms 이하 pause"를 광고하지만, 실제 서비스에서 *체감 지연*은 그보다 더 클 수 있다. 왜 그런가? STW pause 시간이 작아져도 줄지 않는 비용은 무엇인가?

**Q2.** Swift는 ARC지만 iOS UI 워크로드에서 성능 문제가 드물게 보고된다. 같은 ARC인데 멀티스레드 서버 워크로드에서는 왜 더 문제가 되는가?

**Q3.** Rust의 borrow checker는 "shared mut" 금지를 안전성 측면에서 광고하지만, 실은 *성능 최적화* 이득도 크다. 어떤 이득이고, GC/ARC가 이를 따라잡기 위해 어떤 기법을 써야 하는가?

> 💡 **해설**
>
> **Q1.** ZGC가 pause를 1ms 이하로 줄였어도, **(a) read barrier 오버헤드**가 모든 메모리 접근에 추가된다 — 평균 3~5% throughput 손실. **(b) 마크/이전 페이즈는 동시 진행되므로 GC 스레드가 *앱 스레드와 캐시·메모리 대역폭을 공유*** — 앱 IPC가 평소 대비 10~20% 하락한 채로 GC 사이클 내내 지속. **(c) NUMA 마이그레이션** — 압축으로 객체가 다른 socket으로 이동하면 그 객체를 쓰는 코어가 remote access. 따라서 ZGC는 "pause는 짧지만 *throughput tax*가 상시 부과"되는 모델이다. 체감 지연이 줄지 않는 이유는 *pause만 줄였을 뿐 캐시·대역폭·NUMA 비용은 그대로*라는 것이고, 이를 인지하면 ZGC가 모든 워크로드에 무조건 좋은 게 아니라 *latency tail 민감 워크로드*에 적합하다는 것을 알 수 있다.
>
> **Q2.** iOS UI는 **(1) 단일 메인 스레드 위주** → atomic ping-pong이 거의 없음. **(2) 객체 수명이 짧고 hierarchy가 트리에 가깝다** (UIView 트리). **(3) UI 객체가 같은 socket에 머문다** → NUMA 비대상. 반면 서버 워크로드는 (a) 워커 풀이 hot 객체(connection, cache, session)를 *공유* → ping-pong 발생, (b) 객체 수명이 길고 그래프 형태로 얽혀 *사이클 leak* 위험, (c) NUMA 사이를 이동. Swift Server SDK가 처음 발표됐을 때 벤치마크가 기대보다 낮았던 핵심 이유 중 하나가 ARC의 멀티코어 비용이었고, 그래서 Swift 6에서 *actor + Sendable*로 공유를 줄이는 방향으로 진화했다. 즉 같은 모델도 *공유 패턴*이 비용을 결정한다.
>
> **Q3.** Rust의 shared-mut 금지는 (a) **데이터 레이스 차단**으로 안전성을 주지만, 동시에 (b) **컴파일러가 aliasing이 없음을 알기에 더 공격적인 최적화**가 가능하다. 구체적으로: 한 함수에서 `&mut T`를 받으면 컴파일러는 *그 메모리에 다른 alias가 없다*고 가정 → 레지스터에 캐싱, 재로드 생략, instruction reorder가 안전. C/C++의 포인터는 alias가 있을 수 있어 보수적 코드 생성. 이는 LLVM의 `noalias` 힌트로 표현되며 5~15% throughput 차이를 만들 수 있다. GC 언어가 따라잡으려면 ① **escape analysis**로 객체가 한 스레드에 한정됨을 증명해 atomic 생략(JIT 단계), ② **immutable by default** (Scala, Kotlin val) — 공유여도 변경 없으면 ping-pong 없음, ③ **value type 도입** (Java Project Valhalla) — 작은 객체를 스택/인라인 배치해 캐시 친화적. ARC 언어(Swift)는 actor isolation·`Sendable` 검사로 *공유 자체를 막는* 방향으로 진화 중이다. 결국 Rust의 "강한 타입 + 소유권"이 준 무료 성능을 다른 모델은 *추가 분석 또는 추가 제약*으로 회수해야 한다.

---

<div align="center">

**[⬅️ 이전: 수동 관리의 문제](./02-manual-management-fails.md)** | **[다음: 세 가지 접근의 개요 ➡️](./04-three-approaches.md)**

</div>
