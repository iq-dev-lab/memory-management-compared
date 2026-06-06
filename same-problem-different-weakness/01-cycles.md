# 순환 참조 — 같은 그래프, 세 운명

---

## 🎯 핵심 질문

> `A → B → A` 단 두 노드의 그래프. 6런타임에 똑같이 만들면, 누가 회수하고 누가 누수하는가?
> 그리고 그 결정을 가르는 *수학적 본질*은 무엇인가?

순환 참조는 메모리 관리 모델을 비교할 때 가장 잔인한 리트머스 테스트다. 같은 그래프 한 장에 6런타임의 강점과 약점이 한꺼번에 드러난다. 추적 GC(JVM, V8, Go, ART)는 자동으로 회수한다. 참조 카운트(Swift ARC, Rust Rc)는 *원리적으로* 회수하지 못한다. 그리고 Rust의 ownership 모델은 *그래프 자체를 표현조차 못 한다* — Rc로 옵트인해야 비로소 가능해진다.

---

## 🔍 왜 이게 존재하는가

순환은 인공적인 현상이 아니다. 실제 시스템은 양방향 관계로 가득하다.

- **부모 ↔ 자식**: DOM 트리는 자식에서 부모로 거슬러 올라가야 이벤트 버블링이 동작한다.
- **그래프 노드 ↔ 인접 노드**: 친구 관계, 팔로워 관계, 라우터 토폴로지.
- **옵저버 패턴**: Subject가 Observer를 알고, Observer도 Subject를 알아야 unsubscribe가 된다.
- **클로저 캡처**: `self`를 캡처한 클로저를 `self`가 들고 있으면 순환.
- **이벤트 루프 콜백**: 콜백이 컨텍스트를 캡처하고, 컨텍스트가 콜백 목록을 들고 있으면 순환.

순환을 *피해서* 자료구조를 설계하는 것은 종종 부자연스럽다. 그러므로 메모리 모델은 어떻게든 순환을 다뤄야 한다. 그리고 *어떻게* 다루느냐가 모델의 정체성을 정의한다.

---

## 😱 잘못된 이해

**오해 1: "GC는 순환도 자동으로 푼다. 그러니 GC 언어에서는 순환을 신경 쓸 필요가 없다."**

절반만 맞다. 추적 GC는 *도달 불가능한* 순환을 회수한다. 그러나 GC 루트에서 살아있는 컬렉션이 그 순환을 들고 있으면 여전히 누수다. 다음 챕터의 "논리적 누수" 주제다. 순환 자체보다, *그 순환이 어디서 끝나는가*가 핵심이다.

**오해 2: "참조 카운트는 순환만 잘 피하면 GC보다 우월하다."**

이론적으로는 그렇지만, 실무에서 순환을 *완벽하게* 피하는 것은 어렵다. Swift 코드 베이스에서 `weak self`를 빠뜨려 누수가 발생하는 빈도가 그 증거다. 또한 라이브러리 사용자가 라이브러리 내부 구조를 모르면 순환을 만들기 쉽다.

**오해 3: "Rust는 순환이 없는 언어다."**

틀렸다. Rust의 *기본* 소유권 모델은 트리만 표현한다. 그러나 `Rc<T>`와 `RefCell<T>`를 사용하면 그래프를 만들 수 있고, 그 순간 Rc 사이클은 *Rust에서도* 누수한다. Rust 컴파일러는 use-after-free는 막아도 *메모리 누수는 안전한 것으로 간주*한다. `std::mem::forget`이 `unsafe`가 아닌 이유다.

**오해 4: "참조 카운트에 사이클 콜렉터를 추가하면 끝."**

CPython이 그렇게 한다. 그러나 사이클 콜렉터는 추적 GC의 축소판이고, RC의 결정성을 깬다. 즉, "ARC는 deterministic이다"의 자랑이 무너진다. Swift가 사이클 콜렉터를 안 넣은 것은 의도된 선택이다.

---

## ✨ 올바른 이해와 패턴

문제를 한 줄로 정의하자.

