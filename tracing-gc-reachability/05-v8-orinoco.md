# V8 Orinoco — Scavenge와 Mark-Compact

> "브라우저는 16ms 안에 한 프레임을 그려야 한다. GC는 그 시간을 *훔치는 도둑*이다."

---

## 🎯 핵심 질문

- V8 Orinoco의 *Scavenge*와 *Mark-Compact*는 어떻게 협력하는가?
- 브라우저와 Node.js의 *워크로드 차이*가 V8 GC 설계에 어떻게 반영되었나?
- "Idle-time GC"는 무엇이며 왜 브라우저 특화 기능인가?
- V8은 왜 JVM처럼 GC 옵션이 다양하지 않은가?
- ARC/Rust 관점에서 V8 Orinoco를 어떻게 평가할 수 있는가?

---

## 🔍 왜 이게 존재하는가

V8의 GC는 *브라우저의 요구사항*에서 출발했다:

```
브라우저 프레임 예산:
  60fps = 16.67 ms / frame
  Layout + Paint + JS = 12 ms
  → GC pause < 4 ms 필요
  
큰 STW 한 번 = 화면 끊김 = 사용자가 알아챔
```

JVM의 큰 힙·긴 처리량 부하와 정반대 컨텍스트:
- 힙 크기: 보통 100MB 이하 (JVM은 GB)
- 객체 수명: 짧음 (UI 이벤트 핸들러)
- 우선순위: 절대적 지연 (사용자가 보는 시간)
- 멀티탭: 여러 V8 인스턴스가 한 시스템에서 경쟁

이게 *Orinoco*의 설계를 결정했다. Orinoco는 V8 GC의 코드네임이며, 다음 두 알고리즘의 조합이다:

```
힙 구조:
┌─[ New Space ]─┐  ┌──── Old Space ────┐  ┌─Large Obj─┐
   8~32 MB                              
   semi-space                           
   Scavenge GC                          Mark-Compact GC
   (Cheney's copying)                   (concurrent, incremental)
```

대조군:
- **JVM**: 큰 힙, 처리량 우선, 다중 GC 선택지.
- **Go GC**: 동시 mark-sweep, 세대 없음, 마이크로서비스 워크로드.
- **ART**: 모바일 제약, 배터리 우선.
- **ARC**: V8과 같은 *짧은 수명* 객체에 강함. 그러나 즉시 회수.
- **Rust**: V8 같은 dynamic 환경 자체가 없음. 정적 결정.

V8은 *짧은 수명 + 작은 힙 + 강한 지연 요구*라는 독특한 위치를 차지한다.

---

## 😱 잘못된 이해

### Before: 오해 1 — "JavaScript GC는 단순하다"

JavaScript는 동적 언어라 GC가 단순할 거라 생각하기 쉽다. 사실은 정반대다:

- *모든 객체가 동적* — 정적 type info 없이 GC가 layout 추론해야
- *Hidden class* 시스템과 GC가 얽힘
- *Closure*는 GC에 강한 압박 — 외부 스코프 참조 추적
- *WeakRef, WeakMap, FinalizationRegistry* 같은 API 노출

V8 GC는 코드 복잡도가 JVM HotSpot에 못지않다.

### Before: 오해 2 — "Node.js와 브라우저는 같은 V8을 쓰니 GC도 같다"

같은 *엔진*이지만 *튜닝과 보조 기능*이 다르다:
- 브라우저: idle-time GC, 다중 isolate, 메모리 압박 시 aggressive GC
- Node.js: 일관된 long-running 서버 패턴, idle-time 활용 어려움

`--max-old-space-size`, `--gc-interval` 같은 Node 플래그는 브라우저에 없다. 그리고 Node에서는 *큰 객체*(Buffer 등)가 일반적인 반면 브라우저에서는 드물다.

### Before: 오해 3 — "Scavenge는 그냥 작은 GC다"

Scavenge는 *전체 알고리즘 클래스*다 — Cheney's copying의 V8 구현체. New Space의 from/to를 매 minor GC마다 swap한다.

```
New Space:
  ┌──[ From ]──┐ ┌──[ To ]──┐
   살아있는 객체            (비어있음)
   
Scavenge 후:
  ┌──[ From ]──┐ ┌──[ To ]──┐
   (비어있음)                살아남은 객체

swap, 다음 라운드 반복
```

또한 객체가 *두 번 Scavenge 생존*하면 Old Space로 promote된다. 이게 generational hypothesis의 V8 적용.

---

## ✨ 올바른 이해와 패턴

### After: 그림 1 — Orinoco의 Major GC 페이즈

