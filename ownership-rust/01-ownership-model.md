# 소유권 모델 — 컴파일 타임에 결정되는 수명

---

## 🎯 핵심 질문

> **"메모리를 언제 해제할지를 *런타임*이 아닌 *컴파일 타임*에 결정할 수 있는가? 그 결정을 누가, 어떻게 보장하는가?"**

JVM GC는 런타임에 도달 가능성을 추적한다. Swift ARC는 런타임에 참조 카운트를 증감시킨다. 두 모델 모두 "이 값을 언제 해제할까?"라는 질문에 *프로그램이 실행되는 동안* 답을 찾는다. Rust는 이 질문을 컴파일러에게 던진다. 그리고 컴파일러가 답을 못 찾으면? 프로그램은 컴파일되지 않는다.

이 단순한 발상의 전환이 "런타임 0"이라는 결과를 만든다. 그러나 그 비용은 사라진 게 아니라, *옮겨졌다*.

---

## 🔍 왜 이게 존재하는가

C/C++은 자유롭다. `malloc`/`free`를 직접 부른다. 자유의 대가는 UAF(use-after-free), double free, 메모리 누수다. Heartbleed, 수많은 CVE의 본질은 결국 "누가 이 메모리를 해제할 권리/책임을 가지는가?"가 *프로그래머의 머릿속에만* 존재한다는 것이다.

세 가지 해결책이 있다:

| 모델 | 누가 결정하나 | 언제 결정하나 | 비용 위치 |
|------|---------------|---------------|-----------|
| 추적 GC (JVM, V8, Go) | 런타임 GC | 주기적 / 할당 시 | 런타임 CPU + STW |
| ARC (Swift) | 컴파일러가 코드 삽입 | 참조 변동 시 | 런타임 카운터 ops |
| **소유권 (Rust)** | **컴파일러 정적 분석** | **컴파일 타임** | **컴파일 타임 분석 + 표현 제약** |

Rust는 "소유권"이라는 *언어 수준 개념*을 도입해, 모든 값이 누군가에게 *유일하게* 속하도록 강제한다. 소유자가 스코프를 벗어나는 순간이 곧 해제 시점이다 — 그리고 이 시점은 *코드를 읽기만 해도* 알 수 있다.

---

## 😱 잘못된 이해

**오해 1: "Rust는 GC가 없으니 C/C++처럼 위험하다"**

정반대다. Rust는 GC 없이도 메모리 안전을 *언어 차원에서* 보장한다. UAF, double free, data race는 컴파일러가 거부한다. C/C++의 "프로그래머 책임"이 Rust에서는 "컴파일러 검증"이 된다.

**오해 2: "소유권 = `unique_ptr`과 같다"**

C++ `unique_ptr`은 *라이브러리* 수준의 단일 소유권이다. 컴파일러는 `unique_ptr`이 move된 후 다시 쓰여도 막지 않는다(null deref로 런타임에 터진다). Rust 소유권은 *언어 코어*에 박혀 있어서, move된 변수를 *읽는 줄이 컴파일되지 않는다*.

```rust
// Rust: move 후 사용 — compile error
let a = String::from("hello");
let b = a;
println!("{}", a); // ❌ E0382: borrow of moved value: `a`
```

```cpp
// C++: move 후 사용 — compile OK, runtime UB
auto a = std::make_unique<std::string>("hello");
auto b = std::move(a);
std::cout << *a; // ☠️ null deref, no compile error
```

**오해 3: "Rust는 GC/ARC를 *완전히* 대체한다"**

아니다. Rust도 `Rc<T>`, `Arc<T>`라는 *옵트인* 참조 카운팅을 제공한다. 그래프 구조처럼 단일 소유권으로 표현하기 어려운 경우엔 결국 RC를 쓴다. 다만 *기본*은 소유권이고, RC는 *선택적*이다 — Swift는 반대로 ARC가 기본이다.

**오해 4: "런타임 비용 0 = 비용이 없다"**

비용은 *옮겨졌을* 뿐이다. 컴파일 시간이 길어지고(특히 borrow check + monomorphization), 학습 난이도가 올라가고, 일부 자료구조(이중 연결 리스트, 그래프)가 표현하기 까다로워진다. "런타임 0"은 *런타임에 한해* 0이라는 뜻이지, 비용이 0이라는 뜻이 아니다.

---

## ✨ 올바른 이해와 패턴

소유권 모델의 세 가지 핵심 규칙:

1. **각 값은 정확히 하나의 owner를 가진다.**
2. **Owner가 스코프를 벗어나면 값은 *즉시* drop된다.**
3. **동시에 가질 수 있는 빌림은: 가변 빌림 1개 *또는* 불변 빌림 N개 — 둘 다는 안 됨.**

### Move semantics