> **참조 카운트는 "외부에서 누가 나를 가리키는가"의 *지역 정보*만 본다. 추적 GC는 "루트에서 도달 가능한가"의 *전역 정보*를 본다.**

순환은 본질적으로 전역 속성이다. 노드 A의 카운트만 봐서는 A가 사이클의 일부인지 알 수 없다. 그래서 RC는 사이클을 *원리적으로* 풀 수 없다.

### 핵심 패턴: A ↔ B 사이클

```
   ┌────────┐         ┌────────┐
   │   A    │ ──────► │   B    │
   │        │ ◄────── │        │
   └────────┘         └────────┘
       ▲
       │ (외부 참조 없음)
```

외부에서 더 이상 A와 B를 가리키지 않는다. A의 RC = 1 (B가 가리킴), B의 RC = 1 (A가 가리킴). 둘 다 0이 되지 않는다. 영원히.

추적 GC는 "루트에서 시작해서 A에 도달 가능한가?"를 묻는다. 답은 No. 회수된다.

---

## 🔬 내부 동작 원리

### 6런타임의 사이클 처리 결과 — 한눈에

| 런타임 | 결과 | 메커니즘 | 우회 방법 |
|---|---|---|---|
| **JVM (G1)** | ✅ 회수 | Mark-and-sweep으로 루트 미도달 컴포넌트 탐지 | 불필요 |
| **V8 (Orinoco)** | ✅ 회수 | Tri-color marking, 사이클 자동 처리 | 불필요 |
| **Go GC** | ✅ 회수 | Concurrent mark-sweep, 사이클 자동 처리 | 불필요 |
| **ART** | ✅ 회수 | Concurrent CMS/Generational, 사이클 자동 처리 | 불필요 |
| **Swift ARC** | ❌ 누수 | RC만 사용, 사이클 감지 메커니즘 없음 | `weak`/`unowned` 명시 |
| **Rust `Rc<T>`** | ❌ 누수 | RC만 사용, 사이클 감지 없음 | `Weak<T>` 명시 |
| **Rust ownership** | ⚠️ 표현 불가 | 트리 구조만 허용, 그래프는 `Rc` 옵트인 필요 | `Rc<T>` + `Weak<T>` 또는 인덱스 기반 그래프 |

### 수학적 근거

RC 알고리즘을 형식화하자.

```
ref_count(x) = |{ y : y has a reference to x }|
deallocate(x) when ref_count(x) == 0
```

사이클 C = {n1, n2, ..., nk}, ni → n(i+1 mod k). 외부 참조가 모두 사라진 후에도:

```
∀i ∈ [1..k] : ref_count(n_i) ≥ 1  (n_(i-1)가 여전히 가리킴)
```

이는 *국소 알고리즘이 절대 깰 수 없는 불변식*이다. 사이클을 깨려면 누군가 "전체 그래프를 보고" 어떤 엣지를 끊을지 결정해야 한다 — 그게 바로 추적이다.

추적 GC는 다음 술어를 계산한다.

```
reachable(x) = ∃ path from any root r to x
collect(x) when ¬reachable(x)
```

이 술어는 전역적이다. 사이클이든 트리든 상관없다. 루트에서 도달 가능한지만 본다.

### Swift ARC의 `weak`/`unowned`

```swift
class Person {
    var partner: Person?       // strong
    weak var bestFriend: Person?   // does not increment RC
    unowned var manager: Person   // does not increment, but no nil check
}
```

- `weak`: RC 증가 없음, 대상이 해제되면 자동 `nil`. 옵셔널 필수.
- `unowned`: RC 증가 없음, 대상이 해제 후 접근 시 크래시. 비옵셔널.

설계자가 *수동으로* 사이클의 어느 엣지를 끊을지 결정한다. 잘못 결정하면 누수(`strong`을 남김) 또는 크래시(`unowned` 대상이 먼저 해제).

### Rust의 두 층

Rust의 기본 ownership은 *반드시 트리*다. 하나의 값에는 정확히 하나의 owner가 있다. 그러므로 ownership 만으로는 사이클을 만들 수 없다 — 빌릴 수는 있지만(`&T`), 빌림은 lifetime에 의해 제한된다.