```
시간 ──────────────────────────────────────►

mutator:  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
                                              
Orinoco:  [root] [concurrent mark][STW finish][evacuate]
            ↑          ↓                ↑
        뿌리 스캔   백그라운드          압축
        (STW)      스레드              (incremental)

STW 비율:
  Major GC 총 시간: ~100ms (16GB 힙)
  STW 시간:        ~5ms (rest는 동시)
```

JVM ZGC와 유사한 *모든 페이즈 동시화* 방향. 다만 V8은 *load barrier* 대신 *write barrier* 위주 — JavaScript 객체 모델 차이.

### After: 그림 2 — Idle-time GC

```
브라우저 메인 스레드:
   16.67ms 프레임 예산
   ┌──[ JS ]──[ Layout ]──[ Paint ]──[ idle ]──┐
                                      ↑
                              여기서 GC 실행!

V8이 Chrome 스케줄러에게 묻기:
   "다음 vsync까지 얼마나 남았어?"
   응답: "5ms 남았어"
   V8: "5ms 안에 끝낼 GC만 해야지" → incremental marking
```

이 협력 모델은 *런타임-호스트 통합*의 사례다. Node에는 없다 — 항상 부하 상태이므로 idle 슬롯이 드물다.

---

## 🔬 내부 동작 원리

### 1. Scavenge (Minor GC)

```
Scavenge cycle:
  1. New Space의 from-space와 to-space swap
  2. Root에서 시작 — to-space로 copy
  3. Cheney scan/free 이중 포인터로 BFS
  4. 객체별 age++ 
  5. age >= 2 인 객체는 Old Space로 promote
  6. from-space는 buffer 다 비움 (다음 라운드 to-space)
```

비용: O(New Space의 살아있는 객체 수). 보통 1~5ms.

STW: 전체 Scavenge가 STW (V8 새 버전에서는 parallel scavenger 도입).

### 2. Mark-Compact (Major GC)

```
페이즈:
  Initial Mark (STW, ~1ms): root + young space의 old 참조
  Concurrent Mark (~50ms): 백그라운드 스레드, mutator와 동시
    → write barrier로 SATB 정보 수집
  Finalize Mark (STW, ~2ms): 남은 mark queue 처리
  Compact (incremental): 죽은 객체 공간을 비우고 살아있는 것 압축
```

JVM G1과 매우 비슷한 구조. 차이점:
- V8은 *모든 객체가 동적* → mark 비용이 크다
- V8 객체에는 hidden class 정보가 있어 layout 인식 가능

### 3. Write Barrier

V8의 write barrier는 두 가지 역할:
1. **Generational**: old → young 참조 추적 (다음 Scavenge에서 root)
2. **Incremental mark**: 동시 mark 중 mutator가 black → white 참조 만들 때 추적

```c
// V8 write barrier (개념)
void v8_store(HeapObject* obj, int offset, Object* val) {
    obj->slots[offset] = val;
    
    // generational
    if (in_old(obj) && in_new(val)) {
        remembered_set.add(obj, offset);
    }
    
    // incremental marking
    if (concurrent_marking_active && is_black(obj) && is_white(val)) {
        mark_queue.push(val);  // 또는 obj를 grey로
    }
}
```

비용: ~2-3 ns per store. JavaScript 코드에서 객체 필드 수정은 빈번하므로 누적 비용이 크다 — V8 팀이 끊임없이 최적화하는 부분.

### 4. V8 깊이 위임

이 문서는 *비교 관점*. 깊은 분석은 `v8-engine-deep-dive` 레포 참조:
- `gc/orinoco-architecture.md`
- `gc/scavenge-internals.md`
- `gc/mark-compact-pipeline.md`
- `runtime/hidden-class-and-gc.md`

---

## 💻 실험으로 확인하기

### 실험 1: Chrome DevTools Memory 측정

```javascript
// V8 GC 동작 관찰
function leakish() {
    const arr = [];
    for (let i = 0; i < 100000; i++) {
        arr.push({ data: new Array(100).fill(i) });
    }
    return arr.length;
}

// Performance > Memory에서 GC 이벤트 관찰
// Minor GC (Scavenge): 작은 노란색 마커
// Major GC (Mark-Sweep-Compact): 큰 노란색 마커
```

DevTools에서 GC 이벤트와 STW 시간을 측정 가능.

### 실험 2: Node.js GC 트레이싱

```bash
node --trace-gc --max-old-space-size=512 app.js
```

출력 예:
```
[123:0x...] 1234 ms: Scavenge 50.5 (60.0) -> 45.0 (60.0) MB, 1.5 ms
[123:0x...] 5678 ms: Mark-Compact 200.0 (220.0) -> 100.0 (220.0) MB, 50 ms
```

Scavenge는 1-2ms, Mark-Compact는 수십 ms. 전형적 패턴.

### 실험 3: 큰 객체와 promotion

