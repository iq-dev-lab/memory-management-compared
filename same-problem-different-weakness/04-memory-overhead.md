# 메모리 오버헤드 — 헤드룸·카운트·0

---

## 🎯 핵심 질문

> 1MB의 *데이터*를 보유한다고 했을 때, 프로세스는 실제로 얼마의 메모리를 쓰는가?
> "오버헤드 = 데이터 외 추가 비용"이 6런타임에서 어떻게 다른가?
> 그리고 그 오버헤드는 *왜* 그 모양인가?

메모리 오버헤드는 세 가지 원천에서 온다. (1) **헤드룸** — GC가 효율적으로 동작하기 위한 free heap. (2) **객체 헤더** — RC, lock word, type info 등 객체 metadata. (3) **할당기 오버헤드** — malloc/free의 메타 정보. 추적 GC는 (1)이 지배적, ARC는 (2)가 객체당 RC field로, Rust는 거의 (3)만 — 일반적으로 가장 작다.

---

## 🔍 왜 이게 존재하는가

오버헤드가 중요한 이유는 두 가지.

1. **모바일/임베디드**: iOS 앱은 메모리 한계가 명확하다(jetsam). Android는 큰 힙이 dalvik 시절보다 나아졌지만 여전히 제약. 같은 데이터를 Swift로 저장하면 24 MB, Java로 저장하면 48 MB 라면 후자는 OOM에 도달.
2. **서버 비용**: 클라우드 인스턴스 가격은 RAM에 비례한다. 같은 워크로드를 Rust로 4 GB 인스턴스에 돌리는 것과 JVM으로 16 GB 인스턴스에 돌리는 것은 운영 비용 4배 차이.

오버헤드를 안다는 것은 *어떤 부분을 줄일 수 있는가*를 안다는 의미다. JVM의 헤드룸은 `-Xmx`로 조절, Swift의 RC 필드는 줄일 수 없음, Rust의 `Rc`는 옵트인할 때만 비용 발생.

---

## 😱 잘못된 이해

**오해 1: "Rust는 메모리 오버헤드가 0이다."**

거의 0이지만 0은 아니다. `Vec<T>`는 (ptr, len, cap) = 24 바이트. `Box<T>`는 데이터만 있어 보이지만 jemalloc 헤더가 (보통 16 B). `Rc<T>`는 strong/weak count 16 바이트 + alloc 헤더. 0에 *가깝다*가 정확한 표현.

**오해 2: "JVM은 작은 객체에 비효율적이다."**

거대한 객체 그래프에서는 오버헤드 비율이 줄어든다. 1 GB의 데이터를 들고 있으면 헤더 비율은 1% 미만이 된다. JVM이 비효율적인 것은 *작은 객체가 많을 때*다. 1억 개의 작은 객체 → 헤더가 1.6 GB.

**오해 3: "헤드룸을 줄이면 메모리가 절약된다."**

위험한 오해. heap headroom을 줄이면 GC가 자주 발동한다. throughput이 떨어지고 latency가 spike한다. 줄여야 할 것은 heap 사이즈가 아니라 *살아있는 객체의 양*.

**오해 4: "ARC의 RC 필드가 객체당 8 바이트라서 GC보다 가볍다."**

ARC의 RC 필드는 8 바이트지만, Swift 객체 헤더는 RC 외에 isa 포인터(8) + 메타데이터로 총 16 바이트. JVM 객체 헤더(mark word 8 + klass 8 = 16, compressed oops로 12 가능)와 비슷하다. 차이는 헤드룸의 유무.

---

## ✨ 올바른 이해와 패턴

### 오버헤드의 세 원천

| 원천 | 무엇 | 누가 부담 |
|---|---|---|
| **객체 헤더** | mark word, RC, type info, vtable ptr | JVM/V8/ART/Swift (Rust는 vtable만, 그것도 dyn 시) |
| **헤드룸** | free heap to amortize GC | JVM/V8/Go/ART |
| **할당기 메타** | malloc chunk 헤더 | 모든 런타임 |
| **공유 카운트** | RC strong/weak | Swift, Rust `Rc/Arc` (옵트인) |

### 6런타임 객체 헤더

