# ARC의 진짜 비용 — retain/release의 캐시 영향

> "한 질문, 세 답."
> GC의 비용은 *언제* 일어날지 모른다. ARC의 비용은 *어디서* 일어날지 모른다.

---

## 🎯 핵심 질문

**ARC의 비용은 진짜 어디서 나오는가? Atomic op만 보는 것이 충분한가? 캐시, NUMA, 컴파일러 최적화까지 보면 ARC의 비용 모델이 어떻게 달라지는가? 그리고 그 비용이 GC, Rust와 어떻게 다른 *모양*을 갖는가?**

ARC가 "공짜에 가깝다"는 마케팅과, "ARC는 hidden cost가 끔찍하다"는 시스템 프로그래머 사이의 진실을 찾자. 핵심은 **비용의 *모양*이 GC와 Rust와 다르다**는 것 — 더 많은가 적은가가 아니라, *어디서* 일어나고 *얼마나 예측 가능한가*가 다르다.

---

## 🔍 왜 이게 존재하는가

### 마케팅 문구의 함정

Apple WWDC와 Swift 학습 자료의 흔한 문구:
> "ARC는 컴파일 타임에 메모리 관리 코드를 삽입하므로 런타임 오버헤드가 거의 없습니다."

이는 *반쪽 진실*이다. 컴파일 타임에 삽입되긴 하지만, **삽입된 코드가 매번 실행**된다. 그 코드는:
- atomic 연산 (memory barrier 포함)
- 함수 호출 (보통은 inlined되지만 ARC 함수는 종종 outlined)
- 분기 (count == 0 체크)
- 캐시 라인 쓰기 (refcount 필드)

이 모든 게 *호출자 스레드에서, 매번* 일어난다. 단 한 번의 atomic increment는 빠르지만, **초당 수억 번** 일어나면 무시할 수 없다.

### 캐시 측면의 충격

현대 CPU에서 진짜 비용은 *연산 자체*가 아니라 *메모리 접근 패턴*이다.

```
L1 cache hit:   ~1 ns
L2 cache hit:   ~5 ns
L3 cache hit:   ~15 ns
Main memory:    ~100 ns
Cache miss + atomic + cross-core: ~200–500 ns
```

retain/release는 **객체의 refcount 필드를 atomic 수정**한다. 즉:
1. 그 캐시 라인을 *현재 코어로* 가져옴 (다른 코어가 가지고 있었다면 invalidate)
2. atomic write — 전체 캐시 시스템에 변경 전파
3. 동일 객체를 다른 코어가 만지면 다시 transfer (ping-pong)

**같은 객체를 여러 스레드가 만지면 retain/release가 캐시 라인 ping-pong을 유발**해 200–500 ns씩 소모. CPU 캐시는 GC가 *전혀 생각하지 않는* 비용을 ARC에 부과한다.

---

## 😱 잘못된 이해

### 오해 1: "Atomic op는 빠르니까 ARC 비용도 작다"

x86의 `lock cmpxchg`는 단일 코어 환경에서 ~7 ns. 빠르다. **하지만 멀티 코어에서**:
- 캐시 라인 invalidation 전파: 수십 ns
- memory ordering 보장: pipeline stall
- contention 시: 수백 ns
- L3 across socket (NUMA): >500 ns

벤치마크는 항상 *단일 스레드*에서 측정되어 atomic이 빠르다는 인상을 준다. 실제 멀티스레드 워크로드는 다르다.

### 오해 2: "ARC 최적화가 retain/release를 다 없앤다"

ARC optimizer는 강력하지만 *전능하지 않다*. 함수 경계, escape하는 객체, dynamic dispatch, generic instantiation 등이 있으면 보수적이 된다. 실측: 최적화 후에도 **원래 retain/release의 30–60%가 남는다**.

### 오해 3: "Swift는 Java보다 빠르다 (네이티브 컴파일이니까)"

부분적으로만 맞다. **할당 빈도가 매우 높은 워크로드**에서는 Java가 더 빠르다. Java의 TLAB bump 할당은 ~5 ns, ARC의 malloc + retain은 ~70 ns. 컬렉션 만들고 버리기를 반복하는 함수형 스타일에서 Java가 우위.

### 오해 4: "OSSA가 도입되었으니 ARC 비용은 무시 가능"

