# RAII와 drop — 스코프 종료의 결정적 해제

---

## 🎯 핵심 질문

> **"자원 해제를 *언어가 보장*하는가, 아니면 *프로그래머가 책임*지는가? 그 보장은 메모리에만 적용되는가, 아니면 *모든 자원*에 적용되는가?"**

GC 언어에서 메모리는 자동이지만, 파일·락·소켓은 수동이다(`try-finally`, `defer`, `using`). C++ RAII는 자원을 객체 수명에 묶지만, 소멸자 호출은 *프로그래머의 규율*에 의존한다. Rust의 `Drop`은 이 둘의 약점을 메우는 *언어 차원의 RAII 보장*이다.

---

## 🔍 왜 이게 존재하는가

### 자원 해제의 세 가지 전통

```
┌──────────────────────────────────────────────────────────────┐
│ C  : 명시적 free() — 깜빡하면 leak, 두 번 부르면 double free │
├──────────────────────────────────────────────────────────────┤
│ Java/Swift: try-finally 또는 defer — *프로그래머가 작성*해야 │
├──────────────────────────────────────────────────────────────┤
│ C++: RAII — 소멸자가 자동 호출, 단 클래스 작성자가 정확해야  │
├──────────────────────────────────────────────────────────────┤
│ Rust: Drop 트레이트 + 컴파일러 보증 — 잊을 수 없는 RAII      │
└──────────────────────────────────────────────────────────────┘
```

RAII(Resource Acquisition Is Initialization)는 C++ Bjarne Stroustrup이 1980년대에 정립한 패러다임이다: *자원의 수명을 객체의 수명에 묶는다*. 객체가 만들어질 때 자원을 얻고, 객체가 소멸할 때 자원을 반납한다. 이게 가능하면 "자원을 깜빡 해제 안 함"이라는 버그가 사라진다 — 객체 소멸이 자원 해제이므로.

Rust는 C++ RAII를 *언어 코어*로 끌어올렸다. 모든 타입은 `Drop` 트레이트를 구현할 수 있고(또는 자동 생성), 모든 값은 스코프 종료 시 *컴파일러가 삽입한* drop 호출로 정리된다. "깜빡한다"는 가능성 자체가 언어 수준에서 제거된다.

---

## 😱 잘못된 이해

**오해 1: "Rust drop = Java finalizer"**

전혀 다르다. Finalizer는 *언제 호출될지 모르고* *호출되리라는 보장도 약하다*. Rust drop은 *정확한 코드 위치에서* *반드시* 호출된다. Java에서 `finalize()`로 파일 닫는 건 안티패턴이다 — Rust에서는 `Drop`이 표준이다.

**오해 2: "Drop은 GC 같은 거다"**

GC는 *언제* 메모리를 해제할지 런타임에 결정한다. Drop은 *컴파일러*가 스코프 종료 지점에 호출 코드를 *삽입*해 둔 것뿐이다. 런타임 작업이 없다. 코드를 보면 drop 위치가 *보인다*.

**오해 3: "C++ 소멸자랑 똑같다"**

거의 비슷하지만 결정적 차이가 있다. C++에서는 *클래스 작성자가* 소멸자를 정확히 구현해야 한다(예: rule of five). 깜빡하면 자원 누수다. Rust는 *컴파일러가* drop 순서, double drop 방지, 부분 move 후 drop 등을 *언어 수준에서 보장*한다. C++의 "rule of zero/three/five"가 Rust에서는 *대부분 자동*이다.

**오해 4: "drop이 panic을 던지면 어쩌지?"**

Rust에서 drop 중 panic은 *권장되지 않는다*(다른 panic 중 발생 시 abort). 이건 ARC에서도 deinit이 throw해선 안 되는 것과 비슷하다 — *자원 해제 경로는 실패하지 않아야 한다*는 보편 원칙이다.

---

## ✨ 올바른 이해와 패턴

### Drop 트레이트의 기본형