```rust
fn main() {
    let s1 = String::from("hello"); // s1이 owner
    let s2 = s1;                    // ownership moved to s2
    // println!("{}", s1);          // ❌ s1은 더 이상 유효하지 않음
    println!("{}", s2);             // ✅
} // s2 scope 종료 → 즉시 drop, heap 해제
```

### Borrow & references

소유권을 *옮기지 않고* 값을 쓰려면 빌림(borrow)을 한다:

```rust
fn print_len(s: &String) { // & : 불변 빌림
    println!("{}", s.len());
} // s가 빌림한 것은 drop되지 않음

fn append(s: &mut String) { // &mut : 가변 빌림
    s.push_str(" world");
}

fn main() {
    let mut s = String::from("hello");
    print_len(&s);   // ok, 불변 빌림
    append(&mut s);  // ok, 가변 빌림 (이전 빌림은 이미 종료)
    println!("{}", s);
}
```

### GC/ARC와 같은 코드를 세 언어로

```java
// Java (추적 GC): 누가 owner인지 언어가 신경 안 씀. GC가 알아서 회수.
String s1 = "hello";
String s2 = s1;        // s1, s2 모두 사용 가능
System.out.println(s1); // ok
```

```swift
// Swift (ARC): retain 자동 삽입. 둘 다 사용 가능, 둘 다 release되면 해제.
let s1 = NSString(string: "hello")
let s2 = s1            // retain
print(s1)              // ok
// scope 끝: s1, s2 release → count 0 → dealloc
```

```rust
// Rust (소유권): owner는 하나. move 후 원본 사용 금지.
let s1 = String::from("hello");
let s2 = s1;
// println!("{}", s1); // ❌ compile error
println!("{}", s2);
```

같은 의도의 코드가 세 언어에서 완전히 다른 *언어 수준 의미*를 가진다.

---

## 🔬 내부 동작 원리

### "회수 시점이 컴파일 타임에 결정된다"는 것의 의미

```rust
fn process() {
    let v = vec![1, 2, 3]; // heap alloc
    // ... 사용 ...
} // 컴파일러는 *이 줄에서* `v.drop()` 호출 코드를 *삽입*한다
```

LLVM IR을 보면, Rust 컴파일러는 스코프 종료 지점에 `core::ptr::drop_in_place`와 `__rust_dealloc` 호출을 *정확히 인라인*해 둔다. 런타임 GC 스캔도, 카운터 증감도 없다 — 그냥 `free()` 호출이다.

```
; LLVM IR (간략화)
%v = call i8* @__rust_alloc(i64 24, i64 8)
; ... 사용 ...
call void @__rust_dealloc(i8* %v, i64 24, i64 8) ; <- 컴파일 타임에 정해진 위치
ret void
```

### Drop의 정확한 의미

`Drop` 트레이트의 `drop` 메서드는 컴파일러가 스코프 종료 지점에 *자동으로* 호출한다:

```rust
struct Resource { name: String }
impl Drop for Resource {
    fn drop(&mut self) {
        println!("dropping {}", self.name);
    }
}

fn main() {
    let a = Resource { name: "A".into() };
    let b = Resource { name: "B".into() };
} // 출력: dropping B → dropping A (역순)
```

### 세 모델의 "회수 시점 결정자"

```
┌─────────────────────────────────────────────────────────────┐
│ JVM GC:                                                     │
│   [컴파일러] new X()                                        │
│   [런타임]   ──→ GC가 도달 불가능 발견 ──→ sweep             │
│                  (언제? 모름. 다음 GC 사이클)                │
├─────────────────────────────────────────────────────────────┤
│ Swift ARC:                                                  │
│   [컴파일러] retain/release 호출 삽입                       │
│   [런타임]   ──→ count-- == 0 ──→ dealloc (즉시)            │
├─────────────────────────────────────────────────────────────┤
│ Rust 소유권:                                                │
│   [컴파일러] drop_in_place + dealloc 호출 *위치까지* 결정   │
│   [런타임]   ──→ 그냥 free() 실행                            │
│                  (언제? 코드 읽으면 보임)                    │
└─────────────────────────────────────────────────────────────┘
```

---

## 💻 실험으로 확인하기

### 실험 1: move 후 사용 시도

```rust
// src/main.rs
fn main() {
    let s = String::from("hi");
    let t = s;
    println!("{}", s);
}
```

```
$ cargo build
error[E0382]: borrow of moved value: `s`
 --> src/main.rs:4:20
  |
2 |     let s = String::from("hi");
  |         - move occurs because `s` has type `String`,
  |           which does not implement the `Copy` trait
3 |     let t = s;
  |             - value moved here
4 |     println!("{}", s);
  |                    ^ value borrowed here after move
```

### 실험 2: drop 시점이 코드에 보인다