```javascript
// 작은 객체: Scavenge에서 처리
for (let i = 0; i < 1e6; i++) {
    const small = { x: i, y: i };  // promote 안 됨, 곧 죽음
}

// 큰 객체: 바로 Old Space로
const big = new Array(1e6); // 임시지만 Old로
```

`--trace-gc-object-stats`로 확인.

---

## 📊 측정

전형적 워크로드별 V8 GC 동작:

| 시나리오 | Scavenge 빈도 | Major GC 빈도 | Scavenge STW | Major STW |
|---|---|---|---|---|
| 브라우저 idle 페이지 | 10초당 1회 | 5분당 1회 | 0.5 ms | 5 ms |
| Single Page App 부하 | 초당 5회 | 30초당 1회 | 1.5 ms | 15 ms |
| Node.js HTTP 서버 | 초당 20회 | 10초당 1회 | 2 ms | 25 ms |
| Node.js 메모리 집약 | 초당 50회 | 5초당 1회 | 5 ms | 80 ms |

다른 런타임 비교 (동일 워크로드 추정):
- JVM G1 (Node.js 워크로드): minor 5ms, major 50ms — V8보다 처리량 약간 우수
- Go GC: GC 사이클 0.5ms, 처리량 비슷
- ART: 모바일 워크로드라 직접 비교 어려움
- ARC (만약 Swift 백엔드라면): pause 0ms, 처리량 +20% (RC 비용)
- Rust (Actix 등): pause 0ms, 처리량 2배

---

## 🤔 트레이드오프

✅ **V8 Orinoco의 장점**
- 작은 힙에 최적화 (수십 MB)
- Idle-time 활용 (브라우저 특화)
- 빠른 minor GC (Scavenge, 1-2ms)
- Concurrent major GC (mutator 영향 최소)

❌ **V8 Orinoco의 한계**
- 큰 힙(GB+) 비효율 — JVM 영역에서 약함
- Node.js 서버에서 GC pause로 인한 SLA 어려움
- 모든 객체 동적이라 mark 비용 큼
- 메모리 사용량 예측 어려움

**JVM과 비교**
- JVM: 큰 힙·처리량 / V8: 작은 힙·지연
- JVM: 다양한 GC 선택 / V8: 하나의 통합 GC
- JVM: 정적 type 활용 / V8: 동적 type으로 인한 오버헤드

**Go와 비교**
- Go: sub-ms STW 일관 / V8: 페이즈별 다름
- Go: 세대 없음 / V8: 세대형
- 둘 다 server 워크로드에 쓰이지만 강점 다름

**ARC/Rust 관점**
- ARC: 즉시 회수 → V8의 비결정적 회수와 정반대
- Rust: V8 같은 dynamic JS 자체가 안 됨. JS를 Rust처럼 정적으로 만들려는 시도(AssemblyScript, TS strict)도 한계

---

## 📌 핵심 정리

```
V8 Orinoco의 본질:

  New Space (Scavenge)    +   Old Space (Mark-Compact)
   - 빠른 sub-ms              - 동시 + 증분
   - copying GC               - 압축 포함
   - 대부분 객체 사망         - 세대 가설 적용

브라우저 특화:
  Idle-time GC — 메인 스레드 노는 시간 활용
  Multi-isolate — 탭별 분리
  Memory pressure 응답

Node.js 적응:
  Idle-time 활용 어려움 (항상 부하)
  --max-old-space-size 등 튜닝 노브
  대용량 Buffer 등 일반적

위치:
  JVM:  큰 힙, 처리량      ─ 서버 워크로드
  V8:   작은 힙, 지연      ─ 클라이언트 + Node
  Go:   sub-ms 일관        ─ 마이크로서비스
  ART:  배터리/메모리      ─ 모바일
  ARC:  즉시 + 결정적      ─ Apple 생태계
  Rust: 런타임 없음        ─ 시스템
```

---

## 🤔 생각해볼 문제

**Q1. V8은 왜 JVM처럼 *플러그형 GC*를 만들지 않았는가? 그게 정당화되는가?**

세 가지 이유:

첫째, **워크로드 범위가 좁다**. JVM은 batch job부터 마이크로서비스, big data까지 다양하다. V8은 본질적으로 *JS 실행*이며 워크로드 변종이 적다(브라우저 vs Node 정도). 한 GC가 두 케이스를 모두 처리할 수 있다면 다양화 필요가 적다.

둘째, **코드 복잡도 vs 이득**. V8 팀은 작다(JVM 대비). 여러 GC를 유지하는 비용이 크다. 하나의 잘 만든 GC에 집중.

셋째, **런타임 결정 어려움**. JVM은 시작 시 `-XX` 플래그로 GC 선택. JS는 브라우저 안에서 동적으로 시작되어 GC 선택 인터페이스가 없다. Node.js만 `--gc-*` 플래그를 받지만 그것도 튜닝 정도.