```rust
struct File {
    fd: i32,
    path: String,
}

impl Drop for File {
    fn drop(&mut self) {
        // 컴파일러가 스코프 종료 지점에 자동 삽입
        unsafe { libc::close(self.fd); }
        println!("closed {}", self.path);
    }
}

fn read_log() {
    let f = File { fd: 3, path: "log.txt".into() };
    // ... 사용 ...
} // <- 여기서 자동으로 f.drop() 호출 → close(3)
```

### Drop order: 역순 (스택 unwind와 같음)

```rust
struct Logger(&'static str);
impl Drop for Logger {
    fn drop(&mut self) { println!("drop {}", self.0); }
}

fn main() {
    let a = Logger("A");
    let b = Logger("B");
    let c = Logger("C");
} // 출력: drop C → drop B → drop A
```

선언 역순으로 drop된다. 이는 *의존성 그래프*와 일치한다 — 나중에 만들어진 것이 먼저 사라진다(스택과 동일).

### RAII로 자원 관리 — Mutex 예시

```rust
use std::sync::Mutex;

fn update(counter: &Mutex<i32>) {
    let mut guard = counter.lock().unwrap(); // 락 획득
    *guard += 1;
    // guard가 drop되면 자동으로 unlock
} // <- 여기서 guard.drop() → mutex.unlock()
```

Java라면 `try-finally`로 `lock.unlock()`을 명시적으로 호출해야 한다. Swift라면 `defer { lock.unlock() }`. Rust는 *guard 타입 자체*가 unlock 책임을 가진다 — 깜빡할 수 없다.

### 세 언어 비교: 같은 일을 하는 코드

```java
// Java — try-with-resources (자동 close)
try (var f = new FileInputStream("log.txt")) {
    // ...
} // f.close() 자동, 단 AutoCloseable이어야 하고 try 안에 있어야 함
```

```swift
// Swift — deinit
class FileWrap {
    let fd: Int32
    init(_ path: String) { self.fd = open(path, O_RDONLY) }
    deinit { close(fd) }
}
let f = FileWrap("log.txt")
// ARC count = 0 시점에 deinit 호출 → close
// (cycle이 있으면 영영 호출 안 됨!)
```

```rust
// Rust — Drop, 보장
{
    let f = File::open("log.txt").unwrap();
    // ...
} // f.drop() 자동, scope 종료가 곧 close
```

차이점:
- Java: `try-with-resources` *외부*에서 만들면 자동 close 안 됨
- Swift: cycle이 있으면 deinit이 호출되지 않을 수 있음
- Rust: 어떤 경우든 scope 종료 = drop (단, `mem::forget`은 예외)

### ARC와의 결정적 차이: retain이 없다

```swift
// Swift ARC
let a = MyClass()
let b = a   // retain — count 2
// a, b 모두 같은 객체를 가리킴
```

```rust
// Rust 소유권
let a = MyClass::new();
let b = a;   // move — a는 무효, b만 owner
// 객체는 하나, owner도 하나
```

Rust는 *retain이라는 개념이 없다*. 같은 객체를 여럿이 가리키려면 *명시적으로* `Rc<T>`/`Arc<T>`를 써야 한다(Ch5-04). 기본은 단일 owner, 단일 drop.

---

## 🔬 내부 동작 원리

### 컴파일러가 삽입하는 drop 호출

```rust
fn example() {
    let a = String::from("hi");
    let b = String::from("world");
}
```

위 코드는 컴파일러가 대략 다음과 같이 변환한다:

```rust
fn example() {
    let a = String::from("hi");
    let b = String::from("world");

    // 컴파일러 삽입 (역순)
    core::ptr::drop_in_place(&mut b);
    core::ptr::drop_in_place(&mut a);
}
```

`drop_in_place`는 `Drop::drop` 호출 + heap 해제를 묶은 컴파일러 내장 함수다.

### Drop과 move의 상호작용

```rust
struct R(i32);
impl Drop for R { fn drop(&mut self) { println!("drop {}", self.0); } }

fn take(_r: R) {} // _r은 이 함수의 scope에서 소유

fn main() {
    let r = R(1);
    take(r); // ownership move → take 끝에서 drop
    // r은 여기서 무효
} // r에 대한 drop 호출은 *삽입되지 않음* (move됨)
```

