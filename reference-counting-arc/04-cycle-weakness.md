# 순환 참조의 약점 — RC의 구조적 한계

> "한 질문, 세 답."
> RC는 *국소*만 본다. Cycle은 *전역* 정보를 요구한다. 이 간극은 메우려면 비용이 든다.

---

## 🎯 핵심 질문

**왜 RC는 cycle을 못 잡는가? "구조적 한계"라는 말이 무엇을 의미하는가? Swift가 `weak`/`unowned`를 강제하는 이유와, Rust의 `Weak<T>`가 같은 문제를 같은 방식으로 푸는 이유는?**

순환 참조는 RC의 *유일한* 약점이 아니지만, 가장 *유명한* 약점이다. 이 챕터에서는 cycle 문제를 알고리즘 수준에서 이해하고, 세 언어(Swift, Python, Rust)가 어떻게 다르게 대처하는지 본다. 그리고 *프로그래머의 인지 부담*이라는 비기술적 비용도 측정한다.

---

## 🔍 왜 이게 존재하는가

### 정보 이론적 한계

RC가 *국소 정보*만 본다는 점이 핵심이다. 객체 A의 카운트는 "A를 가리키는 외부 참조의 수"만 알려준다. A → B → A 같은 cycle 안에서:

```
외부 참조 끊김 후:
  A의 incoming = {B}        → count(A) = 1
  B의 incoming = {A}        → count(B) = 1

  둘 다 0이 아니므로 해제되지 않음.
  하지만 *외부에서는 도달 불가*.
```

문제: RC는 "외부에서 도달 가능한가"를 직접 알 수 없다. 그건 *그래프 전역*의 속성. RC는 *각 객체의 incoming edge 수*라는 국소 합계만 가진다. 이 두 정보는 cycle이 없을 때만 일치한다.

증명 (스케치): 도달 가능 객체 집합 R = roots에서 forward closure. R에 속하는 객체는 모두 *최소 한 개의 incoming edge*를 가진다 (자기 자신이 root인 경우는 stack 카운트). 역은 성립하지 않는다 — incoming edge가 있어도 cycle 안에만 갇혀 있으면 R에 속하지 않음.

이 간극을 메우려면 (a) 주기적으로 전역 추적(cycle collector) 또는 (b) 프로그래머가 cycle 의도를 명시적으로 표현(`weak`).

### Cycle은 예외 상황인가?

"cycle은 흔하지 않으니 큰 문제 아니다"라는 주장이 있다. 실제로는 그렇지 않다. OOP에서 cycle은 *자연스럽게* 발생한다:

1. **부모-자식**: `Tree { parent, children }`
2. **Delegate 패턴**: `View → ViewController → View`
3. **Observer 패턴**: `Subject ↔ Observers`
4. **양방향 그래프**: 소셜 네트워크, 게임 엔티티
5. **Closure 캡처**: `self`를 참조하는 클로저를 self가 보유
6. **Combine/RxSwift**: subscribe된 publisher가 subscriber 보유

대부분의 *실제 앱*에서 cycle 가능성이 있는 자료구조가 등장한다. RC만 있는 시스템에서는 이 모든 곳을 프로그래머가 의식해야 한다.

---

## 😱 잘못된 이해

### 오해 1: "weak를 다 붙이면 해결된다"

비현실적이다. **모든 참조에 weak를 붙이면 모든 객체가 너무 빨리 회수된다.** weak는 자동 nil-out되므로 nil 체크 부담이 코드 전체로 퍼진다. 그리고 weak가 모든 참조라면 RC 자체가 무의미 — strong reference 없이는 객체가 살아있을 수 없다.

### 오해 2: "weak와 unowned는 같다"

전혀 다르다. **weak**: 객체가 dealloc되면 자동 nil. atomic 비용 + side table. **unowned**: nil-out 없음. 더 가볍지만, 이미 dealloc된 객체를 unowned로 접근하면 *크래시 또는 정의되지 않은 동작*.

### 오해 3: "Swift cycle은 컴파일러가 잡아준다"

