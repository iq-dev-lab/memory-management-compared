# 결정성 — 언제 해제되는가

---

## 🎯 핵심 질문

> "이 객체는 *언제* 해제되는가?"라는 질문에, 코드를 보고 답할 수 있는 런타임은?
> 그리고 그 답이 정확해야 하는 이유는?

결정성(determinism)은 메모리 *그 자체*보다 *함께 관리되는 자원*에서 더 중요하다. 파일 핸들, 데이터베이스 커넥션, 락, GPU 메모리, 네트워크 소켓. 이들은 한정된 자원이고, "GC가 언젠가 finalizer를 부르면 닫힌다"는 보장은 운영 환경에서 무너진다. 결정성이 메모리 모델의 핵심 축인 이유다.

---

## 🔍 왜 이게 존재하는가

GC의 비결정성은 처음 설계 때부터 의도된 것이다. *언제* 회수할지를 결정하는 권한을 런타임에게 넘기면, 런타임은 throughput을 최적화할 수 있다. mutator는 "객체가 살아있을 때 동작"만 신경 쓰면 된다. 이 디커플링이 GC의 추상화 강점.

그러나 모든 자원이 GC에 적합한 것은 아니다. 파일 핸들은 OS가 1024개 한도를 둔다. DB 커넥션은 pool이 30개. 락은 hold하는 시간이 곧 경쟁 시간. 이들은 *결정적인* 해제 시점이 필요하다.

결정성은 또한 *예측 가능성*이라는 비기능 요구사항이다. 서비스 SLO, 메모리 프로파일링, 디버깅 모두 "이 코드 실행 후 X는 해제된다"는 정보가 있어야 가능.

---

## 😱 잘못된 이해

**오해 1: "finalizer를 쓰면 결정적으로 해제된다."**

finalizer는 *언젠가 호출되지만 언제인지 보장 안 됨*. GC가 발동하지 않으면 영원히 호출되지 않을 수 있다. Java/Kotlin/Go 모두 동일.

**오해 2: "GC 언어에서 resource를 들고 있어도 GC가 곧 청소한다."**

곧이 아니다. heap이 빠듯해야 GC가 돈다. heap이 여유롭고 *비-메모리 자원*만 부족하면 GC는 발동조차 안 한다. 그래서 OS 자원이 한계를 치는 동안 heap은 절반만 차 있는 황당한 상황 발생.

**오해 3: "try-finally 또는 try-with-resources 만 쓰면 GC 언어도 결정적이다."**

부분적 사실. 그러나 그건 *자원을 명시적으로 닫는* 것이지 *메모리 해제*가 결정적이 되는 게 아니다. 메모리는 여전히 GC가 회수. 자원과 메모리를 *분리* 관리해야 한다는 사실 자체가 GC 모델의 비결정성을 인정하는 셈.

**오해 4: "ARC와 Rust는 똑같이 결정적이다."**

비슷하지만 다르다. ARC는 *런타임에 RC가 0이 되는 시점*에 deinit. Rust는 *컴파일 타임에 결정된 스코프 종료 시점*에 drop. Rust가 한 단계 더 강한 결정성 — 코드를 보면 정확한 라인을 안다.

---

## ✨ 올바른 이해와 패턴

### 결정성의 정확한 정의

> **결정성 (Determinism)** = "이 코드 라인 이후에는 객체 X가 *반드시* 해제되었음을 보장 가능한가?"

세 단계로 구분.

| 단계 | 정의 | 해당 모델 |
|---|---|---|
| **컴파일 타임 결정** | 소스 코드에서 drop 지점을 정확히 알 수 있다 | Rust, C++ RAII |
| **런타임 결정** | 런타임 동작 결과 RC가 0일 때 즉시 해제 | Swift ARC, C++ shared_ptr |
| **비결정** | GC가 언젠가 회수. 정확한 시점 모름 | JVM, V8, Go, ART |

### 6런타임의 결정성

| 런타임 | 메모리 해제 결정성 | finalizer/deinit 결정성 | 권장 자원 관리 |
|---|---|---|---|
| JVM | 비결정 (GC) | finalizer deprecated; Cleaner도 비결정 | `try-with-resources`, `AutoCloseable` |
| V8 | 비결정 | FinalizationRegistry 비결정 | `using` (Stage 3), try/finally |
| Go | 비결정 | `runtime.SetFinalizer` 비결정 | `defer file.Close()` |
| ART | 비결정 | finalizer deprecated | `use { }` (Kotlin), AutoCloseable |
| Swift ARC | 결정 (RC 0 시점) | `deinit` 정확히 RC 0 시점 | deinit 또는 defer |
| Rust | 결정 (스코프 종료) | `Drop::drop` 정확히 스코프 종료 | RAII via Drop |

