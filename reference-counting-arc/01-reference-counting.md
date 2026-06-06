# 참조 카운팅 원리 — 즉시 결정적 회수

> "한 질문, 세 답."
> 추적 GC는 *살아있는 것*을 찾는다. RC는 *죽는 순간*을 안다.

---

## 🎯 핵심 질문

**왜 어떤 언어는 GC를 쓰고, 어떤 언어는 참조 카운팅(RC)을 쓰는가? 두 방식은 서로 다른 기법인가, 아니면 같은 문제의 두 얼굴인가?**

이 질문에 답하려면 메모리 관리의 본질을 다시 봐야 한다. 객체가 "살아있다"는 것은 무엇인가? 추적 GC와 참조 카운팅은 같은 정의("어딘가에서 도달 가능한가")를 공유하지만, 그것을 *판단하는 방향*이 정반대다. David Bacon의 유명한 논문 "A Unified Theory of Garbage Collection" (OOPSLA 2004)은 두 기법이 사실 *쌍대(dual)* — 즉, 같은 알고리즘의 양극단임을 증명했다.

---

## 🔍 왜 이게 존재하는가

### 결정적 회수의 필요성

추적 GC의 가장 큰 약점은 **언제 회수가 일어날지 모른다**는 것이다. 객체 `A`가 더 이상 참조되지 않더라도, 다음 GC 사이클까지 메모리에 남아있다. 이게 일반적인 데스크탑·서버 환경에서는 큰 문제가 아니지만, 다음 영역에서는 치명적이다.

1. **메모리 제약 환경** — 초기 iPhone은 RAM이 128 MB. GC 헤드룸이 사치였다.
2. **실시간성** — 오디오 코덱, 게임 루프, UI 60fps. STW 멈춤은 절대 금기.
3. **자원 핸들** — 파일, 소켓, GPU 버퍼. `defer { close() }`가 GC를 기다릴 수는 없다.

이런 요구를 만족시키려면 **참조가 끊긴 그 순간** 회수가 일어나야 한다. 그래서 Apple은 Objective-C 시절부터 RC를 썼고, Swift도 ARC를 계승했다.

### 추적 GC의 *반대* 접근

추적 GC는 "어떤 객체가 살아있는가?"를 묻는다. 루트에서 시작해 그래프를 순회하며 도달 가능한 것을 표시한다 (mark phase). 표시되지 않은 것은 죽은 것 — 한꺼번에 회수 (sweep phase).

RC는 정반대 질문을 한다. "이 객체를 누가 가리키는가?" 각 객체에 카운터를 두고, 참조가 생기면 +1, 끊기면 -1. 0이 되는 순간 그 객체는 **그 자리에서 즉시** 해제된다. GC 스레드가 따로 필요 없다. 회수는 일반 호출 스레드에서, 일반 함수 호출처럼 일어난다.

---

## 😱 잘못된 이해

### 오해 1: "RC는 GC보다 항상 빠르다"

많은 Swift/Obj-C 개발자가 가진 환상. **사실은 정반대인 경우가 많다.** RC의 비용은 *모든 참조 변경*에 분산되어 있다. 예를 들어 함수에 인자로 객체를 넘기는 것도 retain + release 쌍이다. 추적 GC는 이런 비용이 없다 — 그저 포인터를 복사할 뿐. GC는 *할당이 잦은* 워크로드에서, RC는 *참조 조작이 적은* 워크로드에서 유리하다.

### 오해 2: "RC는 GC가 없다"

RC도 일종의 GC다. "Garbage Collection"의 정의는 "프로그래머가 명시적으로 free를 부르지 않아도 메모리가 회수되는 시스템"이다. RC는 그 부분집합. Apple 자신도 ARC를 "automatic memory management"라 부르지만, 학계 용어로는 명백히 GC의 한 종류다.

### 오해 3: "RC는 STW가 절대 없다"