NO. Swift 컴파일러는 cycle을 *전혀 감지하지 않는다*. 런타임 도구 (Instruments의 Leak Detector, MemoryGraph Debugger)로 *개발 중* 잡아야 한다. 프로덕션 cycle은 미발견 누수로 남는다.

### 오해 4: "Rust는 Rc도 cycle 안 잡는다 → Rust도 약점 동일"

표면적으로는 맞지만 깊은 차이가 있다. Rust의 빌림 검사기는 `Rc<RefCell<...>>` 같은 패턴이 *얼마나 위험한지*를 코드에 강하게 노출시킨다. 컴파일러는 cycle을 안 잡지만, *cycle을 만들기 어렵게* 한다. Rust 커뮤니티의 격언: "If you need `Rc<RefCell<T>>`, reconsider your design."

---

## ✨ 올바른 이해와 패턴

### 단순 순환 — 가장 명료한 예

```swift
class Node {
    var next: Node?
    let id: Int
    init(id: Int) { self.id = id }
    deinit { print("deinit \(id)") }
}

do {
    let a = Node(id: 1)
    let b = Node(id: 2)
    a.next = b
    b.next = a
    // do ends — a, b out of scope
}
// 출력 없음 — deinit이 호출되지 않음
```

ASCII 다이어그램:
```
스택 (do 블록 안):
  ┌────┐  ┌────┐
  │ a  │  │ b  │
  └─┬──┘  └─┬──┘
    │       │
    ▼       ▼
  ┌────┐  ┌────┐
  │ N1 │◀─│ N2 │
  │next├─▶│next│
  └────┘  └────┘
   count=2  count=2  (stack + cross-ref)

스택 끝난 후:
  ┌────┐  ┌────┐
  │ N1 │◀─│ N2 │
  │next├─▶│next│
  └────┘  └────┘
   count=1  count=1   ← 외부 도달 불가하지만 회수 못 함
```

### 해결: weak로 끊기

```swift
class Node {
    weak var next: Node?     // ← weak로 변경
    let id: Int
    // ...
}
```

이제 `b.next = a`가 weak 참조이므로 a의 strong count는 늘지 않음. 외부 참조 끊기면 a의 count = 0 → a 해제 → b의 count도 줄어듦 → b 해제.

### 부모-자식 패턴

가장 흔한 cycle. 트리 자료구조:

```swift
class TreeNode {
    let value: Int
    weak var parent: TreeNode?    // ← 부모는 weak
    var children: [TreeNode] = []
    init(_ v: Int) { self.value = v }
}
```

**규칙**: "되돌아오는" 참조 (자식 → 부모)는 weak. 그래프의 *생애주기 의미*를 결정하는 참조 (부모 → 자식)는 strong.

### Delegate 패턴 — Cocoa의 전형

```swift
protocol ButtonDelegate: AnyObject {
    func buttonClicked()
}

class Button {
    weak var delegate: ButtonDelegate?    // ← delegate는 weak
}

class ViewController: UIViewController, ButtonDelegate {
    let button = Button()
    override func viewDidLoad() {
        button.delegate = self    // strong if not weak above → cycle!
    }
    func buttonClicked() { ... }
}
```

ViewController가 Button을 강하게 보유, Button이 ViewController를 약하게 참조. ViewController가 닫히면 정상 해제.

### Closure 캡처

```swift
class Downloader {
    var onComplete: (() -> Void)?
    func start() {
        URLSession.shared.dataTask(with: url) { [weak self] data, _, _ in
            //                              ^^^^^^^^^^^^ capture list
            guard let self = self else { return }
            self.handle(data)
        }.resume()
    }
}
```

`[weak self]`가 없으면: 클로저가 self를 strong 캡처 → Downloader가 URLSession을 통해 self의 클로저를 보유 → 간접 cycle.

### `unowned` 사용 — 더 가볍지만 위험

```swift
class Customer {
    let name: String
    var card: CreditCard?
    init(name: String) { self.name = name }
}
class CreditCard {
    let number: UInt64
    unowned let customer: Customer    // ← Customer가 항상 살아있다고 가정
    init(number: UInt64, customer: Customer) {
        self.number = number
        self.customer = customer
    }
}
```