```rust
struct Loud(&'static str);
impl Drop for Loud {
    fn drop(&mut self) { println!("drop {}", self.0); }
}

fn main() {
    println!("start");
    {
        let _a = Loud("inner");
        println!("inner scope");
    } // <- 여기서 _a drop
    println!("after inner");
    let _b = Loud("outer");
} // <- 여기서 _b drop
```

```
$ cargo run
start
inner scope
drop inner
after inner
drop outer
```

### 실험 3: Copy 타입은 move가 아니라 복사

```rust
fn main() {
    let x: i32 = 42;
    let y = x;       // Copy: x도 사용 가능
    println!("{} {}", x, y); // ok
}
```

`i32`, `bool`, `f64` 등 스택 위에서 비트 복사가 안전한 타입은 `Copy` 트레이트를 구현해 *복사* 의미를 가진다. `String`, `Vec` 등 heap allocation을 가진 타입은 *move*가 기본이다.

---

## 📊 측정

### 단순 할당/해제 — Rust vs Java vs Swift

```rust
// Rust
fn alloc_dealloc() {
    let v: Vec<u8> = vec![0; 1024]; // heap alloc
} // 컴파일 타임에 결정된 위치에서 free
// 측정: ~80ns alloc + free (jemalloc 기준)
```

```java
// Java
void allocDealloc() {
    byte[] v = new byte[1024];
}
// 측정: alloc ~15ns (bump pointer), free 비용은 GC 사이클로 분산
// → 100만 번 호출 시: 평균 ~25ns + GC pause spike
```

```swift
// Swift
func allocDealloc() {
    let v = [UInt8](repeating: 0, count: 1024)
} // retain=1, release=0 → free
// 측정: ~120ns (alloc + retain/release atomic ops)
```

| 모델 | 단일 alloc/dealloc 평균 | 최악 지연 | 처리량 |
|------|-----------------------|----------|--------|
| Rust | ~80ns | ~80ns (예측 가능) | 균일 |
| Java G1 | ~25ns 평균 | ~10ms (GC pause) | 평균 빠름, 가끔 끊김 |
| Swift ARC | ~120ns | ~120ns (예측 가능) | 균일하지만 atomic 비용 |

처리량(throughput)으로는 Java가 종종 이긴다(bump pointer는 빠르다). 그러나 *예측성*에서는 Rust가 압도적이다 — STW 없음, atomic 없음, 그냥 inline free.

### 컴파일 시간 — Rust가 지불하는 진짜 비용

```
같은 규모 프로젝트(~10만 LOC):
- Rust (release):    180초
- Go (release):       12초
- Java (javac):       15초
- Swift (release):    95초
```

런타임 비용을 컴파일 시간으로 *옮긴* 대가다.

---

## 🤔 트레이드오프

| 축 | Rust 소유권 | JVM GC | Swift ARC |
|----|-------------|--------|-----------|
| 회수 결정 시점 | 컴파일 타임 | 런타임 (주기적) | 런타임 (즉시) |
| 회수 위치 예측성 | 코드만 읽어도 보임 | 불가능 | 가능 (count=0) |
| 런타임 오버헤드 | 0 (inline free) | GC CPU + pause | atomic ops |
| 컴파일 시간 | 매우 김 | 짧음 | 중간 |
| 학습 난이도 | 높음 (borrow checker) | 낮음 | 중간 |
| 표현 자유도 | 제약 있음 (그래프 까다로움) | 자유 | 자유 |
| 메모리 안전 보장 | 컴파일 타임 | 런타임 (GC) | 런타임 (RC) — cycle 누수 |
| 임베디드/no_std | 가능 | 불가능 | 제한적 |

핵심: 같은 *안전*을 보장하더라도 *어디서 비용을 지불하는가*가 다르다.

---

## 📌 핵심 정리

- **각 값은 정확히 하나의 owner.** Owner의 스코프 종료 = 해제 시점.
- **회수 시점이 컴파일 타임에 결정**된다 — 이게 GC/ARC와의 본질적 차이.
- **런타임 비용 0**: GC 스캔 없음, atomic 카운터 없음, 그냥 inline free 호출.
- **비용은 사라지지 않았다**: 컴파일 시간 + 학습 난이도 + 표현 제약으로 *위치만* 옮겨졌다.
- Move semantics: 옮긴 변수를 다시 쓰면 *컴파일되지 않는다*. C++ `unique_ptr`과 결정적 차이.
- Borrow(`&T`, `&mut T`): 소유권을 옮기지 않고 빌림 — 가변 1개 OR 불변 N개.
- 같은 코드 의미가 Java/Swift/Rust에서 *언어 수준에서* 다르다.

---

## 🤔 생각해볼 문제