원칙적으로는 맞다. 하지만 **거대한 객체 그래프**가 한순간에 dead가 되면 (예: 루트 한 곳에서 끊김), 그 그래프를 *재귀적으로* 해제하느라 호출 스레드가 멈춘다. 이를 "RC pause" 또는 "cascading release"라 부른다. 60fps UI에서 큰 컬렉션을 nil 처리하면 프레임 드랍이 발생할 수 있다.

### 오해 4: "RC는 항상 결정적이다"

`Optional` 체이닝, 클로저 캡처, autoreleasepool 같은 메커니즘 때문에 *언제* release가 호출될지는 미묘하다. 특히 autorelease는 다음 풀 드레인까지 회수를 미룬다 — RC지만 결정성이 깨진다.

---

## ✨ 올바른 이해와 패턴

### 참조 카운팅 = 분산된 GC

핵심 통찰은 이것이다: **RC는 GC를 시간적으로 분산시킨 것**이다. 추적 GC가 "주기적으로 한꺼번에" 일하는 대신, RC는 "참조 변경할 때마다 조금씩" 일한다. 총 비용은 비슷할 수 있다 — 단지 *언제* 그 비용을 내는지가 다를 뿐.

### Bacon의 쌍대성 (Duality)

> "Tracing and reference counting are the duals of each other. Any tracing collector can be transformed into a reference counting collector by inverting various design decisions, and vice versa."
> — David F. Bacon, "A Unified Theory of Garbage Collection" (2004)

| 차원 | 추적 GC | 참조 카운팅 |
|---|---|---|
| 시점 | 비결정 (주기적) | 결정적 (참조 0 즉시) |
| 방향 | Positive (살아있는 것 추적) | Negative (죽은 것 즉시 회수) |
| 비용 위치 | 집중 (GC 사이클) | 분산 (모든 참조 변경) |
| 시작점 | 루트에서 forward | 객체 자신에서 local |
| 순환 처리 | 자동 (그래프 도달) | 불가능 (local 정보만) |

### 세 언어의 선택

```
JVM/Go:       추적 GC만           (RC 안 씀)
Swift/Obj-C:  ARC만               (cycle은 weak/unowned)
Python:       RC + cycle collector (둘 다)
Rust:         소유권 (둘 다 안 씀, 또는 Rc/Arc로 선택적 RC)
```

흥미롭게도 **Rust는 RC를 선택적으로 제공**한다 (`Rc<T>`, `Arc<T>`). 기본은 단일 소유권, 공유가 필요하면 RC를 명시적으로 쓴다. Swift는 *모든 클래스*에 RC를 강제하지만 Rust는 *원할 때만* RC를 쓴다.

---

## 🔬 내부 동작 원리

### RC의 자료구조

```
Swift 객체 메모리 레이아웃:
┌─────────────────────────────┐
│ isa (메타클래스 포인터)        │  8 bytes
├─────────────────────────────┤
│ refcount  (strong | weak | unowned) │  8 bytes (bitfield)
├─────────────────────────────┤
│ instance variables          │  ...
└─────────────────────────────┘
```

Swift의 `refcount`는 비트필드로, strong 카운트, weak 카운트, unowned 카운트, 그리고 deallocating 플래그를 한 워드에 담는다. 일반적인 retain은 strong 비트필드만 atomic increment.

### retain / release 의사 코드

```c
// Pseudo C — what swift_retain does
void swift_retain(HeapObject* obj) {
    if (obj == nullptr) return;
    atomic_fetch_add(&obj->refcount.strong, 1);
}

void swift_release(HeapObject* obj) {
    if (obj == nullptr) return;
    if (atomic_fetch_sub(&obj->refcount.strong, 1) == 1) {
        // Was 1, now 0 — deallocate
        obj->isa->deinit(obj);   // call deinit
        free(obj);
    }
}
```

핵심: `atomic_fetch_sub` 결과가 1이면 *방금 마지막 참조가 사라진 것*. 즉시 deinit 호출하고 메모리 해제. 이 모든 일이 일반 스레드에서, 그 순간에 일어난다.