CreditCard는 Customer 없이 존재할 수 없다 — Customer가 *반드시 더 오래 산다*는 의미적 보장. unowned는 weak보다 빠르지만, 만약 가정이 깨지면 크래시.

### weak vs unowned 비교

| 특성 | `weak` | `unowned` |
|---|---|---|
| 자동 nil | ✓ | ✗ |
| Optional 강제 | ✓ (`T?`) | ✗ (`T`) |
| atomic 비용 | 있음 (side table) | 적음 |
| 크래시 위험 | 없음 (nil 체크) | 있음 (dangling) |
| 사용처 | 객체가 먼저 죽을 수 있을 때 | 객체 lifetime이 더 길 거 확신할 때 |
| 성능 | 느림 | 빠름 |

### Python의 다른 선택 — Cycle Collector

```python
class Node:
    def __init__(self):
        self.next = None
    def __del__(self):
        print("dealloc")

a = Node(); b = Node()
a.next = b; b.next = a
del a; del b
# ... 잠시 후 cycle collector가 발견해 회수
import gc; gc.collect()
# 출력: dealloc, dealloc
```

Python은 cycle을 *자동으로* 회수한다. 비용: 주기적 추적 (수 ms STW), `__del__`이 있는 cycle은 `gc.garbage`에 쌓아 안전성 양보. Swift는 이 모든 trade-off를 거부했다.

### Rust의 같은 패턴

```rust
use std::rc::{Rc, Weak};
use std::cell::RefCell;

struct Node {
    parent: RefCell<Weak<Node>>,
    children: RefCell<Vec<Rc<Node>>>,
    value: i32,
}

let root = Rc::new(Node {
    parent: RefCell::new(Weak::new()),
    children: RefCell::new(vec![]),
    value: 1,
});
let child = Rc::new(Node {
    parent: RefCell::new(Rc::downgrade(&root)),  // Weak로 부모 참조
    children: RefCell::new(vec![]),
    value: 2,
});
root.children.borrow_mut().push(child);
```

Rust도 같은 패턴: 부모는 `Weak`, 자식은 `Rc`. 차이: Rust는 `Rc<RefCell<...>>` 자체가 *시각적으로* 무겁고, 빌림 검사기가 일관성을 강제한다.

---

## 🔬 내부 동작 원리

### Swift의 weak 구현 — Side Table

Swift는 weak 참조를 효율적으로 처리하려고 *side table*을 사용한다.

```
일반 객체 (weak 참조 없음):
┌─────────────────┐
│ isa             │
│ refcount (inline)│
│ instance vars   │
└─────────────────┘

weak 참조가 생기는 순간:
┌─────────────────┐    ┌──────────────────┐
│ isa             │───▶│ Side Table       │
│ pointer to side │    │  strong count    │
│ table           │    │  weak count      │
│ instance vars   │    │  pointer to obj  │
└─────────────────┘    └──────────────────┘
```

weak 참조는 side table을 가리킨다. 객체가 dealloc되어도 side table은 *weak count > 0인 동안 유지*. weak 참조 접근 시 side table을 통해 객체가 살아있는지 확인 (살아있으면 strong 카운트 1 증가시켜 안전하게 사용, 죽었으면 nil 반환).

이 메커니즘이 **weak가 atomic + 추가 메모리 비용**을 갖는 이유다.

### unowned 구현 — 더 단순

```
unowned 참조:
  객체에 직접 포인터 (refcount 영향 없음)
  객체 dealloc 시 unowned는 그대로 — dangling!
  Swift는 unowned 접근 시 *deallocation flag*를 체크
  flag가 켜져 있으면 → 크래시 (better than UB)
```

Swift `unowned`는 *safe unowned*(검사 비용)과 *unowned(unsafe)*(C 포인터처럼) 두 종류가 있다.

### Bacon Recycler — 학술적 해결

Bacon이 제안한 cycle collector 알고리즘:

```
on refcount decrement of obj:
    if count > 0:
        mark obj as "purple" (suspected cycle root)
        add to potential cycle root list

periodically:
    for each purple obj:
        do trial deletion (local trace from obj)
        if all reachable objs reachable only via obj's outgoing:
            it's a cycle — collect
        else:
            unmark
```