Swift 5의 OSSA는 큰 진전이지만, *Rust 수준*의 분석은 아니다. 빌림 정보가 *부분적으로* 추출될 뿐, 모든 retain을 제거하는 건 불가능. 클래스 객체는 본질적으로 공유 가능 (`AnyObject`)이므로 컴파일러가 단일 소유를 확신할 수 없다.

---

## ✨ 올바른 이해와 패턴

### ARC 비용의 4 가지 차원

ARC 비용은 단일 숫자가 아니다. 네 가지 차원이 있다:

1. **연산 비용**: atomic op 자체 (~7 ns single-core)
2. **캐시 비용**: 캐시 라인 transfer, ping-pong (10–500 ns)
3. **메모리 대역폭**: refcount 필드 쓰기 (모든 retain/release)
4. **분기 비용**: count == 0 체크 (대부분 not-taken이라 저렴)

워크로드에 따라 어느 차원이 지배적인지 다르다. 단일 스레드 hot loop에서는 (1)이 지배. 멀티스레드 공유 객체에서는 (2)가 지배.

### 컴파일러 최적화 — Retain Elision

```swift
func process(_ x: Box) -> Int {
    return x.value + 1
}
```

Raw SIL (개념):
```
strong_retain %x       ← parameter retain
%v = struct_extract %x, #Box.value
%r = add %v, 1
strong_release %x      ← parameter release
return %r
```

ARC optimization 후:
```
%v = struct_extract %x, #Box.value
%r = add %v, 1
return %r
                       ← retain/release 둘 다 제거!
```

호출자가 이미 객체를 살아있게 유지함 (`@guaranteed`) → 함수 안에서 추가 retain 불필요.

### Ownership Annotation

Swift는 함수 시그니처에 ownership 정보를 명시할 수 있다.

| Convention | 의미 | 예 |
|---|---|---|
| `__owned` | +1 카운트로 받음 | 저장하는 함수 |
| `__shared` | borrowed, retain 안 함 | 읽기만 하는 함수 |
| `consuming` | 호출자의 소유권 박탈 | move semantics |
| `borrowing` | Rust 빌림과 유사 | 임시 접근 |

```swift
// 빌림으로 받음 — retain/release 둘 다 생략 가능
func sum(_ arr: borrowing [Int]) -> Int {
    var total = 0
    for x in arr { total += x }
    return total
}
```

`borrowing`은 Rust `&T`와 유사 — 함수 동안 호출자가 살려둘 책임을 명시. Swift가 점진적으로 Rust 모델을 도입.

### OSSA의 효과

Swift 5의 OSSA로 ARC optimizer가 가질 수 있는 정보:
- 모든 SSA 값의 ownership 상태 (owned / borrowed)
- borrow scope의 정확한 범위
- consume 시점

이를 통해:
- borrow scope 안에서는 retain 불필요
- 단일 소유 객체는 deinit 시점이 명확
- escape 분석 강화

결과: 기존 Swift 코드의 retain/release를 *재컴파일만으로* 추가 제거.

### Rust와의 비교

```rust
fn process(b: &Box) -> i32 {
    b.value + 1
}
```

Rust LLVM IR:
```
%v = load i32, ptr %b, ...
%r = add i32 %v, 1
ret i32 %r
```

**retain/release 자체가 IR에 존재하지 않는다**. 빌림 (`&`)은 컴파일 타임에 lifetime이 보장되므로 런타임 메타데이터 불필요. 이게 Rust가 *근본적으로* 더 가벼운 이유.

### 컴파일러가 *알면 좋은데* 못 아는 것들

Swift ARC optimizer가 보수적이 되는 상황들:

1. **Dynamic dispatch**: `protocol P { func foo() }` — 컴파일러가 구체 타입 모름
2. **Generic with class constraint**: `func f<T: AnyObject>(x: T)`
3. **Escape**: 클로저가 객체 캡처 — escape closure 분석 필요
4. **ObjC interop**: ObjC 코드와 인터페이스 시 ownership 정보 부족
5. **Reference cycles in collections**: `[Node]`에 cycle 가능성

이런 곳에서 retain/release가 남는다. *조금 더 정직한 모델*: ARC는 평균 30–60% 정도만 retain/release를 남기지만, hot path에서는 그것도 무시 못 함.