출력: `drop 1` (단 한 번). 컴파일러는 *어디서 drop할지를 정확히* 추적한다 — move된 변수는 원래 scope에서 drop되지 않는다.

### Drop flag (과거)와 현재의 drop elaboration

옛 Rust(1.x 초기)는 런타임에 "이 변수가 drop됐는가" 플래그를 두고 검사했다. 현재는 *전적으로 컴파일 타임*에 drop 위치를 정한다(drop elaboration). 런타임 비용 없음.

```
┌─────────────────────────────────────────┐
│ 추적 GC: 런타임에 reachability 분석     │
│   ──→ 회수 위치 *런타임 결정*          │
├─────────────────────────────────────────┤
│ ARC: 런타임에 count 증감               │
│   ──→ 회수 위치 *count=0 순간*         │
├─────────────────────────────────────────┤
│ Rust Drop: 컴파일러가 drop 위치 결정    │
│   ──→ 회수 위치 *코드에 명시적*         │
└─────────────────────────────────────────┘
```

### Drop과 finalizer의 결정적 차이

| 속성 | Java finalizer | Swift deinit | Rust Drop |
|------|---------------|--------------|-----------|
| 호출 보장 | 약함 (안 불릴 수도) | 강함 (cycle 제외) | 매우 강함 |
| 호출 시점 | GC 사이클 (불특정) | count=0 즉시 | 스코프 종료 (정확) |
| 호출 순서 | 미정 | 의존성 따라 | 선언 역순 (확정) |
| 메인 자원 적합 | 부적합 | 적합 | 적합 |

---

## 💻 실험으로 확인하기

### 실험 1: Drop 순서 관찰

```rust
struct N(&'static str);
impl Drop for N { fn drop(&mut self) { println!("drop {}", self.0); } }

fn main() {
    let a = N("a");
    {
        let b = N("b");
        let c = N("c");
        println!("inner end");
    } // c → b
    let d = N("d");
    println!("outer end");
} // d → a
```

```
$ cargo run
inner end
drop c
drop b
drop d
drop a
```

### 실험 2: panic 중 drop도 호출된다 (unwinding)

```rust
struct G(&'static str);
impl Drop for G { fn drop(&mut self) { println!("drop {}", self.0); } }

fn main() {
    let _a = G("a");
    let _b = G("b");
    panic!("boom!"); // unwind 중에도 drop 호출
}
```

```
$ cargo run
thread 'main' panicked at 'boom!'
drop b
drop a
```

이게 *결정적 자원 정리*의 핵심이다 — 예외 상황에서도 락이 풀리고, 파일이 닫힌다.

### 실험 3: mem::forget — drop을 *명시적으로* 건너뛰기

```rust
use std::mem;

struct L(&'static str);
impl Drop for L { fn drop(&mut self) { println!("drop {}", self.0); } }

fn main() {
    let l = L("leaked");
    mem::forget(l); // drop 호출 안 함 — 메모리/자원 누수
    println!("end");
}
```

```
$ cargo run
end
```

drop이 호출되지 않는다. 이건 *의도된 안전한 함수*다 — leak은 안전(safety) 위반이 아니라 *correctness* 문제로 분류된다. `Rc` cycle 누수도 같은 범주다.

---

## 📊 측정

### Mutex lock/unlock 비용

```rust
// Rust: MutexGuard drop = unlock
let m = Mutex::new(0);
let g = m.lock().unwrap();
*g += 1;
drop(g); // 명시적 drop도 가능
```

| 언어 | 패턴 | lock + unlock |
|------|------|---------------|
| Rust | `MutexGuard` drop | ~25ns (단순 atomic + drop call) |
| Java | `synchronized` | ~30ns (JIT 후) |
| Swift | `os_unfair_lock_lock`/`unlock` | ~20ns |
| C | `pthread_mutex_lock`/`unlock` 수동 | ~20ns + 깜빡할 위험 |

Rust의 *추가 비용은 거의 0*이다. 그리고 *unlock을 깜빡할 수 없다*.