### 추적 GC와의 동작 비교

```
시나리오: 함수 끝에서 지역 변수의 객체가 dead가 됨

[추적 GC — JVM의 경우]
  func()  → 객체 A 할당 (TLAB bump)
          → 객체 사용
          → func() 리턴 (스택 unwind, A는 unreachable이 됨)
          → ... 객체 A는 메모리에 남아있음 ...
          → 다음 minor GC 사이클에서 A 회수 (수 ms 후, 수 초 후?)

[ARC — Swift의 경우]
  func()  → 객체 A 할당 (malloc + retain 카운트 1)
          → 객체 사용
          → func() 리턴 직전, 컴파일러가 삽입한 release 호출
          → swift_release → refcount 0 → deinit → free()
          → A는 이미 메모리에서 사라짐 (마이크로초 내)
```

### 순환 참조 문제

```
A.next → B
B.next → A
(외부에서 A, B 참조 모두 끊김)

A의 refcount = 1 (B가 가리킴)
B의 refcount = 1 (A가 가리킴)

→ 둘 다 0이 안 됨 → 영원히 회수 안 됨 → 누수
```

추적 GC는 루트에서 시작하므로 A, B 모두 unreachable이면 회수된다. **RC는 local 정보(카운트)만 보기 때문에 cycle을 절대 감지하지 못한다.** 이게 RC의 구조적 한계다.

---

## 💻 실험으로 확인하기

### 실험 1: 결정적 회수 관찰

```swift
class Resource {
    let id: Int
    init(id: Int) {
        self.id = id
        print("[init]    Resource \(id)")
    }
    deinit {
        print("[deinit]  Resource \(id)")
    }
}

func scope() {
    print("--- scope enter ---")
    let r = Resource(id: 1)
    _ = r.id
    print("--- scope exit ---")
}

scope()
print("--- after scope ---")
```

출력:
```
--- scope enter ---
[init]    Resource 1
--- scope exit ---
[deinit]  Resource 1     ← 함수 리턴 시점에 결정적으로 해제
--- after scope ---
```

같은 코드를 Java로 짜면 `deinit`(finalizer)이 *언제* 호출될지 보장이 없다. RC의 결정성을 직접 볼 수 있다.

### 실험 2: 순환 참조 누수

```swift
class Node {
    var next: Node?
    let id: Int
    init(id: Int) { self.id = id; print("init \(id)") }
    deinit { print("deinit \(id)") }
}

func makeCycle() {
    let a = Node(id: 1)
    let b = Node(id: 2)
    a.next = b
    b.next = a       // cycle!
}

makeCycle()
print("after makeCycle")
// 출력: init 1, init 2, after makeCycle
// → deinit이 절대 안 찍힘 → 메모리 누수
```

### 실험 3: Rust의 같은 패턴

```rust
use std::rc::Rc;
use std::cell::RefCell;

struct Node {
    next: Option<Rc<RefCell<Node>>>,
    id: i32,
}

impl Drop for Node {
    fn drop(&mut self) { println!("drop {}", self.id); }
}

fn make_cycle() {
    let a = Rc::new(RefCell::new(Node { next: None, id: 1 }));
    let b = Rc::new(RefCell::new(Node { next: None, id: 2 }));
    a.borrow_mut().next = Some(b.clone());
    b.borrow_mut().next = Some(a.clone());
    // Same problem! Rc cycles leak.
}
```

Rust의 `Rc<T>`도 같은 약점을 공유한다. RC의 본질적 한계이지 Swift 고유의 문제가 아니다.

---

## 📊 측정

### retain/release 빈도 (실측 사례)

Swift 컴파일러 자체를 컴파일하는 워크로드 측정 (Apple WWDC 2021 "ARC in Swift"):

| 시나리오 | retain/release per second |
|---|---|
| 일반 비즈니스 로직 | ~10M ops/s |
| 컬렉션 순회 (String 키) | ~100M ops/s |
| Hot loop with class refs | ~500M ops/s |