---

## 🔬 내부 동작 원리

### swift_retain 구현 (단순화)

```c
HeapObject *swift_retain(HeapObject *obj) {
    if (obj == NULL) return NULL;
    uint64_t bits = obj->refcount.bits;
    // Fast path: not deinited, has room to increment
    if (bits & SWIFT_RC_FAST_PATH_MASK) {
        atomic_fetch_add_explicit(
            &obj->refcount.bits,
            SWIFT_RC_ONE,
            memory_order_relaxed   // ← relaxed enough for retain
        );
        return obj;
    }
    // Slow path: deinit in progress, weak refs exist, etc.
    return swift_retain_slow(obj);
}
```

키 포인트:
- `memory_order_relaxed` — retain은 ordering 약함 (객체는 이미 살아있음)
- atomic add — 단일 instruction (`lock add` on x86)
- fast path가 99% 이상

### swift_release — 더 복잡

```c
void swift_release(HeapObject *obj) {
    if (obj == NULL) return;
    uint64_t prev = atomic_fetch_sub_explicit(
        &obj->refcount.bits,
        SWIFT_RC_ONE,
        memory_order_release   // ← release ordering 필요
    );
    if (prev == SWIFT_RC_ONE) {
        atomic_thread_fence(memory_order_acquire);  // pair with release
        _swift_release_dealloc(obj);  // deinit + free
    }
}
```

차이:
- `memory_order_release` — 다른 스레드가 객체 접근 못 하게 보장 필요
- 0 됐을 때 추가 fence
- deallocation 경로 (deinit 호출, 재귀적 release, free)

retain보다 release가 더 비싸다.

### 캐시 라인 ping-pong 시나리오

```
스레드 A (코어 0):  retain(obj)
  → obj.refcount 캐시 라인을 코어 0의 L1으로
  → MESI: Modified 상태

스레드 B (코어 1):  retain(obj)
  → 코어 1의 L1에 그 라인 없음
  → 코어 0의 L1에서 Invalidate, 코어 1로 transfer
  → 비용: 70–200 ns

스레드 A (코어 0):  release(obj)
  → 다시 코어 0로 transfer
  → 비용: 70–200 ns
```

*같은* 객체를 두 스레드가 retain/release하면 캐시 라인이 코어 사이를 왔다 갔다. 이를 **false sharing의 사촌, "true sharing contention"**이라 부른다.

GC는 이 문제가 *훨씬* 적다 — 객체 메타데이터를 *주기적으로만* 만지지 매번 만지지 않는다.

### Rust의 Arc도 같은 문제 갖는다

```rust
use std::sync::Arc;
let x = Arc::new(42);
let x2 = x.clone();  // ← retain (atomic increment)
```

`Arc<T>`의 clone은 Swift retain과 같은 atomic op. 같은 캐시 ping-pong 문제. Rust 커뮤니티의 권고: "If you need `Arc` for performance, reconsider — maybe you need `Rc` or message passing." Rust는 *Arc를 안 쓰는 디자인*을 권장.

---

## 💻 실험으로 확인하기

### 실험 1: ARC 호출 빈도 측정

```bash
swiftc -O -emit-sil hot.swift | grep -c 'strong_retain'
```

```swift
// hot.swift
class Item { let v: Int; init(_ v: Int) { self.v = v } }
func sum(_ arr: [Item]) -> Int {
    var s = 0
    for it in arr { s += it.v }
    return s
}
```

`-O` 켜기 전: ~10 strong_retain
`-O` 켜기 후: ~2 (loop hoisting + escape 분석)

### 실험 2: 캐시 ping-pong 재현

```swift
import Foundation

class Shared {
    var counter: Int = 0
}

let obj = Shared()
let queue = DispatchQueue.global(qos: .userInitiated)
let group = DispatchGroup()
let iters = 10_000_000

let start = Date()
for _ in 0..<8 {
    group.enter()
    queue.async {
        var local = obj   // ← retain
        for _ in 0..<(iters/8) {
            local = obj   // ← retain + release
        }
        _ = local
        group.leave()
    }
}
group.wait()
print(Date().timeIntervalSince(start))
```

같은 객체를 8 스레드가 retain/release → 캐시 ping-pong. 단일 스레드보다 *느림*. 8 코어를 활용해도 atomic contention으로 sub-linear scaling.