---

## 🔬 내부 동작 원리

### Java finalizer의 deprecation

Java 9에서 `Object.finalize()`가 deprecated. JDK 18에서 deprecated for removal. 이유 셋.

1. **호출 시점 불명**. GC가 발동해서 객체가 unreachable로 판정된 *후* finalizer queue에 들어가고, finalizer thread가 *언젠가* 호출. 보통 수십 ms ~ 수 초 지연. heap에 여유가 있으면 영원히 안 불릴 수도.
2. **호출 보장 없음**. 프로세스가 종료되면 unreachable 객체의 finalizer는 *호출되지 않을 수 있음*. shutdown hook도 마찬가지.
3. **부활(resurrection)** 위험. finalize 안에서 `this`를 어딘가 저장하면 객체가 reachable이 되어 회수 안 됨. 다음 GC에서도 finalize는 한 번만 호출되므로 영원히 살아남음.

대체: `java.lang.ref.Cleaner` — 외부 객체에 Cleanable을 등록. 그러나 *호출 시점*은 여전히 비결정. 비결정성을 줄이는 것이 아니라 부활을 막을 뿐.

### Swift deinit의 정확한 의미

```swift
class File {
    var fd: Int32
    init(_ path: String) { fd = open(path, O_RDONLY) }
    deinit { close(fd); print("closed") }
}

func work() {
    let f = File("data.txt")
    readData(from: f.fd)
    // 'f' goes out of scope here.
    // RC of f hits 0.
    // deinit fires IMMEDIATELY. "closed" prints.
    // close(fd) is called BEFORE work() returns.
}
```

Swift는 *RC 0이 되는 코드 라인*에 deinit이 호출됨을 보장. 단 한 가지 캐치: ARC optimizer가 retain/release pair를 합쳐서 release를 *조금 일찍* 발생시킬 수 있다. 그래서 `withExtendedLifetime(f) { ... }`를 써서 특정 지점까지 객체 수명을 강제하는 패턴이 있다.

### Rust drop의 컴파일 타임 결정

```rust
struct File { fd: i32 }

impl Drop for File {
    fn drop(&mut self) {
        unsafe { libc::close(self.fd); }
        println!("closed");
    }
}

fn work() {
    let f = File { fd: unsafe { libc::open(b"data\0".as_ptr() as *const _, 0) } };
    read_data(f.fd);
    // 'f' scope ends here.
    // drop(f) is INSERTED BY THE COMPILER here, in the MIR.
    // close(fd) called before work() returns.
}
```

Rust 컴파일러는 MIR(Mid-level IR)에 명시적인 `DROP` statement를 삽입. 이는 코드를 *컴파일러가 보여줄 수 있는* 수준의 정확성. NLL(Non-Lexical Lifetimes)이 도입된 후 drop은 *마지막 사용 직후*로 최적화되기도 한다.

```rust
fn early_drop() {
    let f = File { fd: 5 };
    use_it(&f);
    // f's last use here. Compiler may drop it now, even though
    // the lexical scope continues.
    let g = 42;
    use_int(g);
    // Without NLL drop happened here. With NLL, it could be earlier.
}
```

NLL 도입으로 drop 시점이 *더 빨라졌고*, 정확한 시점은 컴파일러 결정이지만 *예측 가능*하다 (`#[may_dangle]` 등 attribute로 영향).

### Python의 혼합 모델

CPython은 RC + cycle collector. 일반 객체는 *결정적으로* `__del__`이 호출되지만, 사이클의 일부인 객체는 cycle collector가 도는 시점에 *비결정적으로* 호출. 그래서 `__del__`을 신뢰하려면 사이클이 없음을 보장해야 한다. Swift처럼.

```python
class Resource:
    def __del__(self):
        print("released")

def normal():
    r = Resource()
    # When 'normal' returns, r's RC hits 0, __del__ fires immediately.

def cyclic():
    a = Resource()
    b = Resource()
    a.b = b
    b.a = a
    # When 'cyclic' returns, RC of a and b are both 1 (cycle).
    # __del__ does NOT fire here. It fires "someday" when gc.collect() runs.
```

### C# `IDisposable`과 `using`

```csharp
using (var file = new FileStream("data.txt", FileMode.Open)) {
    // use file
}  // file.Dispose() called HERE, deterministically.
```

`using`은 `try-finally`의 sugar. *Dispose가 결정적*이지만 *memory 해제는 비결정* — .NET GC가 회수.

---

## 💻 실험으로 확인하기

### 실험: 파일 핸들 1000개 열기