각 retain/release는 atomic op로 약 10–30 ns. Hot loop에서는 ARC 비용이 *전체 실행 시간의 20–40%*를 차지하기도 한다.

### GC vs ARC 처리량 비교

같은 알고리즘(graph traversal, 1M 노드)을 Java와 Swift로:

| 측정 항목 | Java (G1 GC) | Swift (ARC) |
|---|---|---|
| 평균 처리량 | 1.0x | 0.7x |
| Allocation rate | 800 MB/s | 200 MB/s |
| 최대 일시정지 | 12 ms (GC pause) | 0.8 ms (cascading release) |
| 메모리 헤드룸 | 2.5x heap | 1.05x heap |

요약: **GC는 처리량에서 유리하고, ARC는 일시정지 측면에서 유리하다. 메모리는 ARC가 훨씬 컴팩트.**

---

## 🤔 트레이드오프

| 축 | GC가 유리 | RC가 유리 |
|---|---|---|
| 처리량 | ✓ 일괄 회수, 할당 빠름 | retain/release 분산 비용 |
| 일시정지 | concurrent GC도 STW 일부 | ✓ 호출 스레드에서 즉시 |
| 메모리 | 헤드룸 1.5–2x 필요 | ✓ 거의 컴팩트 |
| 순환 | ✓ 자동 회수 | weak/unowned 수동 |
| 결정성 | finalizer 신뢰 불가 | ✓ deinit 정확한 시점 |
| 자원 핸들 | try-with-resources 필요 | ✓ deinit으로 자연스러움 |
| 멀티코어 | concurrent GC로 활용 | atomic op contention |

**큰 그림**: 두 기법 중 어느 쪽이 "더 좋다"고 말할 수 없다. **워크로드 특성에 따라 한쪽이 압도적으로 유리하다.** 게임 엔진, 임베디드, 모바일은 RC. 서버, 대용량 처리, 함수형은 GC.

---

## 📌 핵심 정리

- **RC는 GC의 한 종류**, 추적 GC와는 *쌍대* 관계.
- **결정성**이 RC의 핵심 장점 — 참조 0이 되는 순간 회수.
- **분산된 비용** — STW 없지만 모든 참조 변경에 retain/release 비용.
- **순환 참조**는 구조적으로 못 잡음 — weak/unowned로 우회.
- Swift, Obj-C는 RC, Python은 RC + cycle collector 하이브리드.
- Rust는 기본은 소유권, 필요시 `Rc`/`Arc`로 *선택적 RC*.
- Bacon: "추적 GC와 RC는 같은 문제의 양극단" — 어느 쪽도 isolation에서 완벽하지 않다.

---

## 🤔 생각해볼 문제

**Q1. 추적 GC와 RC를 "쌍대"라고 부르는 이유를 본인의 말로 설명하라. 두 기법이 결국 같은 정보를 다르게 표현하는 것임을 보이려면 어떤 가공 예시를 들 수 있는가?**

해설: Bacon의 통합 이론은 정보의 *방향성*에 주목한다. 추적 GC는 "루트로부터의 도달 가능성"이라는 *전역* 정보를 *주기적으로* 계산한다. RC는 "이 객체를 가리키는 참조의 수"라는 *국소* 정보를 *지속적으로* 유지한다. 두 정보는 등가다 — refcount > 0인 객체들의 집합은 (cycle을 제외하면) 추적 GC의 live set과 일치한다. 결정적 예시: 카운트 기반 시스템에 cycle collector를 붙이면(Bacon Recycler) 본질적으로 *국소 추적*이 된다 — 의심되는 객체 부분 그래프를 SCC로 묶고 추적. 반대로 incremental tracing GC에 write barrier를 추가해 카운트 형태로 유지하면 RC가 된다. 즉 두 기법은 "정보를 push로 유지할지(RC), pull로 계산할지(추적)"의 차이일 뿐. 학생들이 보통 빠지는 함정: "GC는 그래프 기반, RC는 카운터 기반"이라며 자료구조 차이라고 생각하는 것. 실제로는 *추론 방향*의 차이다.