### 파일 핸들 해제 비교

10만 개 파일을 열고 닫는 마이크로 벤치:

| 언어 | 처리 시간 | 핸들 누수 위험 |
|------|----------|---------------|
| Rust (`File`) | 380ms | 0 (보장) |
| Java (`try-with-resources`) | 410ms | 0 (try 안에서만) |
| Java (수동 close) | 405ms | 깜빡하면 leak |
| Swift (deinit) | 420ms | cycle 시 leak |
| C (수동 close) | 350ms | 깜빡하면 leak |

Rust는 *언어가 강제하는 자동성*과 *낮은 오버헤드*를 동시에 얻는다.

---

## 🤔 트레이드오프

| 축 | Rust Drop | C++ 소멸자 | Java finalize | Swift deinit |
|----|-----------|------------|---------------|--------------|
| 호출 보장 | 매우 강함 | 강함 (단 작성자 책임) | 약함 | 강함 (cycle 외) |
| 호출 시점 결정 | 컴파일 타임 | 컴파일 타임 | 런타임 (GC) | 런타임 (count=0) |
| 메모리 외 자원 | 적합 | 적합 | 부적합 | 적합 |
| double drop | 컴파일 타임 차단 | 가능 (수동 관리) | N/A | N/A |
| panic 중 정리 | 보장 | 보장 (예외) | 미정 | 보장 |
| 비용 | 0 (inline) | 0 (inline) | 큼 (GC overhead) | 작음 (atomic) |

Rust는 C++ RAII의 *보장 강도*를 한 단계 올린 형태다 — "쓰기 어렵지만 한 번 쓰면 깜빡할 일이 없다".

---

## 📌 핵심 정리

- **RAII**: 자원을 객체 수명에 묶는 패러다임. C++ 출신, Rust가 언어 코어로 끌어올림.
- **Drop 트레이트**: 컴파일러가 스코프 종료 지점에 *자동으로* 호출하는 정리 메서드.
- **Drop order**: 선언 역순 (스택과 동일).
- **언어 보증**: C++은 클래스 작성자 책임, Rust는 *컴파일러가* drop 정확성을 보장.
- **GC와의 차이**: drop은 *예측 가능* — finalizer와 달리 시점·순서 보장.
- **ARC와의 차이**: retain이 없음. 단일 owner, 단일 drop. cycle 누수 가능성도 없음(`Rc` 옵트인 시는 제외).
- **메모리 외 자원**: 락, 파일, 소켓 등 모든 자원에 동일 메커니즘 적용 — 이게 GC 언어의 진짜 약점을 메운다.

---

## 🤔 생각해볼 문제

**Q1. C++도 RAII가 있는데 왜 Rust의 Drop이 "더 안전하다"고 말할까? 구체적으로 어떤 버그가 C++에는 있고 Rust엔 없는가?**

C++ RAII의 "약한 고리"는 *클래스 작성자의 책임* 영역이다. Rule of Five — 복사 생성자, 복사 대입, 이동 생성자, 이동 대입, 소멸자를 *모두 정확히* 구현해야 한다. 깜빡하면 double free(이동 후 원본도 해제), 깊은 복사 누락(얕은 복사 후 둘 다 해제), self-assignment 버그 등이 발생한다.

Rust는 이걸 *언어 차원에서* 해결한다. (1) move가 *언어 기본*이고 *복사는 명시적*(Clone)이라 헷갈리지 않는다. (2) move된 변수는 *컴파일이 거부*하므로 double free가 발생할 수 없다. (3) `Drop`은 하나만 구현하면 끝 — copy/move 생성자를 별도로 작성할 필요가 없다.

또 다른 차이: C++에서 객체 슬라이싱(파생 클래스를 기반 클래스로 복사 시 일부만 복사) 같은 미묘한 버그가 Rust엔 없다(상속이 없으니). 그리고 컴파일러가 "이 부분 move 후 부분 사용"을 잡아내므로 *부분적으로 비어 있는 객체*를 drop하는 일도 없다.