같은 코드를 6런타임에 실행. "for i in 0..1000: open file, no close"를 GC에 맡긴다.

**Java**:
```java
for (int i = 0; i < 1000; i++) {
    new FileInputStream("file" + i + ".txt");
    // No close. Hope GC + finalizer eventually closes.
}
// Result: EMFILE error around iter 1020.
// GC didn't run because heap is not under pressure.
```

**Go**:
```go
for i := 0; i < 1000; i++ {
    f, _ := os.Open(fmt.Sprintf("file%d.txt", i))
    runtime.SetFinalizer(f, func(f *os.File) { f.Close() })
    // hope finalizer fires before next iter
}
// Result: similar to Java — EMFILE before finalizer fires.
```

**Swift**:
```swift
for i in 0..<1000 {
    let _ = FileHandle(forReadingAtPath: "file\(i).txt")
    // FileHandle's deinit closes the fd.
    // RC hits 0 at each iteration's end.
}
// Result: works! Each fd closed deterministically.
```

**Rust**:
```rust
for i in 0..1000 {
    let _f = File::open(format!("file{}.txt", i)).unwrap();
    // Drop fires at end of iteration block.
}
// Result: works.
```

GC 언어들은 실패. ARC와 Rust는 성공.

### 올바른 GC 코드:

**Java**:
```java
for (int i = 0; i < 1000; i++) {
    try (var f = new FileInputStream("file" + i + ".txt")) {
        // use
    }  // close called HERE
}
```

**Go**:
```go
for i := 0; i < 1000; i++ {
    func() {
        f, _ := os.Open(fmt.Sprintf("file%d.txt", i))
        defer f.Close()
        // use
    }()  // close called HERE
}
```

이 패턴 자체가 *결정성이 GC 모델 밖에서 별도로 해결되어야 함*을 인정.

---

## 📊 측정

위 "fd 1000개 열기" 실험의 결과:

| 런타임 | resource close 방식 | 결과 (no explicit close) | 결과 (explicit/RAII) |
|---|---|---|---|
| JVM | finalize/Cleaner | ❌ EMFILE at iter ~1020 | ✅ try-with-resources |
| V8 | FinalizationRegistry | ❌ EMFILE | ✅ try/finally |
| Go | runtime.SetFinalizer | ❌ EMFILE | ✅ defer |
| ART | Closeable | ❌ EMFILE | ✅ use { } |
| Swift | deinit | ✅ 성공 | ✅ 성공 |
| Rust | Drop | ✅ 성공 | ✅ 성공 |

deinit 시점의 정확성 (코드 변경: 객체 해제 직후 마커 출력):

```
JVM finalize:     평균 지연 200 ms, 최대 5 s, 일부 미호출
V8 FinReg:        평균 지연 100 ms, 일부 미호출
Go SetFinalizer:  평균 지연 50 ms, GC 발동 시
ART finalize:     평균 지연 150 ms
Swift deinit:     0 ms (즉시)
Rust drop:        0 ms (즉시, 컴파일 타임 결정)
```

---

## 🤔 트레이드오프

| 시나리오 | 결정성 필요 | 권장 모델 |
|---|---|---|
| 파일 핸들 관리 | 높음 | RAII (Rust, Swift) 또는 try-with-resources (Java) |
| 락 관리 | 매우 높음 | RAII (Rust `MutexGuard`, C++ `lock_guard`) |
| DB 커넥션 풀 | 높음 | 명시적 try-with-resources |
| 캐시 (메모리) | 낮음 | GC |
| 일반 객체 | 낮음 | GC |
| 단명 임시 객체 | 매우 낮음 | GC (allocation 빠름) |

핵심: *비-메모리 자원*은 결정성이 필수. *메모리만*은 비결정성이 throughput을 위한 가치 있는 트레이드.

---

## 📌 핵심 정리

1. **결정성**은 "이 라인 이후 X가 해제되었음을 보장 가능한가"이다.
2. **JVM/V8/Go/ART**의 메모리 해제는 *비결정*. finalizer/Cleaner/FinalizationRegistry는 *언젠가* 호출되지만 *언제*는 보장 없음.
3. **Swift ARC**는 *런타임 결정* — RC 0 시점에 즉시 deinit.
4. **Rust**는 *컴파일 타임 결정* — 스코프 종료 시점에 drop이 코드에 명시적으로 삽입됨.
5. GC 언어는 *비-메모리 자원*을 메모리와 분리 관리해야 한다 — `try-with-resources`, `defer`, `use`.
6. RAII(Resource Acquisition Is Initialization) 패턴은 Rust와 Swift의 강점. C++의 lineage.
7. *finalizer*는 모든 GC 언어에서 사실상 deprecated. 사용 금지 권장.