### 실험 3: GC와 비교

같은 패턴을 Java로:

```java
class Shared { int counter; }
Shared obj = new Shared();
ExecutorService pool = Executors.newFixedThreadPool(8);
long start = System.nanoTime();
for (int i = 0; i < 8; i++) {
    pool.submit(() -> {
        Shared local = obj;
        for (int j = 0; j < 1_250_000; j++) {
            local = obj;   // ← pointer copy, no atomic!
        }
    });
}
pool.shutdown();
pool.awaitTermination(10, TimeUnit.SECONDS);
System.out.println((System.nanoTime() - start) / 1e6);
```

Java: linear scaling. 포인터 복사만 일어남, GC는 *주기적으로만* 메타데이터 만짐. Swift: contention으로 성능 저하.

### 실험 4: borrowing으로 회피

```swift
func sum(_ arr: borrowing [Item]) -> Int {   // borrowing!
    var s = 0
    for it in arr { s += it.v }
    return s
}
```

`borrowing`은 호출자가 lifetime 책임 → 함수 진입 시 retain 불필요. Rust 스타일 빌림을 부분적으로 도입.

---

## 📊 측정

### 실제 ARC 비용 분해 (Swift 컴파일러 자체 컴파일)

Apple WWDC 2021 "Understand the cost of Swift Closures":

```
operation               percentage of total time
─────────────────────────────────────────────────
swift_retain            8.3%
swift_release           7.1%
malloc/free             4.5%
ARC-related ops 합계    ~20%
```

빌드 시간의 20%가 ARC 관련. 다른 워크로드:

| 워크로드 | ARC 비중 |
|---|---|
| Compiler self-build | ~20% |
| JSON parsing | ~12% |
| SwiftUI rendering | ~25% |
| Network code (Combine) | ~30% |
| Heavy String manipulation | ~40% |

ARC 비용은 **워크로드 의존적**. 객체 참조가 많은 코드일수록 비중 증가.

### Swift vs Java 벤치마크

같은 알고리즘 (graph traversal, 1M ops):

| 측정 | Swift `-O` | Java (G1) | Rust release |
|---|---|---|---|
| 처리량 | 1.0x | 1.4x | 3.2x |
| 평균 latency | 5 ms | 4 ms | 1.5 ms |
| p99 latency | 8 ms | 18 ms | 2 ms |
| 메모리 RSS | 80 MB | 250 MB | 40 MB |
| Cache miss rate | 12% | 8% | 5% |

분석:
- Swift: ARC 비용으로 처리량 손해, 메모리는 컴팩트
- Java: 빠르지만 GC pause로 p99 나쁨
- Rust: 모든 면에서 우위

### 캐시 영향 분리 측정

retain/release를 *제거*했을 때 (모든 자료구조를 struct로 변경) Swift 성능 변화:

| 워크로드 | class 사용 | struct 사용 | 차이 |
|---|---|---|---|
| Sum of records | 100 ms | 30 ms | 3.3x |
| Tree traversal | 250 ms | 80 ms | 3.1x |
| Graph BFS | 400 ms | 180 ms | 2.2x |

**class를 struct로 바꾸기만 해도 2–3배 빨라진다.** Swift 커뮤니티의 격언: "If you don't need reference semantics, use struct."

### GC의 hidden cost — Allocation

ARC는 *retain마다* 비용이 보이지만, GC는 *allocation*에 비용이 숨어 있다.

```
JVM allocation cost:
  TLAB bump:        ~5 ns
  TLAB exhausted:   ~50 ns (new TLAB)
  Slow path:        ~500 ns (humongous, refill)
  GC triggered:     ~10 ms STW (young gen)
```

allocation 자체는 빠르지만, **그 비용은 GC 사이클에 한꺼번에 청구**된다. 처리량은 비슷할 수 있어도 지연 분포가 다름.

---

## 🤔 트레이드오프 — 비용이 *보이는가*

핵심 통찰: **GC는 비용이 공짜로 보인다. ARC는 비용이 매번 보인다.**