| 런타임 | 기본 헤더 크기 | 구성 |
|---|---|---|
| JVM (compressed oops) | 12 B | mark word(8) + klass ptr(4 compressed) |
| JVM (no compressed) | 16 B | mark word(8) + klass ptr(8) |
| V8 (small int 제외) | 16 B | hidden class ptr(8) + properties ptr(8) + elements ptr(8) — 보통 24 B |
| Go | 0 B (struct 자체) | type info는 interface에만 — `interface{}`는 16 B (type ptr + data ptr) |
| ART | 12 B | JVM과 유사 |
| Swift | 16 B | isa ptr(8) + ref count(8) |
| Rust (`Box<T>`) | 0 B | sizeof::<T>()만 |
| Rust (`Rc<T>`) | 16 B (RcBox) | strong(8) + weak(8), data inline |
| Rust (`Arc<T>`) | 16 B | atomic strong + weak |

### 1M 노드의 비교

같은 데이터 구조: 1,000,000개 노드, 각 노드는 i64 하나(8 B의 데이터).

| 런타임 | 노드당 메모리 | 총 메모리 | 데이터 비율 |
|---|---|---|---|
| JVM (`Long` boxed) | 24 B (header 16 + i64 8) | 24 MB | 33% |
| JVM (long[] primitive) | 8 B (no header per elem) | 8 MB | 100% |
| V8 (`{x: 1}` object) | 56 B (object overhead) | 56 MB | 14% |
| Go (`struct{ X int64 }` slice) | 8 B | 8 MB | 100% |
| Go (interface{}) | 24 B | 24 MB | 33% |
| ART (Kotlin `Long`) | 24 B | 24 MB | 33% |
| ART (LongArray) | 8 B | 8 MB | 100% |
| Swift (class) | 32 B (header 16 + RC 8 + i64 8 + padding 8) | 32 MB | 25% |
| Swift (struct in Array) | 8 B (no header for struct) | 8 MB | 100% |
| Rust (`Box<i64>`) | 8 B + alloc overhead | ~16 MB | 50% |
| Rust (`Vec<i64>`) | 8 B per elem | 8 MB + 24 B | 100% |
| Rust (`Rc<i64>`) | 24 B (RcBox: strong+weak+i64) | 24 MB | 33% |

핵심: *value type*(JVM primitive array, Go struct slice, Rust Vec)을 쓰면 오버헤드 0%에 근접. *reference type*(JVM Long, V8 object, Swift class, Rust Rc)을 쓰면 14-66% 오버헤드.

---

## 🔬 내부 동작 원리

### JVM 객체 헤더

```
┌─────────────────────────┐
│  mark word (8 B)        │  ← GC age, lock state, hash
├─────────────────────────┤
│  klass pointer (4 B)    │  ← compressed class ptr
├─────────────────────────┤
│  ... fields ...         │
└─────────────────────────┘
```

`Long`은 mark(8) + klass(4) + value(8) + padding(4) = 24 B. primitive `long`은 단순히 8 B (배열 안에 있을 때). 그래서 데이터-heavy 코드는 *Object*가 아니라 *primitive array*를 써야 한다는 JVM 최적화 격언.

### V8 객체 구조

```
┌─────────────────────────┐
│  hidden class ptr       │
├─────────────────────────┤
│  properties ptr         │  ← 포인터 (in-object 가능)
├─────────────────────────┤
│  elements ptr           │  ← 배열 부분
├─────────────────────────┤
│  in-object property 1   │
│  in-object property 2   │
│  ... (보통 4개까지)        │
└─────────────────────────┘
```

V8은 *hidden class*(shape)를 공유하므로 같은 형태의 객체 N개가 같은 클래스를 공유. 그러나 객체당 헤더는 여전히 16-24 B.

JS의 *small integer* (SMI)는 포인터 태깅으로 31-bit int를 인라인 — 헤더 없음. 큰 수는 heap-allocated.

### Swift class 헤더

```
┌─────────────────────────┐
│  isa pointer (8 B)      │  ← class metadata
├─────────────────────────┤
│  ref count (8 B)        │  ← strong RC + weak/unowned RC inline
├─────────────────────────┤
│  ... stored properties  │
└─────────────────────────┘
```

총 16 B 헤더. struct는 헤더 없음 — value type이므로. Swift가 "use struct by default"를 가르치는 이유.

### Rust 메모리 모델

`Box<T>`:
```
Stack:  Box<T> = ptr (8 B)
Heap:   [ T data ]   ← sizeof::<T>()
```