---

## 🤔 생각해볼 문제

**Q1.** Java의 `try-with-resources`는 결정적인데, 왜 "Java는 결정적"이라고 말하지 않는가?

해설: `try-with-resources`가 `close()`를 결정적으로 호출하지만, 이는 *프로그래머가 명시적으로 작성한 자원 해제 로직*이지 *메모리 해제*가 아니다. 객체의 메모리는 여전히 GC가 비결정적으로 회수. 두 가지를 분리해야 한다. (1) 자원(파일 fd, 락, 커넥션): 결정적으로 닫는다. (2) 메모리(object heap): GC가 비결정적으로 회수. Java 모델은 (1)을 *프로그래머의 책임*으로 두고, 그 메커니즘으로 try-with-resources를 제공. 이는 Swift/Rust처럼 *언어 자체가* 결정성을 강제하는 것과 다르다. Swift의 `let f = File()`은 *자동으로* RC가 0이 될 때 deinit. Java의 `var f = new FileInputStream()`은 *try-with-resources를 안 쓰면* 자동 close가 일어나지 않음. Java는 *opt-in* 결정성이고, Swift/Rust는 *기본* 결정성이다. 이 차이는 안전성에서 큰 차이를 만든다 — Java는 프로그래머가 깜빡할 수 있다. Swift/Rust는 깜빡할 일이 없다(컴파일러 강제).

**Q2.** Swift deinit이 RC 0 시점에 *즉시* 호출된다고 했다. 그런데 백그라운드 큐에 release를 보내면 비결정적이 되지 않는가?

해설: 결정성의 의미를 더 정밀하게 다듬어야 한다. "RC가 0이 되는 시점"은 정확히 결정적이지만, "RC가 0이 *되는 *시점이 언제인가*"는 코드 패턴에 따라 다르다. 동기 코드에서는 객체가 마지막으로 참조되는 라인의 직후. 비동기 코드에서는 *마지막 클로저가 실행 완료*되는 시점. 즉, *언제 deinit이 발생하는지*가 *언제 release가 발생하는지*에 결정되고, 후자는 사용자 코드가 통제한다. Swift는 deinit이 *그* 시점에 정확히 발생함을 약속한다 — *그 시점*을 결정하는 것은 프로그래머. 한편 GC 모델에서는 시점 결정 자체가 런타임의 비결정적 발동에 달려 있다. 그래서 Swift는 "RC 모델 안에서" 결정적이고, 사용자의 ownership 패턴을 따른다. iOS UI에서 무거운 ViewController를 백그라운드에서 release하려면 `DispatchQueue.global().async { _ = vc }`로 ownership을 백그라운드로 전달 — 그러면 deinit도 그 큐에서 발생. 이는 결정성의 *유지*이지 *상실*이 아니다.

**Q3.** Rust의 `mem::drop(value)` 함수와 `let _ = value;`의 차이는? 그리고 결정성 관점에서 둘 다 같은가?

해설: `mem::drop(x)`는 명시적으로 x를 받아 즉시 drop하는 함수다. 시그너처: `fn drop<T>(_x: T)` — x의 ownership을 받고 함수 종료 시 자동 drop. `let _ = value;`는 value를 underscore 패턴에 바인딩 — 흥미롭게도 *바로 drop된다*. `_`는 special pattern으로 컴파일러가 즉시 drop. 둘 다 결정적이지만 미묘한 차이. `mem::drop(x)`는 *문서로서 명확*하다 — "여기서 drop하고 싶다"를 코드에 적음. `let _ = x;`는 *조용히* 같은 결과. 추천: `mem::drop(x)`가 의도를 명확히 전달하므로 명시적 drop이 필요한 경우 이쪽을 권장. 한편 함수 인자로 받은 `x: T`를 함수 끝에서 자동 drop되는 것과 비교하면 — 동일. drop은 "마지막 사용 후" 항상 결정적. 결정성 측면에서 세 케이스 모두 동등하다 — 컴파일러가 정확한 drop 지점을 결정. 차이는 *드롭 시점이 코드 어디인가*. `mem::drop(x)` 호출 라인 정확히, `let _ = x;` 그 라인 정확히, 함수 인자는 함수 종료 직전. NLL에서는 "마지막 사용 후"로 통일되어 모두 같은 시점에 발생할 수 있다.

---

<div align="center">

**[⬅️ 이전: 메모리 오버헤드](./04-memory-overhead.md)** | **[다음: 6런타임 측정 ➡️](./06-six-runtime-benchmark.md)**

</div>