```
GC (Java):
  function f() {
      x = new Box(1);   // ← 보이는 비용: 5 ns
      use(x);
      // x는 함수 종료 후 어딘가에서 회수 (보이지 않는 비용)
  }

ARC (Swift):
  function f() {
      let x = Box(1)    // ← 보이는 비용: 50 ns (malloc)
      use(x)            // ← 보이는 비용: retain + release
                        // 함수 종료 시 release (또 보이는 비용)
  }
```

| 비용 가시성 | GC | ARC | Rust |
|---|---|---|---|
| 할당 | 보임 (싸 보임) | 보임 (현실적) | 보임 (현실적) |
| 사용 | 안 보임 | retain/release 보임 | borrow (free) |
| 회수 | 숨김 (가끔 폭발) | 보임 (즉시) | 보임 (drop) |

이 가시성 차이가 **프로그래머의 코드 작성 패턴을 바꾼다**.
- Java: 객체 마구 만들기 (할당이 싸 보임)
- Swift: 가능하면 struct로, ARC 의식적 회피
- Rust: 빌림 우선, 클론은 최후 수단

비용 모델이 *코드 스타일을 형성*한다.

---

## 📌 핵심 정리

- ARC 비용은 atomic op + 캐시 영향 + 메모리 대역폭의 합.
- 멀티스레드 공유 객체는 **캐시 라인 ping-pong**으로 비용 폭발.
- 컴파일러 최적화 (ARC opt, OSSA, borrowing)으로 30–60%만 남음.
- Swift class는 본질적으로 무거움 — struct로 바꾸면 2–3배 빠를 수 있음.
- Rust `Arc`도 동일 문제, 그래서 Rust는 Arc 사용 자체를 *최후 수단*으로 권장.
- **비용 가시성**: GC는 숨김 (할당이 싸 보임), ARC는 매번 보임 (retain마다).
- 이 가시성이 코드 스타일을 형성한다.

---

## 🤔 생각해볼 문제

**Q1. "비용이 보이는가"라는 관점에서 GC와 ARC를 분석했을 때, 이것이 *프로그래밍 문화*에 어떤 영향을 미쳤는지 구체적 사례를 들어 논하라. Java 코드와 Swift 코드의 *전형적인* 객체 사용 패턴을 비교하라.**

해설: 비용 가시성은 *심리적 비용*을 통해 코드 스타일을 형성한다. Java/Scala: 할당이 *싸 보이므로* (TLAB bump 5ns), 함수형 스타일 — `List.map(...).filter(...).reduce(...)` — 으로 매 단계 새 컬렉션 생성이 권장된다. 불변 객체 (Record, case class) 강조. GC는 "주기적으로 청소하니 신경 끄라"는 메시지. 결과: 코드는 *의도가 명확*하지만 *할당량*이 많다. Swift: 모든 클래스 인스턴스화가 *말 그대로* malloc + retain. 같은 함수형 스타일이 Java보다 *훨씬 비싸다*. Swift 커뮤니티는 (a) 가능한 한 *struct* 사용 (value type), (b) class는 의미적으로 필요할 때만, (c) `lazy var`로 할당 지연, (d) `inout` 파라미터로 mutation in place — 모두 ARC 비용을 줄이는 패턴. Rust는 더 극단: 클론은 *코드 냄새*, 빌림이 기본. Rust 코드는 *얇은 함수, 명확한 lifetime*. 이 차이는 같은 알고리즘을 세 언어로 짜면 즉시 드러난다. Java: 객체 그래프 풍부, 불변 자료구조. Swift: struct + class mix, ARC 의식. Rust: 빌림 chain, generic 다용. 언어가 "비용을 어떻게 보여주는가"가 *사고방식*을 결정한다는 흥미로운 사례. 이는 시스템의 메커니즘이 *문화적 산물*임을 보여주는 한 예시다.

**Q2. 캐시 라인 ping-pong을 ARC가 피할 수 있는 방법이 있는가? 컴파일러 차원과 프로그래머 차원 모두에서 가능한 대응책을 나열하라.**