`Rc<T>`:
```
Stack:  Rc<T> = ptr (8 B)
Heap:   [ strong(8) | weak(8) | T data ]   ← RcBox<T>
```

`Vec<T>`:
```
Stack:  Vec = (ptr, len, cap) = 24 B
Heap:   [ T, T, T, ... ]   ← cap * sizeof::<T>()
```

핵심: 데이터 자체 외 오버헤드는 `Box`는 0, `Rc`는 16, `Vec`는 24 B (스택). 매우 작다.

### 헤드룸의 역학

GC heap 사이즈를 H, 살아있는 객체 양을 L이라 하자. 헤드룸 ratio = (H - L) / L.

- 헤드룸 100% (H = 2L): GC 발동 빈도 1배. throughput 최대.
- 헤드룸 50% (H = 1.5L): GC 발동 빈도 2배. throughput 약간 저하.
- 헤드룸 10% (H = 1.1L): GC 발동 빈도 10배. throughput 크게 저하, latency spike.

JVM G1의 기본 행동: -XX:MaxHeapFreeRatio=70, -XX:MinHeapFreeRatio=40. 즉 30-60%의 free heap을 유지. 작은 머신에서는 큰 비용.

Go GC: GOGC=100 → heap이 마지막 GC 후 살아남은 크기의 2배가 되면 GC 발동. 즉 헤드룸 100%.

V8 Orinoco: heap limit이 동적이지만, 비슷한 50-100% 헤드룸을 유지.

---

## 💻 실험으로 확인하기

### 1M 노드, 32 B 데이터 — 실측

각 노드는 `{ id: i64, payload: [u8; 24] }` (32 B 데이터). 6런타임에 1M 개 만든 후 RSS 측정.

**Java**:
```java
class Node {
    long id;
    byte[] payload = new byte[24];
}
Node[] nodes = new Node[1_000_000];
for (int i = 0; i < 1_000_000; i++) nodes[i] = new Node();
// RSS: ~80 MB
// header(16) + id(8) + ref(4) + array header(16) + payload(24) ≈ 68 B per node
// total: 68 MB + headroom + JVM base ≈ 200 MB total RSS
```

**JavaScript (V8)**:
```javascript
const nodes = [];
for (let i = 0; i < 1_000_000; i++) {
    nodes.push({ id: i, payload: new Uint8Array(24) });
}
// RSS: ~150 MB
// V8 object header + Uint8Array overhead + headroom
```

**Go**:
```go
type Node struct {
    ID      int64
    Payload [24]byte
}
nodes := make([]Node, 1_000_000)
// RSS: ~50 MB
// 8 + 24 = 32 B per node, no headers. + slice overhead + Go runtime base
```

**Kotlin (ART)**:
```kotlin
data class Node(val id: Long, val payload: ByteArray = ByteArray(24))
val nodes = Array(1_000_000) { Node(it.toLong()) }
// RSS: ~80 MB
```

**Swift**:
```swift
class Node {
    var id: Int64
    var payload = [UInt8](repeating: 0, count: 24)
    init(_ i: Int64) { id = i }
}
var nodes: [Node] = []
for i in 0..<1_000_000 { nodes.append(Node(Int64(i))) }
// RSS: ~64 MB
// header(16) + id(8) + array ref(8) + array storage(24+header) ≈ 64 B per node
```

Swift struct version:
```swift
struct Node {
    var id: Int64
    var payload = [UInt8](repeating: 0, count: 24)
}
var nodes: [Node] = []
nodes.reserveCapacity(1_000_000)
for i in 0..<1_000_000 { nodes.append(Node(id: Int64(i))) }
// RSS: ~50 MB
```

**Rust**:
```rust
struct Node { id: i64, payload: [u8; 24] }
let nodes: Vec<Node> = (0..1_000_000).map(|i| Node { id: i, payload: [0; 24] }).collect();
// RSS: ~32 MB
// 32 B per node, no header, contiguous storage
```

`Box`:
```rust
let nodes: Vec<Box<Node>> = (0..1_000_000).map(|i| Box::new(Node { id: i, payload: [0; 24] })).collect();
// RSS: ~48 MB — alloc 헤더가 객체당
```

`Rc`:
```rust
let nodes: Vec<Rc<Node>> = (0..1_000_000).map(|i| Rc::new(Node { id: i, payload: [0; 24] })).collect();
// RSS: ~56 MB — RcBox 헤더 16 + alloc 헤더
```