핵심 아이디어: *국소 추적*. 의심 객체에서 시작해 *제한된 영역만* 탐색. 전역 추적 GC만큼 비싸지 않지만 cycle을 잡는다. Python의 cycle collector도 비슷한 원리.

### 왜 Apple은 이걸 안 했나?

기술적으로 가능하지만 디자인 선택:
1. **결정성 우선** — cycle collector는 비결정 시점에 실행
2. **단순한 멘탈 모델** — "count 0 = 회수" 한 줄로 끝
3. **프로그래머 인지** — cycle은 디자인 결함, 가시화해야 함
4. **성능 예측성** — cycle scan은 워크로드에 따라 변동

Apple WWDC 2011 ARC 발표에서 명시: "Cycles are programmer errors, not language responsibilities."

---

## 💻 실험으로 확인하기

### 실험 1: weak로 끊기 전후

```swift
class Owner { var pet: Pet?; let id: Int; init(id: Int) { self.id = id }; deinit { print("Owner \(id) deinit") } }
class Pet   { var owner: Owner?; let id: Int; init(id: Int) { self.id = id }; deinit { print("Pet \(id) deinit") } }

func test() {
    let o = Owner(id: 1); let p = Pet(id: 1)
    o.pet = p; p.owner = o
}
test()
print("Done")
// 출력: Done   ← 누수!

// Pet.owner를 weak로 바꾸면:
// 출력: Owner 1 deinit, Pet 1 deinit, Done
```

### 실험 2: weak의 자동 nil

```swift
class A { let id: Int; init(_ i: Int) { id = i }; deinit { print("A\(id) deinit") } }

weak var w: A?
do {
    let strong = A(1)
    w = strong
    print("weak still: \(w?.id ?? -1)")    // "weak still: 1"
}
print("weak now: \(w?.id ?? -1)")          // "weak now: -1" (nil!)
```

객체가 dealloc되는 순간 weak 참조가 자동으로 nil로 바뀐다.

### 실험 3: unowned 크래시 재현

```swift
class A { let id: Int; init(_ i: Int) { id = i }; deinit { print("A\(id) deinit") } }
class B { unowned let a: A; init(_ a: A) { self.a = a } }

var b: B?
do {
    let a = A(1)
    b = B(a)
}
print(b!.a.id)   // 💥 Crash: unowned reference to deallocated object
```

unowned는 lifetime을 잘못 가정하면 크래시. 컴파일러는 검출 못 함.

### 실험 4: Python의 자동 cycle 처리

```python
import gc
class N:
    def __init__(self, id): self.id = id; self.next = None
    def __del__(self): print(f"N{self.id} del")

a = N(1); b = N(2); a.next = b; b.next = a
del a; del b
print("before gc")
gc.collect()
print("after gc")
# 출력:
#   before gc
#   N1 del   (or N2 del)
#   N2 del
#   after gc
```

Python의 cycle collector가 명시적으로 동작한다.

---

## 📊 측정

### Cycle 누수의 실제 비용

iOS 앱 사례 (Twitter, 2017 blog post):

- 한 ViewController가 메모리에 *영구* 남음
- 매번 view 표시 시 새 인스턴스 생성, 이전 해제 안 됨
- 메모리: 10분 사용 시 +50MB
- 발견: Instruments의 Allocations + Leaks
- 원인: closure가 self를 strong 캡처 (한 줄 빠진 `[weak self]`)

이런 누수는 *코드 리뷰로 잡기 어렵다*. Instruments 같은 동적 분석이 필수.

### weak 비용 측정

```swift
class A {}
let a = A()
weak var w: A? = a

var x: A?
let iters = 10_000_000
let start = Date()
for _ in 0..<iters {
    x = w   // weak read
}
print(Date().timeIntervalSince(start))    // ~ 1.2s (~120 ns per read)
```

비교 대상: strong 읽기는 ~0.5s, unowned는 ~0.7s. weak가 가장 느림 (side table lookup + atomic).

### Cycle Collector vs 수동 weak 비용