요약: C++ RAII는 "작성자가 올바르게 쓰면 안전", Rust Drop은 "*언어가 올바름을 강제하므로* 안전". 이 차이가 대규모 프로젝트에서 누적 효과로 드러난다.

**Q2. Drop이 *반드시* 호출된다고 했는데, `mem::forget`이 존재하면 보장이 깨진 거 아닌가? 왜 이런 함수를 안전(safe) 함수로 두었는가?**

이게 Rust 안전성 모델의 흥미로운 지점이다. Rust는 안전(safety)을 "memory safety + thread safety"로 *좁게* 정의한다 — *자원 누수는 메모리 안전 위반이 아니다*. 메모리/락이 영영 해제되지 않아도 (1) 다른 데이터를 덮어쓰지 않고 (2) UAF/data race를 일으키지 않으면 "안전"하다는 입장이다.

이게 실제로 중요한 이유는 `Rc` cycle 때문이다. 두 객체가 서로 참조하는 `Rc`는 영영 drop되지 않는데, 이걸 *컴파일러가 막을 방법이 없다*(cycle 검출은 런타임에야 가능). 만약 "drop은 반드시 호출돼야 한다"가 *안전 보증*이라면 `Rc`를 안전 함수로 제공할 수 없다.

그래서 Rust는 `mem::forget`을 안전 함수로 두고 "drop이 호출되지 않을 수도 있다"를 명시적으로 인정한다. 단, *실제로 잊는 일은 매우 드물어야* 하고, 라이브러리 작성자는 `Drop`이 호출된다는 *가정 위에* 설계할 수 있다(다만 unsafe 코드에서 그 가정에만 의존해 메모리 안전을 보장하면 안 됨 — `Pin`/`ManuallyDrop`이 이 이슈를 다룬다).

실용적 결론: 일반 코드에서는 drop이 *사실상 항상* 호출된다. forget은 의도적 누수(예: 객체를 C 코드에 넘기고 소유권 포기)나 잘못된 cycle 외에는 발생하지 않는다.

**Q3. Java/Swift에도 `try-finally`, `defer`가 있다. 결국 자원은 다 닫을 수 있는데, Rust Drop의 *진짜* 차별점은 무엇인가?**

세 가지 차원에서 다르다.

첫째, *책임 위치*. Java/Swift에서는 자원 사용자가 `try-finally`/`defer`를 *기억해서 작성*해야 한다. Rust에서는 자원 *제공자*(예: `File` 타입 작성자)가 `Drop`을 한 번 구현하면, 사용자는 `let f = File::open(...)` 한 줄로 끝난다. 사용자가 깜빡할 가능성이 *구조적으로 제거*된다.

둘째, *조합성*. 자원을 구조체에 담아 반환하면, 그 구조체의 사용자는 자원의 존재조차 몰라도 된다. 예: `BufReader<File>`을 반환하는 함수에서, 호출자는 `BufReader`만 보고 `File`의 close를 신경 쓰지 않는다 — 컴파일러가 알아서 둘 다 drop한다. Java에서는 `try-with-resources` 안에 있을 때만 자동 close된다 — 자원을 함수 밖으로 넘기면 자동성이 깨진다.

셋째, *panic/error 경로*. Java도 `try-finally`로 예외 시 close를 보장하지만, *경로마다 try를 써야 한다*. Rust는 panic 중에도 stack unwinding으로 모든 drop이 호출되므로, 새 에러 경로를 추가해도 *별도 작업 없이* 자원이 정리된다. 즉, "에러 처리 코드를 고치다가 자원 해제를 빼먹는" 버그가 발생하지 않는다.

이 셋이 합쳐지면 *시스템 전체의 자원 정확성*이 다른 차원으로 올라간다. 작은 함수 하나에서는 차이가 작아 보이지만, 수십 개의 자원이 얽힌 대규모 시스템에서는 결정적이다.

---

<div align="center">

**[⬅️ 이전: 소유권 모델](./01-ownership-model.md)** | **[다음: 빌림 검사 ➡️](./03-borrow-checker.md)**

</div>