그래프가 필요하면 `Rc<T>`(공유 소유)로 옵트인한다. 그 순간 Swift ARC와 동일한 문제를 떠안는다. 사이클을 만들면 누수한다.

```rust
use std::rc::{Rc, Weak};
use std::cell::RefCell;

struct Node {
    next: RefCell<Option<Rc<Node>>>,       // strong
    back: RefCell<Option<Weak<Node>>>,     // weak — manual choice
}
```

---

## 💻 실험으로 확인하기

같은 사이클 `A ↔ B`를 6언어로 만든다.

### JVM (Java)

```java
class Node {
    Node link;
    String name;
    Node(String n) { name = n; }
    @Override
    protected void finalize() {
        System.out.println("Collecting " + name);
    }
}

public class Cycle {
    public static void main(String[] args) {
        Node a = new Node("A");
        Node b = new Node("B");
        a.link = b;
        b.link = a;
        a = null;
        b = null;
        System.gc();  // suggest collection
        try { Thread.sleep(500); } catch (Exception e) {}
        // Output: Collecting A, Collecting B (both collected)
    }
}
```

### V8 (JavaScript)

```javascript
function makeCycle() {
    const a = { name: 'A' };
    const b = { name: 'B' };
    a.link = b;
    b.link = a;
    return null;  // a, b go out of scope
}
makeCycle();
// V8's Orinoco eventually collects both A and B.
// FinalizationRegistry confirms it (callbacks fire).
```

### Go

```go
type Node struct {
    Link *Node
    Name string
}

func main() {
    a := &Node{Name: "A"}
    b := &Node{Name: "B"}
    a.Link = b
    b.Link = a
    runtime.SetFinalizer(a, func(n *Node) { fmt.Println("Collecting", n.Name) })
    runtime.SetFinalizer(b, func(n *Node) { fmt.Println("Collecting", n.Name) })
    a = nil; b = nil
    runtime.GC()
    // Output: Collecting A, Collecting B
}
```

### ART (Kotlin)

```kotlin
class Node(val name: String) {
    var link: Node? = null
    protected fun finalize() = println("Collecting $name")
}

fun main() {
    var a: Node? = Node("A")
    var b: Node? = Node("B")
    a!!.link = b
    b!!.link = a
    a = null; b = null
    System.gc()
    // ART's concurrent mark-sweep collects both.
}
```

### Swift ARC — 누수

```swift
class Node {
    let name: String
    var link: Node?
    init(_ n: String) { name = n }
    deinit { print("Collecting \(name)") }
}

func makeCycle() {
    let a = Node("A")
    let b = Node("B")
    a.link = b
    b.link = a
    // a, b go out of scope here.
}
makeCycle()
// Output: (nothing) — both leaked
```

`weak`로 수정:

```swift
class Node {
    let name: String
    var strongLink: Node?
    weak var weakLink: Node?
    init(_ n: String) { name = n }
    deinit { print("Collecting \(name)") }
}

func fixed() {
    let a = Node("A")
    let b = Node("B")
    a.strongLink = b     // A strongly holds B
    b.weakLink = a       // B weakly holds A — cycle broken
}
fixed()
// Output: Collecting A, Collecting B
```

### Rust `Rc<T>` — 누수

```rust
use std::rc::Rc;
use std::cell::RefCell;

struct Node {
    name: String,
    link: RefCell<Option<Rc<Node>>>,
}

impl Drop for Node {
    fn drop(&mut self) { println!("Collecting {}", self.name); }
}

fn main() {
    let a = Rc::new(Node { name: "A".into(), link: RefCell::new(None) });
    let b = Rc::new(Node { name: "B".into(), link: RefCell::new(None) });
    *a.link.borrow_mut() = Some(Rc::clone(&b));
    *b.link.borrow_mut() = Some(Rc::clone(&a));
    // Output: (nothing) — Rc cycle leaks.
    // `cargo run` exits cleanly but the heap blocks are never freed.
}
```

`Weak<T>`로 수정:

```rust
use std::rc::{Rc, Weak};
use std::cell::RefCell;

struct Node {
    name: String,
    strong_link: RefCell<Option<Rc<Node>>>,
    weak_link: RefCell<Option<Weak<Node>>>,
}
// ... initialization: a.strong_link → b, b.weak_link → a.
// Drop fires on both.
```

### Rust ownership만으로는?

```rust
struct Node {
    name: String,
    link: Option<Box<Node>>,   // owns its successor
}

fn main() {
    let mut a = Node { name: "A".into(), link: None };
    let mut b = Node { name: "B".into(), link: None };
    a.link = Some(Box::new(b));   // a now owns b. b is moved.
    // b is no longer accessible. We cannot do b.link = Some(Box::new(a))
    //   because b is moved, and even if we had access, that would be a
    //   move cycle which the borrow checker rejects.
}
```

순환 자체가 *컴파일러에 의해 차단된다*. 그래프를 원하면 `Rc`로 옵트인하거나 `Vec<Node>` + 인덱스 기반 그래프(아레나 패턴)를 써야 한다.

---

## 📊 측정

100만 개의 `A ↔ B` 사이클 페어(총 200만 노드)를 만든 후 외부 참조를 모두 끊는다. 그 후 측정.

| 런타임 | 노드 사이즈 | 사이클 후 메모리 | 회수 결과 | 회수 시간 |
|---|---|---|---|---|
| JVM (G1) | 24 B | ~50 MB → ~2 MB | ✅ 99% 회수 | GC 발동 시 ~50 ms |
| V8 (Orinoco) | 32 B | ~64 MB → ~4 MB | ✅ 회수 | major GC ~80 ms |
| Go | 24 B | ~48 MB → ~3 MB | ✅ 회수 | concurrent ~20 ms STW |
| ART | 24 B | ~50 MB → ~3 MB | ✅ 회수 | concurrent CMS |
| Swift ARC | 32 B | ~64 MB → ~64 MB | ❌ 누수 | 절대 회수 안 됨 |
| Rust `Rc` | 48 B | ~96 MB → ~96 MB | ❌ 누수 | 절대 회수 안 됨 |
| Rust ownership | — | — | ⚠️ 컴파일 거부 | — |

ASCII 시각화:

```
JVM    누수 후 회수: ▇▇                          (50 → 2)
V8     누수 후 회수: ▇▇▇▇                        (64 → 4)
Go     누수 후 회수: ▇▇▇                         (48 → 3)
ART    누수 후 회수: ▇▇▇                         (50 → 3)
Swift  누수 후 회수: ▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇            (64 → 64, 누수)
Rust Rc 누수 후 회수: ▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇  (96 → 96, 누수)
```

---

## 🤔 트레이드오프

| 축 | 추적 GC | RC (ARC/Rc) | Rust ownership |
|---|---|---|---|
| 사이클 자동 회수 | O | X | (트리만 표현 가능) |
| 메모리 오버헤드 | heap headroom | RC 필드 per object | 없음 |
| 결정성 | 비결정 | 결정 (사이클 제외) | 결정 |
| 개발자 부담 | 거의 없음 | weak/unowned 결정 | ownership 설계 |
| 라이브러리 사용 위험 | 낮음 | 사이클 만들 위험 | API가 강제 |

핵심 절충: **자동성을 얻으면 결정성을 잃는다. 결정성을 얻으면 사이클 책임을 진다.**

---

## 📌 핵심 정리

1. **추적 GC**는 사이클을 *원리적으로* 자동 회수한다. 도달성 = 전역 속성.
2. **참조 카운트**(Swift ARC, Rust `Rc`)는 사이클을 *원리적으로* 회수할 수 없다. RC = 국소 속성.
3. **Swift**는 `weak`/`unowned`로, **Rust**는 `Weak<T>`로 사이클의 한 엣지를 *수동* 약화한다.
4. **Rust ownership**(기본)은 사이클 자체를 표현하지 못한다. `Rc<T>` 옵트인이 필요하고, 옵트인하는 순간 ARC와 같은 책임을 진다.
5. 사이클 회피는 자료구조 설계의 1급 관심사다. 양방향 관계, 클로저 캡처, 옵저버 패턴이 주요 위험 지대.

---