| 방식 | 메모리 누수 | CPU 비용 | 프로그래머 인지 부담 |
|---|---|---|---|
| RC만 (Swift naive) | 발생 가능 | 낮음 | 매우 높음 |
| RC + weak/unowned | 거의 없음 | weak: 보통 | 높음 |
| RC + cycle collector (Python) | 거의 없음 | 주기적 STW | 낮음 |
| 추적 GC (Java) | 없음 (cycle 자동) | GC pause | 낮음 |
| Rust 소유권 | 없음 (compile error) | 0 | 매우 높음 (학습) |

trade-off가 명확하다: **인지 부담 ↔ 런타임 비용 ↔ 누수 위험** 삼각관계.

---

## 🤔 트레이드오프

### weak vs unowned 선택

- 객체가 *나보다 먼저 죽을 가능성*이 있다 → `weak`
- *내가 먼저 죽는다* 또는 *동시에 죽는다*가 보장됨 → `unowned`
- 성능이 중요하고 lifetime 확신함 → `unowned`
- 의심스러우면 `weak` (안전)

### Cycle Collector 도입 trade-off

도입하면:
- 누수 방지 자동화
- 프로그래머 인지 부담 감소
- 비결정 일시정지 발생
- 메모리 헤드룸 필요 (suspect set)
- 결정적 회수 약속이 깨짐

Apple은 도입 안 함, Python은 도입함. 두 결정 모두 정당하다.

### Rust의 또 다른 선택

Rust는 cycle을 *어렵게 만든다*. `Rc<RefCell<...>>`을 써야만 cycle 가능 — 그 자체로 코드가 *징그러워* 보임. 이는 "디자인 결함이니 다시 생각하라"는 *언어가 보내는 신호*다. Swift는 이런 마찰이 없어 cycle 코드가 *자연스러워* 보이는 게 함정.

---

## 📌 핵심 정리

- RC의 cycle 약점은 *구조적*: 국소 정보로는 전역 도달성을 결정 못 함.
- Swift는 `weak`/`unowned`로 프로그래머에게 cycle 의도 명시 요구.
- `weak`: 자동 nil, atomic, side table. `unowned`: nil-out 없음, 더 빠름, 크래시 위험.
- Python은 cycle collector로 자동 처리 — 결정성 양보.
- Rust도 `Rc`에 동일 약점, `Weak`로 해결.
- 프로그래머 인지 부담은 RC 시스템의 *숨겨진 비용*.

---

## 🤔 생각해볼 문제

**Q1. 정보 이론적으로 RC가 cycle을 못 잡는다는 것을 증명에 가깝게 설명하라. "왜 incoming edge count로는 도달 가능성을 결정할 수 없는가?"**

해설: 도달 가능성은 그래프 G의 *전역 속성*이다 — root 집합 R에서 시작해 forward edge로 도달 가능한 모든 정점을 구해야 안다. 이 계산은 transitive closure로 O(V+E). RC는 각 정점에 *국소 정보* — `indegree(v)` (incoming edge 수)만 유지한다. 주장: `indegree(v) > 0`은 `reachable(v)`의 *필요* 조건이지 *충분* 조건이 아니다. 반례: 두 정점 u, v가 서로만 가리키는 cycle을 만들고 (u → v, v → u), R과 분리하면, `indegree(u) = indegree(v) = 1` 이지만 `reachable(u) = reachable(v) = false`. 일반화: G에서 root에서 도달 불가능한 strongly connected component (SCC)가 있으면, 그 안의 모든 정점은 `indegree > 0`을 가지지만 도달 불가능. RC가 이를 못 잡는 이유는 *SCC를 감지하려면 그래프 순회가 필요*하기 때문 — 이는 *전역* 작업으로 RC의 국소성 원칙에 위배. 더 깊은 통찰: Bacon은 "GC와 RC의 정보량 차이는 *지수적이 아니라 SCC 단위*"라고 정리한다 — cycle collector는 SCC만 detect하면 되므로 풀-스캔 GC보다 *훨씬 가벼울 수 있다*. 이게 Python cycle collector가 효율적인 이유. RC + SCC detection = 완전한 메모리 관리 시스템.

**Q2. `weak`와 `unowned`의 선택이 왜 *언어 디자인의 어려운 결정*인가? 둘 중 하나만 있는 언어 (예: ObjC 옛날에는 `unsafe_unretained`만 있었음)에서 어떤 문제가 발생했는지 추측하라.**