정당화 정도:
- *기술적으로 정당화*: V8 GC는 단일 알고리즘으로 잘 동작.
- *전략적으로 정당화*: V8 팀의 리소스 활용 측면에서.
- *역사적으로 정당화*: Chrome의 일관성 우선.

다만 *Node.js의 서버 워크로드*는 JVM과 비슷한 특성을 보이며, "Node도 GC 옵션이 있으면 좋겠다"는 요구가 있다. 향후 변할 수 있는 영역.

**Q2. "Idle-time GC"는 브라우저-V8의 *런타임-호스트 결합*의 사례다. 비슷한 결합이 다른 런타임에도 있는가? 결합의 비용은?**

런타임-호스트 결합 사례:

- **ART와 Android Framework**: ART는 Android 액티비티 라이프사이클을 알고, 백그라운드 액티비티의 GC를 다르게 처리. Foreground에서는 low-pause 모드, background에서는 throughput 모드.
- **JVM과 SystemD/cgroup**: 컨테이너 환경에서 JVM이 cgroup 정보를 읽어 heap size 조정. JDK 10+ 기능.
- **CLR과 Windows**: GC가 Windows의 memory pressure event 응답.
- **Lua와 호스트 게임 엔진**: incremental GC step을 게임 루프가 명시적으로 호출.

이 결합의 *비용*:
- *추상화 누설*: 런타임이 호스트 API에 의존 → 이식성 저하.
- *복잡도*: 호스트별 분기 코드 증가.
- *테스트 부담*: 호스트와의 상호작용을 simulation해야 테스트 가능.

이 결합의 *이득*:
- 호스트의 *정보*를 활용 (사용자 가시성, 리소스 압박)
- 시간 슬롯의 *기회주의적* 활용

ARC와 Rust에는 이런 결합이 없다 — 메모리 관리가 *런타임의 일이 아니기 때문*. ARC는 컴파일러가 retain/release를 삽입하고 끝, Rust는 컴파일러가 Drop을 호출하고 끝. 호스트 정보가 도와줄 여지가 없다.

이는 GC 모델의 *동적 적응성*이 강점인 동시에 비용임을 보여준다. 호스트와 협력해 적응할 수 있지만, 그만큼 복잡하고 예측 어렵다.

**Q3. V8 Orinoco는 "수만 줄의 코드"라 알려져 있다. ARC와 Rust의 메모리 관리는 *컴파일러 수십 줄*이다. 같은 문제에 *복잡도가 1000배 차이* 나는데, 결과 품질은 어떻게 다른가?**

이 문제는 *어디에서 복잡도가 발생하느냐*의 차이다.

V8 GC의 복잡도:
- 동적 객체 layout 추적
- 동시 알고리즘 정확성 (race 처리)
- Hidden class와 inline cache 상호작용
- Multi-isolate, multi-threaded mark
- 다양한 워크로드 적응
- Finalizer, WeakRef API

ARC의 복잡도(컴파일러):
- retain/release 삽입 위치 결정
- Optimization으로 retain/release 제거
- ARC와 Objective-C bridging
- Swift specific: existential containers

Rust의 복잡도(컴파일러):
- Borrow checker (NLL, polonius)
- Lifetime inference
- Drop semantics
- Trait의 dyn safety

표면적 코드량 차이는 크지만, *총 복잡도*는 다르게 분포한다:
- V8: 거의 모두 *런타임* 복잡도. 프로그래머는 신경 안 씀.
- ARC: *컴파일 타임* 일부 + *런타임* 일부. 프로그래머는 strong/weak 결정.
- Rust: 거의 모두 *컴파일 타임* + *프로그래머 인지 부담*. 빌림 검사 학습.

결과 품질:
- V8: 동적성을 다 다루지만 비결정적, 오버헤드 ~30%
- ARC: 결정적, 오버헤드 ~10%, 순환 누수 가능
- Rust: 결정적, 오버헤드 0, 컴파일 차단으로 일부 패턴 불가

복잡도는 어딘가에 *존재한다*. 줄이는 게 아니라 *옮기는* 것이다. V8은 모든 복잡도를 런타임으로, Rust는 모든 복잡도를 컴파일 타임과 프로그래머에게 옮겼다. ARC는 그 사이.

*어디에 두는 게 맞느냐*는 워크로드와 도메인이 결정한다. 웹의 동적 JS에는 V8 같은 런타임 GC가 필요하고, OS 커널에는 Rust 같은 정적 모델이 필요하다. 한 답이 모든 도메인을 지배할 수 없다.

---

<div align="center">

**[⬅️ 이전: JVM GC — G1과 ZGC](./04-jvm-g1-zgc.md)** | **[다음: Go GC ➡️](./06-go-gc.md)**

</div>