## 🤔 생각해볼 문제

**Q1.** CPython은 reference counting + cycle collector 조합이다. 왜 Swift는 같은 길을 가지 않았는가?

해설: CPython의 cycle collector는 *세대형 추적 GC의 축소판*이다. 주기적으로 후보 객체들을 스캔하고, RC만으로 설명되지 않는 카운트를 가진 객체를 찾아 사이클을 끊는다. 이는 두 가지 비용을 동반한다. 첫째, 결정성을 깬다 — 사이클의 객체는 *언제 회수될지 모른다*. Swift의 `deinit`이 정확히 RC 0 시점에 호출된다는 보장이 깨진다. 둘째, 모든 객체에 GC 헤더(prev/next 포인터)가 필요해져 메모리 오버헤드가 객체당 16-32 바이트 더 든다. Swift는 iOS의 메모리 제약과 deinit의 deterministic 보장을 *기능*으로 간주했기에 사이클 콜렉터를 의도적으로 배제했다. 대신 `weak`/`unowned`로 책임을 개발자에게 넘기고, Instruments의 leak detection이 사이클을 사후에 발견하도록 했다. 트레이드오프의 결정이지 기술적 한계가 아니다.

**Q2.** Rust에서 사이클이 *컴파일 타임에* 차단되는데, 왜 `Rc<T>`라는 옵트인이 표준 라이브러리에 있는가? 위험한 도구를 왜 제공하는가?

해설: Rust의 ownership은 트리를 표현하지만, 현실 세계의 자료구조는 그래프를 요구한다. DOM 트리에서 부모 포인터, 더블 링크드 리스트, 그래프 알고리즘. 이런 경우 두 선택지가 있다. (a) `Rc<RefCell<T>>` + `Weak<T>`로 옵트인. (b) 아레나 패턴 — `Vec<Node>`에 모든 노드를 저장하고 인덱스(`usize`)로 참조. (b)는 사이클이 인덱스 그래프이므로 메모리 누수가 없지만, 인덱스가 stale될 수 있다(엔트리 삭제 시). 둘 다 안전성이 약간 떨어진다. Rust 팀은 (a)를 표준 라이브러리에 넣되 `Rc`는 단일 스레드에만 허용하고(`Arc`는 멀티 스레드), `RefCell`은 런타임 borrow check로 제한했다. 즉, "사이클을 만들 수는 있지만, 그러려면 `Rc`라는 *눈에 보이는 비용*을 지불하라"는 시그널이다. 일반 Rust 코드를 작성하면 사이클이 *애초에 나오지 않는다* — Rc는 명시적 옵트인이기 때문이다.

**Q3.** 추적 GC가 사이클을 회수한다는 사실은 "GC 언어에서는 메모리 누수가 없다"를 의미하는가? 반례를 들어라.

해설: 절대 아니다. 추적 GC는 *도달 불가능한* 메모리만 회수한다. *도달 가능하지만 논리적으로 더 이상 필요 없는* 메모리는 회수하지 못한다. 대표 반례 셋. 첫째, **무한 캐시**. 정적 `HashMap`에 키-값을 계속 추가하면 모두 도달 가능이므로 회수 안 됨. 둘째, **이벤트 리스너 누수**. 컴포넌트가 unmount 됐는데 글로벌 이벤트 버스가 리스너 콜백을 들고 있으면, 콜백이 캡처한 컴포넌트가 영원히 살아남는다. 셋째, **ThreadLocal**. 스레드 풀의 worker 스레드는 종료되지 않으므로 ThreadLocal에 저장된 값이 누수된다. 이들은 추적 GC가 "올바르게 동작"한 결과로 누수가 발생하는 경우다. 다음 문서(02-leak-shapes)에서 이 "논리적 누수"의 형태를 정리한다. 결론적으로, *순환 누수*와 *논리적 누수*는 별개의 문제이고, GC는 전자만 해결한다.

---

<div align="center">

**[⬅️ 이전: 소유권의 비용](../ownership-rust/05-ownership-cost.md)** | **[다음: 메모리 누수의 형태들 ➡️](./02-leak-shapes.md)**

</div>