---

## 📊 측정

| 런타임 | 노드당 메모리 | 데이터 (32 MB) 외 오버헤드 | 총 프로세스 RSS |
|---|---|---|---|
| JVM (G1, default heap) | 68 B | +36 MB obj header + 헤드룸 | ~200 MB |
| JVM (`-Xmx128m`) | 68 B | +36 MB obj header + 헤드룸 | ~128 MB |
| V8 (Node.js) | 150 B (object 무겁) | +118 MB | ~250 MB |
| Go (struct in slice) | 32 B | ~0 + Go runtime | ~50 MB |
| Go (`*Node` slice) | 40 B (ptr + Node) | +8 MB + alloc | ~80 MB |
| ART (Kotlin data class) | 60 B | +28 MB | ~150 MB |
| Swift (class) | 64 B | +32 MB | ~100 MB |
| Swift (struct in Array) | 32 B | ~0 | ~50 MB |
| Rust (`Vec<Node>`) | 32 B | ~0 | ~35 MB |
| Rust (`Vec<Box<Node>>`) | 48 B | +16 MB | ~50 MB |
| Rust (`Vec<Rc<Node>>`) | 56 B | +24 MB | ~60 MB |

ASCII 차트 — 데이터(32 MB) 외 오버헤드:

```
Rust Vec       ▏  0 MB
Swift struct   ▏  0 MB
Go struct      ▏  0 MB
Rust Box       ▇▇▇▇  16 MB
Rust Rc        ▇▇▇▇▇▇  24 MB
ART            ▇▇▇▇▇▇▇  28 MB
Swift class    ▇▇▇▇▇▇▇▇  32 MB
JVM            ▇▇▇▇▇▇▇▇▇  36 MB
V8             ▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇  118 MB
```

데이터 + 헤드룸까지 포함한 총 RSS:

```
Rust Vec       ▇▇▇▇▇▇▇  35 MB
Go struct      ▇▇▇▇▇▇▇▇▇▇  50 MB
Swift struct   ▇▇▇▇▇▇▇▇▇▇  50 MB
Rust Box       ▇▇▇▇▇▇▇▇▇▇  50 MB
Rust Rc        ▇▇▇▇▇▇▇▇▇▇▇▇  60 MB
Swift class    ▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇  100 MB
JVM            ▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇  200 MB
V8             ▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇  250 MB
```

---

## 🤔 트레이드오프

| 워크로드 | 오버헤드 친화 | 이유 |
|---|---|---|
| 임베디드 (< 64 MB RAM) | Rust, C | 객체 헤더 0 |
| 모바일 앱 | Swift struct, Rust | reference 타입 회피 |
| 큰 데이터 분석 (수십 GB) | JVM primitive array, Go | 헤드룸 비용이 비율로 무시 가능 |
| 마이크로서비스 (작은 RSS) | Go, Rust | runtime base가 작음 |
| 일반 백엔드 (RAM 충분) | JVM, V8 | 오버헤드 신경 안 써도 됨 |

핵심:
- **헤드룸**은 GC 모델의 *intrinsic* 비용. 줄이면 throughput/latency가 깨진다.
- **헤더**는 객체당 비용. 작은 객체가 많으면 비율이 크다.
- **value type**(struct, primitive array)은 모든 런타임에서 오버헤드 최소화의 핵심 패턴.

---

## 📌 핵심 정리

1. **JVM**: 객체 헤더 12-16 B + heap headroom 25-100%. 큰 객체는 비율 작음.
2. **V8**: 객체 헤더 16-24 B, JS 객체는 hidden class를 공유하지만 instance 메타가 무겁다.
3. **Go**: struct는 헤더 0, interface는 16 B. 헤드룸 100% (GOGC=100).
4. **ART**: JVM과 유사.
5. **Swift**: class 헤더 16 B (isa + RC), struct는 0. struct 우선 권장.
6. **Rust**: `Box`는 데이터만, `Rc`는 16 B 헤더, `Vec`는 24 B 스택. 거의 0에 근접.
7. *value type*을 적극 활용하면 어떤 런타임에서도 오버헤드를 최소화할 수 있다.

---

## 🤔 생각해볼 문제

**Q1.** JVM의 *compressed oops*가 12 B 헤더를 만든다. heap이 32 GB를 넘으면 compressed oops가 비활성화되어 헤더가 16 B로 늘어난다. 이는 어떤 트레이드오프인가?