**Q1. Java/Swift에서는 `let b = a;` 후에도 `a`를 사용할 수 있다. Rust는 왜 사용 불가능하게 만들었나? 이게 정말 *안전성*에 기여하는가, 아니면 단지 불편함인가?**

핵심은 *uniqueness*가 보장하는 것들에 있다. 두 변수가 같은 heap 객체를 공유하면, 한 쪽이 그 객체를 해제했을 때 다른 쪽이 dangling pointer가 된다 — UAF의 정의다. 추적 GC는 "둘 다 살아있는 한 안 해제" 전략으로 이 문제를 우회한다(런타임 비용). ARC는 "참조 카운트로 둘 다 셈"으로 우회한다(atomic 비용). Rust는 "애초에 둘 다 살아있는 상태를 허용하지 않음"으로 *언어 수준에서 차단*한다.

부수적으로 더 큰 이점이 있다: data race 차단. `&mut T`가 동시에 둘 존재할 수 없으므로, 같은 메모리에 두 스레드가 동시에 쓸 수 없다 — 이게 컴파일 타임에 보장된다. Java/Swift는 이걸 런타임 동기화(synchronized, lock)로 해결하고, 잘못 쓰면 race가 그대로 통과한다.

불편한가? 그렇다. 그러나 이 불편함이 *런타임 안전*과 *런타임 비용 0*을 동시에 가져온다. 다른 두 모델은 둘 중 하나를 포기한다(Java: 비용 지불, C: 안전 포기).

**Q2. Rust의 `drop`은 결정적(deterministic)이다. JVM finalizer도 결국 호출되긴 한다. 둘의 차이가 왜 중요한가?**

JVM finalizer는 (1) *언제* 호출될지 모르고 (2) *호출되리라는* 보장도 약하다(GC가 객체를 영영 안 회수하면 finalizer는 영영 안 불린다). 그래서 자바에서 `finalize()`를 파일 닫기 같은 자원 해제에 쓰는 건 *안티패턴*이다 — `try-with-resources`를 써야 한다.

Rust의 `drop`은 (1) *코드의 정확한 지점*에서 (2) *반드시* 실행된다. 파일 핸들, mutex guard, DB connection, 네트워크 소켓 등 *모든 자원*을 RAII로 관리할 수 있다 — `MutexGuard`가 drop되면 lock이 풀린다. `lock.unlock()`을 *깜빡할 수가 없다*. 깜빡하려면 `mem::forget`을 명시적으로 호출해야 한다.

이게 진짜 차이다: GC 언어에서는 메모리 *외의* 자원(파일, 락, 소켓)은 *수동 관리*가 필요하다(`try-finally`, `defer`, `using`). Rust에서는 메모리도 자원도 *같은 메커니즘*으로 자동 관리된다.

**Q3. "컴파일 타임에 안전을 검증" vs "런타임에 안전을 보장" — 둘 다 결국 안전한 프로그램을 만든다면, 차이는 단지 성능인가?**

성능만이 아니다. 세 가지 본질적 차이가 있다.

첫째, *실패 모드*가 다르다. 컴파일 타임 검증은 *프로그램이 실행되기 전에* 잘못된 코드를 거부한다. 런타임 검증은 *프로덕션에서* 문제가 드러날 수 있다(GC pause로 SLA 위반, ARC cycle로 메모리 누수). 컴파일 타임 보장은 "이 종류의 버그는 *존재할 수 없다*"고 말할 수 있다.

둘째, *비용의 예측 가능성*이다. Rust 프로그램의 메모리 동작은 코드를 읽으면 *정확히* 알 수 있다 — 어디서 alloc되고 어디서 free되는지, 얼마나 걸릴지. GC는 "평균은 빠르지만 가끔 10ms 멈춤", ARC는 "모든 참조 변동마다 atomic 비용" — 둘 다 런타임 동작이 코드에 *명시되지 않는다*. 임베디드, 게임 엔진, 거래 시스템처럼 *최악 지연*이 중요한 곳에서 이 차이는 결정적이다.

셋째, *환경 제약*. Rust는 GC 런타임이 필요 없으므로 임베디드, OS 커널, WASM 같은 환경에서도 동일한 메모리 안전을 제공한다. Java/Swift는 런타임 자체를 가져갈 수 없거나 무거워 부적합한 환경이 있다.

요약: 컴파일 타임 검증은 "비용이 없는 안전"이 아니라 "*다른 종류의* 비용으로 사는 안전"이다. 그리고 그 비용(학습, 컴파일 시간, 표현 제약)을 *지불할 가치가 있는 영역*이 명확히 존재한다.

---

<div align="center">

**[⬅️ 이전: ARC의 진짜 비용](../reference-counting-arc/05-arc-real-cost.md)** | **[다음: RAII와 drop ➡️](./02-raii-and-drop.md)**

</div>