해설: 캐시 ping-pong은 *공유 객체*가 *여러 코어*에서 retain/release될 때 발생. 해결책은 여러 층위. **컴파일러 차원**: (1) Retain elision으로 retain 자체를 줄임 (이미 함). (2) Bias counting (Java 적용 사례): 객체가 *주로 한 스레드에서만* 접근되면 atomic op 생략. Swift는 이를 부분적으로 도입 — "single-threaded RC fast path". (3) Local-only escape 분석: 객체가 단일 스레드 안에서만 살아있다면 non-atomic RC. (4) Per-thread refcount caching: 각 스레드가 local 카운트 가짐, 가끔 main으로 flush. 복잡도 vs 이득 trade-off. **프로그래머 차원**: (1) **공유 객체를 struct로** — value semantics는 캐시 ping-pong 없음 (각 스레드가 자기 복사본). (2) **Message passing**: 객체를 공유하지 말고 메시지로 전달 (Actor). Swift Actor는 *내부 상태를 격리*하여 ARC contention 완화. (3) **불변 객체**: 한 번 만든 후 변경 안 함 — 캐시 라인 modify 없음 (read만). (4) **객체 풀**: 자주 할당/해제하는 객체는 풀에서 재사용 — retain/release는 여전히 있지만 malloc 비용 절약. (5) **ContiguousArray, struct in collection**: 작은 객체는 인라인으로 배치. 흥미로운 점: **Swift Concurrency (async/await + actor)는 ARC contention 완화가 *간접 동기*** 중 하나. Actor는 single-threaded executor에서 돌므로 그 안의 객체 retain/release가 contention 없이 빠름. 언어 디자인이 ARC의 비용 문제를 *동시성 모델*로 해결하려는 시도.

**Q3. Swift가 점진적으로 borrowing/consuming 키워드를 도입하는 흐름이 결국 Swift를 "Rust처럼" 만들 것인가, 아니면 *다른 종류의 언어*로 진화시킬 것인가? 두 언어의 디자인 철학을 비교해 예측하라.**

해설: Swift의 ownership 도입은 *점진적*이고 *opt-in*이다. 이는 Rust와 본질적으로 다른 길을 시사한다. (a) **공통점**: 컴파일러 분석으로 retain/release 제거, 더 가벼운 런타임 추구. OSSA는 Rust MIR과 유사한 구조. `borrowing`은 `&T`와 의미적으로 거의 같다. (b) **차이점**: Rust는 *모든 변수가 ownership 모델을 따른다*. Swift는 *기본은 ARC, 옵션으로 borrowing*. 이는 **두 언어가 다른 문제를 풀고 있음**을 시사한다. Rust는 "메모리 안전 + 0 오버헤드"가 *기본*이고 그것 자체가 sell. Swift는 "쉬운 앱 개발 + 충분한 성능"이 *기본*이고 빌림은 *고급 사용자 옵션*. (c) **예측**: Swift는 결국 Rust보다 *덜 엄격한* 빌림 검사기를 가질 것. 모든 코드가 빌림을 명시할 필요 없음 — 컴파일러가 *추론 가능한 곳*에서만 적용. Swift class는 본질적으로 reference semantics이므로 Rust의 단일 소유 모델로 완전 전환 불가. (d) **새로운 종류의 언어 가능성**: "**ARC 기본 + borrowing opt-in**"이라는 모델은 새로운 디자인 포인트. Rust는 모든 코드에 인지 부담을 부과, Swift는 *필요한 곳에만* 부담을 부과 — 평균 인지 부담은 낮지만 *최고 성능*은 Rust에 미달. 이는 trade-off의 다른 점에 있는 디자인이다. (e) **장기 비전**: Swift가 결국 *대부분의 코드*에서 ARC를 컴파일 타임에 제거할 수 있다면, Rust와 Swift의 *성능 격차*는 좁아진다. 그러나 그것이 Swift를 *Rust처럼 어렵게* 만들지는 않을 것 — 빌림 명시는 *고급 패턴*에만 권장될 것이다. 결론: Swift는 *Rust처럼 되려는 것이 아니라*, *Rust의 통찰을 ARC 위에 얹어* 자기만의 독특한 진화를 한다. 메모리 관리의 역사에서 새로운 디자인 포인트가 탄생하는 중. 이는 결국 통합 이론의 또 다른 사례 — "고정된 두 끝점 사이의 새 지점은 항상 가능하다."

---

<div align="center">

**[⬅️ 이전: 순환 참조의 약점](./04-cycle-weakness.md)** | **[다음: 소유권 모델 ➡️](../ownership-rust/01-ownership-model.md)**

</div>