해설: compressed oops는 64-bit JVM에서 객체 참조를 32-bit로 압축해서 메모리를 절약하는 기법이다. 가능한 이유는 객체 정렬(보통 8-byte alignment) 덕분에 하위 3 비트가 항상 0 → 32-bit로 35-bit 주소 공간을 표현 가능 → 32 GB까지 커버. heap이 32 GB를 넘으면 모든 참조가 64-bit로 변경. 객체당 헤더가 4 B 늘어나고, 객체 안의 모든 참조 필드도 4 B 늘어남. 1억 개 객체에 평균 2개 참조 필드가 있다면 1.2 GB 추가 메모리 소비. 그러므로 *32 GB 직전*은 compressed oops로 효율적이지만, 35-50 GB에서는 오히려 메모리 효율이 *떨어진다*. 32 GB 미만으로 운영하거나, 50 GB 이상으로 운영하는 것이 효율적. JVM 운영의 well-known cliff이다. 또 다른 옵션: `-XX:ObjectAlignmentInBytes=16`으로 정렬을 16으로 만들면 64 GB까지 compressed oops 가능 — 그러나 객체당 4 B padding이 추가.

**Q2.** Swift class와 struct가 오버헤드가 두 배 다른데, 왜 class를 쓰는 경우가 있는가? struct만 쓰면 안 되는가?

해설: struct는 *value semantics*다 — 복사 시 깊은 복사(Copy on Write를 지원하지만). class는 *reference semantics* — 복사 시 같은 객체를 가리킴. 다음 경우 class가 필요. (1) **identity가 의미를 가짐**: `User`가 같은 사람인지 비교할 때 user1 === user2를 쓰고 싶음. struct는 ===이 동작하지 않음. (2) **deinit이 필요**: 파일 핸들, DB connection처럼 RAII가 필요한 자원은 class만 deinit을 가짐. (3) **참조 공유로 통신**: ViewModel이 여러 View에서 *같은 상태*를 보고 변경해야 할 때. struct를 copy하면 다른 인스턴스가 됨. (4) **다형성**: superclass 참조로 여러 subclass를 다뤄야 할 때. struct는 상속 불가. (5) **너무 큰 데이터**: 큰 struct를 매번 복사하면 비용. (heap 한 번 할당 + 참조 복사가 빠를 수 있음 — 단 CoW가 있으면 struct도 OK). 그러나 (1)-(4)가 필요하지 않은 *데이터 컨테이너*는 struct가 정답. Apple은 SwiftUI에서 struct를 적극 권장한다.

**Q3.** Go가 `*Node` slice보다 `Node` slice가 메모리 효율이 좋다고 했다. 그런데 `Node`가 100 KB라면 어떨까? `*Node`가 더 좋을 수도 있는가?

해설: 가능하다. `[]Node`에서 노드를 정렬, 삽입, 삭제하면 *전체 노드 데이터*가 복사된다. 1만 개의 100 KB 노드를 정렬하면 평균 O(n log n) 복사 = 약 13만 번의 100 KB 복사 = 13 GB 데이터 이동. 반면 `[]*Node`에서는 포인터(8 B)만 이동하니까 1 MB 데이터 이동. throughput이 1000배 차이날 수 있다. 그래서 *작은 struct*는 `[]Node`, *큰 struct*는 `[]*Node`가 일반적 가이드. 경계는 cache line(64 B) 부근. 또한 GC 압력: `[]Node`는 한 덩어리 큰 할당이라 GC 대상이 1, `[]*Node`는 1만 개의 작은 할당이라 GC가 1만 객체를 추적. GC 압력 면에서는 `[]Node`가 유리하나, *복사 비용* 면에서 큰 struct는 `[]*Node`. 양쪽 trade-off이고 워크로드에 따라 다르다. Go 표준 라이브러리 `sort.Slice`는 *복사*가 아니라 *swap*을 쓰므로 (n log n)으로 줄지만 여전히 복사 1회 / swap. Rust에서도 같은 trade-off이고, `Vec<T>` vs `Vec<Box<T>>`의 선택과 동일.

---

<div align="center">

**[⬅️ 이전: 지연 vs 처리량](./03-latency-vs-throughput.md)** | **[다음: 결정성 ➡️](./05-determinism.md)**

</div>