해설: weak와 unowned는 같은 문제(strong cycle 끊기)의 *다른 안전성 보장*을 제공한다. weak: 안전성 최우선, 비용 있음. unowned: 성능 최우선, 위험 있음. 둘 다 있는 이유: 프로그래머에게 *trade-off 선택권*을 주기 위해. 만약 weak만 있다면: (1) lifetime을 확신할 수 있는 자리에서도 atomic 비용을 강제로 지불 — 성능 비효율. (2) 모든 참조가 Optional이 되어 nil 체크 코드 증가. (3) `unowned let` 같은 *불변 참조*를 표현 못 함 (weak는 본질적으로 var). 만약 unowned만 있다면 (ObjC `unsafe_unretained` 시대): (1) 객체 lifetime 가정이 깨지면 *그 자리에서* 크래시 또는 EXC_BAD_ACCESS. (2) 누가 누구를 살려야 하는지 명시적 코드 작성 부담. (3) 동시성 환경에서 race condition으로 dangling. ObjC 시절 `unsafe_unretained`로 인한 크래시가 너무 많아 Apple은 ARC와 함께 *진정한 weak*를 도입했다. 디자인의 어려움은 (a) 두 종류를 *언제 쓰는지* 가르치는 것, (b) IDE/컴파일러가 *잘못된 선택*을 어떻게 잡아내는지, (c) `weak` 비용을 *얼마나 낮출 수 있는지*. Swift는 side table로 weak 비용을 줄이려 했지만 여전히 atomic op는 피할 수 없다. 결국 RC 시스템에서 cycle 해결책 자체가 *제2의 RC 시스템*처럼 무거워진다 — 이게 Apple이 cycle을 "programmer responsibility"로 남긴 근본 이유 중 하나.

**Q3. Swift, Python, Rust 셋이 cycle을 다루는 방식의 *철학적 차이*를 정리하라. 각 언어가 "프로그래머에게 무엇을 기대하는가"라는 관점에서.**

해설: 세 언어의 cycle 처리는 그들의 *세계관*을 압축한다. **Swift**: "프로그래머는 객체 관계의 *의미*를 이해해야 한다." Cycle은 디자인 결함의 신호. weak/unowned를 명시함으로써 코드는 "parent-child인지, delegate인지, 동등 관계인지"를 *문서화*한다. 프로그래머에게 기대: *분석적 사고*. 비용: 누수 위험, 인지 부담. **Python**: "프로그래머는 일을 빨리 끝내야 한다." Cycle은 언어가 해결할 문제. 프로그래머는 *알고리즘*에 집중. 프로그래머에게 기대: *생산성과 명확성*. 비용: 비결정 GC, `__del__` 제약, finalizer 신뢰성. **Rust**: "프로그래머는 ownership을 통해 lifetime을 *설계*해야 한다." Cycle은 거의 발생하지 않게 *디자인을 강제*. `Rc<RefCell<T>>`를 쓰는 것 자체가 코드 냄새. 프로그래머에게 기대: *정밀한 모델링*. 비용: 학습 곡선, 리팩터링 부담. 흥미로운 점은 **모든 선택이 정합적**이라는 것 — Swift의 결정성, Python의 단순성, Rust의 안전성은 각각 그 언어 전체 디자인과 일치한다. cycle 처리만 따로 보면 어느 쪽이 "더 낫다"고 말할 수 없다. 모바일 앱 개발의 trade-off (메모리, 결정성)에서는 Swift 모델이 적합, 데이터 분석 (생산성)에서는 Python 모델이 적합, 시스템 프로그래밍 (안전성, 성능)에서는 Rust 모델이 적합. 한 가지 통찰: **언어가 어떤 cycle 처리를 선택하는가는 언어가 어떤 *문제 영역*을 진지하게 생각하는가의 신호**다.

---

<div align="center">

**[⬅️ 이전: GC vs ARC](./03-gc-vs-arc.md)** | **[다음: ARC의 진짜 비용 ➡️](./05-arc-real-cost.md)**

</div>