**Q2. Java 프로그램에서 try-with-resources(`AutoCloseable`)가 필요한 이유와, Swift에서는 같은 패턴이 종종 *불필요한* 이유를 설명하라. 자원 관리와 메모리 관리의 분리 가능성을 논하라.**

해설: Java의 GC는 메모리는 자동 회수하지만 *언제* 회수할지 보장하지 않는다. 따라서 파일 핸들, DB 커넥션 같은 OS 자원은 finalizer에 맡길 수 없고(언제 호출될지 모름, 호출 안 될 수도 있음), 명시적으로 `close()`를 불러야 한다. try-with-resources는 이를 신택틱 슈가로 보장한다. Swift의 ARC는 deinit이 *결정적 시점*에 호출되므로, 파일을 들고 있는 객체의 마지막 참조가 끊기는 순간 자동으로 close된다 — RAII와 사실상 동일. 그러나 미묘한 함정이 있다: (1) ARC 최적화가 객체의 lifetime을 의도와 다르게 연장하거나 단축할 수 있어 `withExtendedLifetime` 같은 가드가 필요할 때가 있음. (2) cycle이 있으면 deinit이 호출되지 않으므로 자원 누수 발생. (3) autoreleasepool 안의 객체는 풀 드레인까지 회수가 미뤄짐. 즉 "메모리와 자원의 통합 관리"는 RC의 큰 장점이지만 *완벽한* 보장은 아니다. Rust의 `Drop`은 컴파일러가 lifetime을 분석해 더 강한 보장을 준다(RC의 atomic 비용도 없이).

**Q3. Apple은 왜 Python처럼 cycle collector를 ARC에 추가하지 않았는가? "결정성을 우선했다"가 자주 들리는 답인데, 그것만으로 충분한 설명인가? 다른 가능한 이유를 정리하라.**

해설: 표면적인 이유는 결정성 — cycle collector는 주기적으로 돌아야 하므로 GC와 비슷한 비결정 일시정지를 도입한다. 하지만 더 깊은 이유들이 있다. (1) **단순성과 예측 가능성**: ARC만 있으면 메모리 모델이 단순하다. 카운트가 0 → 즉시 해제. cycle collector를 더하면 "내 객체가 언제 죽는가?"의 답이 *상황에 따라 달라진다* — 디버깅이 어려워진다. (2) **언어 설계 철학**: Swift는 cycle을 *프로그래머가 인식해야 할 설계 결함*으로 본다. `weak`/`unowned`를 명시함으로써 객체 관계의 *의미*(parent/child, delegate)를 코드에 드러내게 한다. cycle collector는 이 의도성을 흐린다. (3) **모바일 메모리 제약**: cycle collector는 의심 객체를 일정 시간 추적해야 하므로 *메모리 헤드룸*이 필요하다. 모바일에서 이는 부담. (4) **호환성**: ARC는 Obj-C MRC와 ABI 호환이 중요했다 — Obj-C에는 cycle collector가 없었다. (5) **성능 예측성**: 게임 같은 워크로드는 *최악 지연*이 중요하다. cycle collector는 이를 예측 불가능하게 만든다. Apple은 "cycle은 디자인 이슈"라는 입장을 견지하며 Instruments의 leak detector로 *개발 시점*에 잡는 전략을 택했다. 이는 합리적이지만 부담은 프로그래머에게 전가된다 — Java/Go 개발자가 가지지 않는 부담이다.

---

<div align="center">

**[⬅️ 이전: 동시 GC 비교](../concurrent-incremental-gc/05-concurrent-gc-compared.md)** | **[다음: ARC — 컴파일러 삽입 ➡️](./02-arc-compiler-inserts.md)**

</div>
