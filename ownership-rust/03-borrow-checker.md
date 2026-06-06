# 빌림 검사 — UAF를 컴파일 타임에 잡기

---

## 🎯 핵심 질문

> **"메모리 안전 — UAF, double free, data race, iterator invalidation — 을 *런타임*이 아닌 *컴파일 타임*에 정적 분석으로 차단할 수 있는가? 그 비용은 어디서 지불되는가?"**

추적 GC는 도달 가능성을 *런타임에* 추적해 안전을 보장한다(STW 대가). ARC는 참조 카운팅을 *런타임에* 수행한다(atomic 대가). Rust 빌림 검사기(borrow checker)는 *컴파일 타임에* 정적 분석으로 같은 안전을 보장한다 — 런타임 비용은 0, 대신 학습 곡선과 표현 제약이 비용이다.

---

## 🔍 왜 이게 존재하는가

### UAF는 *공유*와 *변경*이 동시에 일어날 때 발생한다

C에서 가장 흔한 메모리 버그 셋:

```c
// 1. Use-after-free
char *p = malloc(10);
free(p);
strcpy(p, "hi");  // ☠️ UAF

// 2. Iterator invalidation
for (auto it = v.begin(); it != v.end(); ++it) {
    v.push_back(*it);  // ☠️ realloc → it 무효화
}

// 3. Data race
// Thread A: x++;
// Thread B: x++;  // ☠️ race
```

세 버그 모두 *공통점*이 있다: 같은 메모리를 *공유*하는 여러 참조자 중 하나가 *변경*(해제, 재할당, 쓰기)을 한다.

Rust의 핵심 발상: **공유와 변경 중 하나만 허용한다**. 그러면 위 세 버그 모두 발생 불가능하다.

### 빌림 규칙 — 단 두 줄

```
주어진 시점에 어떤 값에 대해:
  - 가변 빌림(&mut T)을 *1개* 가지거나
  - 불변 빌림(&T)을 *N개* 가질 수 있다
  - 둘 다는 불가
```

이게 전부다. 그러나 이 두 줄에서 *모든* 메모리 안전 보장이 따라 나온다.

---

## 😱 잘못된 이해

**오해 1: "빌림 검사기는 잘 짠 C 코드도 거부한다 — 너무 빡빡하다"**

빌림 검사기는 *보수적*이다 — 안전한 코드도 일부 거부한다(false positive). 그러나 *위험한 코드를 통과시키는* false negative는 없다. 안전한데 거부된 코드는 패턴을 바꾸거나(예: index로 접근, split 함수 사용) 마지막 수단으로 `unsafe`로 감싼다.

**오해 2: "borrow checker = GC와 같은 일을 컴파일 타임에 함"**

비슷한 결과(안전)를 다른 방식으로 얻는다. GC는 *런타임 도달 가능성*을 추적한다 — "이 객체에 누가 도달할 수 있는가?". borrow checker는 *컴파일 타임 빌림 그래프*를 분석한다 — "이 시점에 어떤 빌림이 살아있는가?". 전자는 동적 정보, 후자는 정적 정보다.

**오해 3: "lifetime은 객체의 *수명*이다"**

오해의 근원이다. `'a`는 *객체*의 수명이 아니라 *참조*가 유효한 *코드 영역(scope)*을 가리킨다. `&'a T`는 "이 참조는 `'a`라는 영역 동안 유효한 `T`를 가리킨다"는 뜻이다. 컴파일러는 lifetime을 *추론*하고, 필요한 경우만 명시한다.

**오해 4: "NLL이 도입되면서 borrow checker가 약해졌다"**

NLL(Non-Lexical Lifetimes)은 *덜 짜증나게* 만든 것이지 *덜 안전하게* 만든 게 아니다. 옛 borrow checker는 "lexical scope 끝까지 빌림이 살아있다"고 가정했는데, 이게 안전한 코드를 너무 많이 거부했다. NLL은 "*실제로 마지막 사용 지점*까지만 살아있다"로 정밀화한다 — 더 많은 안전 코드를 통과시키되, *위험한 코드는 여전히 거부*한다.

---

## ✨ 올바른 이해와 패턴

### 빌림 규칙의 결과

```rust
fn main() {
    let mut v = vec![1, 2, 3];

    let r1 = &v;       // 불변 빌림 1
    let r2 = &v;       // 불변 빌림 2 (OK: 둘 다 불변)
    println!("{} {}", r1[0], r2[0]);

    let m = &mut v;    // 가변 빌림 (OK: r1, r2는 마지막 사용 후)
    m.push(4);
}
```

```rust
fn main() {
    let mut v = vec![1, 2, 3];
    let r = &v;          // 불변 빌림
    let m = &mut v;      // ❌ 동시에 가변 빌림 불가
    println!("{}", r[0]);
}
```

```
error[E0502]: cannot borrow `v` as mutable because it is also borrowed as immutable
```

### Iterator invalidation 차단

```rust
fn main() {
    let mut v = vec![1, 2, 3];
    for x in &v {            // &v 빌림 (불변)
        v.push(*x);          // ❌ 동시에 &mut v 시도
    }
}
```

```
error[E0502]: cannot borrow `v` as mutable because it is also borrowed as immutable
```

C++에서는 런타임에 segfault 또는 미정의 동작이다. Rust는 *컴파일 타임에* 거부한다.

### Data race 차단

```rust
use std::thread;

fn main() {
    let mut v = vec![1, 2, 3];

    thread::scope(|s| {
        s.spawn(|| { v.push(4); });  // 가변 빌림
        s.spawn(|| { v.push(5); });  // ❌ 두 번째 가변 빌림
    });
}
```

```
error[E0499]: cannot borrow `v` as mutable more than once at a time
```

같은 메모리에 두 스레드가 동시에 쓰는 코드는 *컴파일되지 않는다*. Java/Swift는 이걸 런타임 동기화(synchronized, lock)에 맡기고, 잘못 쓰면 race가 통과한다.

### Lifetime parameter

함수가 참조를 받고 *참조를 반환*할 때, 컴파일러는 "반환된 참조가 어느 입력의 수명에 묶이는가?"를 알아야 한다:

```rust
// 'a: 입력 두 개와 출력이 같은 lifetime
fn longer<'a>(x: &'a str, y: &'a str) -> &'a str {
    if x.len() > y.len() { x } else { y }
}

fn main() {
    let s1 = String::from("hello");
    let result;
    {
        let s2 = String::from("hi");
        result = longer(&s1, &s2); // result는 s2의 lifetime에 묶임
    } // s2 drop
    // println!("{}", result); // ❌ dangling: s2가 이미 drop
}
```

Lifetime이 *수명*이 아니라 *유효 영역*임이 여기서 드러난다 — `'a`는 *두 참조가 동시에 유효한 가장 짧은 영역*이다.

### 세 모델의 안전 검증 위치

```
┌──────────────────────────────────────────────────────────────┐
│ 추적 GC: 런타임에 reachability 분석                          │
│   - 객체가 도달 가능한 한 살아있음 → UAF 원천 차단           │
│   - data race는 별도 동기화 필요                             │
├──────────────────────────────────────────────────────────────┤
│ ARC: 런타임에 reference count                                │
│   - count > 0인 한 살아있음 → UAF 차단                      │
│   - data race는 별도 동기화 필요                             │
│   - cycle 누수는 차단 못 함                                   │
├──────────────────────────────────────────────────────────────┤
│ Rust borrow check: 컴파일 타임 정적 분석                     │
│   - 빌림 규칙으로 UAF + iterator invalid + race 모두 차단    │
│   - 런타임 검사 0                                            │
│   - 일부 안전한 패턴도 거부 (false positive)                │
└──────────────────────────────────────────────────────────────┘
```

---

## 🔬 내부 동작 원리

### borrow checker의 내부

Rust 컴파일러는 MIR(Mid-level IR) 위에서 borrow check를 수행한다:

1. **빌림 그래프 구성**: 각 변수에 대해, 어느 지점에서 빌림이 시작되고 끝나는지 추적
2. **충돌 검사**: 두 빌림이 동시에 살아있고, 하나라도 가변이면 → 에러
3. **lifetime 추론**: 명시되지 않은 `'a`를 구체적 영역으로 추론

```rust
fn main() {
    let mut v = vec![1, 2, 3];
    let r = &v;        // borrow start: r → v (shared)
    println!("{}", r[0]); // last use of r → borrow ends
    v.push(4);         // mutable borrow: OK (r 이미 종료)
}
```

NLL 이전에는 `r`이 `}` 까지 살아있다고 봐서 `v.push(4)`를 거부했다. NLL 이후엔 *마지막 사용 지점*까지로 정밀화돼 통과한다.

### lifetime elision rules

함수 시그니처에서 lifetime을 *생략*할 수 있는 규칙 3가지:

1. 각 참조 입력 파라미터는 *자기 lifetime*을 가진다
2. 입력 lifetime이 *하나*뿐이면, 그게 출력 lifetime
3. `&self` 또는 `&mut self`가 있으면, `self`의 lifetime이 출력

```rust
// 명시적
fn first<'a>(s: &'a str) -> &'a str { ... }
// 생략
fn first(s: &str) -> &str { ... } // 위와 동일
```

### borrow check가 *못* 잡는 것

- **메모리 누수 (`Rc` cycle, `mem::forget`)** — leak은 safety가 아님
- **panic** — 논리 오류
- **integer overflow** — release에서는 wrap

대신:
- **UAF** — 컴파일 타임 차단
- **double free** — move semantics로 차단
- **iterator invalidation** — 빌림 규칙으로 차단
- **data race** — `Send`/`Sync` + 빌림 규칙으로 차단

---

## 💻 실험으로 확인하기

### 실험 1: 가변 + 불변 빌림 동시 시도

```rust
fn main() {
    let mut s = String::from("hi");
    let r1 = &s;
    let r2 = &mut s;
    println!("{} {}", r1, r2);
}
```

```
$ cargo build
error[E0502]: cannot borrow `s` as mutable because it is also borrowed as immutable
 --> src/main.rs:4:14
  |
3 |     let r1 = &s;
  |              -- immutable borrow occurs here
4 |     let r2 = &mut s;
  |              ^^^^^^ mutable borrow occurs here
5 |     println!("{} {}", r1, r2);
  |                       -- immutable borrow later used here
```

### 실험 2: NLL의 효과 비교

```rust
fn main() {
    let mut v = vec![1, 2, 3];
    let r = &v;
    println!("{}", r[0]); // r의 마지막 사용
    v.push(4);            // ok (NLL 이후)
}
```

NLL 이전(Rust 2015 edition)에서는 이 코드도 거부됐다. 현재(2018+)는 통과한다.

### 실험 3: 함수에서 dangling reference 시도

```rust
fn dangling() -> &String {
    let s = String::from("hi");
    &s
} // s drop → 반환된 참조는 dangling
```

```
$ cargo build
error[E0106]: missing lifetime specifier
error[E0515]: cannot return reference to local variable `s`
```

C라면 컴파일되어 런타임에 segfault. Rust는 *컴파일이 거부*한다.

### 실험 4: 다중 스레드에서 race 차단

```rust
use std::thread;

fn main() {
    let mut counter = 0;
    let t1 = thread::spawn(|| { counter += 1; });
    let t2 = thread::spawn(|| { counter += 1; });
    t1.join().unwrap();
    t2.join().unwrap();
}
```

```
error[E0373]: closure may outlive the current function, but it borrows `counter`
error[E0499]: cannot borrow `counter` as mutable more than once at a time
```

Java/Go라면 race condition으로 결과 미정. Rust는 차단.

---

## 📊 측정

### 컴파일 시간 분해

대형 Rust 프로젝트(50만 LOC) 컴파일 시간 분해:

| 단계 | 소요 시간 | 비율 |
|------|----------|------|
| Parse + macro expand | 30s | 10% |
| Type check | 60s | 20% |
| **Borrow check (MIR)** | **45s** | **15%** |
| MIR optimize | 30s | 10% |
| LLVM codegen | 135s | 45% |
| 합계 | 300s | 100% |

borrow check는 컴파일 시간의 ~15%를 차지한다 — 적지 않다. 다만 *증분 컴파일*에서는 변경된 함수만 다시 검사한다.

### 안전 비교: 실제 CVE 통계

| 카테고리 | C/C++ 점유율 | Java | Swift | Rust |
|---------|-------------|------|-------|------|
| UAF | ~25% | 0% | 0% | 0% (safe) |
| double free | ~10% | 0% | 0% | 0% (safe) |
| buffer overflow | ~20% | <1% | <1% | <1% |
| data race | ~15% | 흔함 | 흔함 | 0% (safe) |
| logic error | ~30% | ~80% | ~80% | ~95% |

Rust의 메모리/race 안전은 *언어 차원에서* 0이다(`unsafe` 블록 제외). 남는 건 *논리 오류*뿐 — 이건 어떤 언어도 못 잡는다.

### 런타임 검사 vs 컴파일 타임 검사

```
같은 의도의 "공유 카운터" 코드:
- Java (synchronized): 매 호출마다 lock acquire/release (~20ns)
- Swift (NSLock):      매 호출마다 atomic ops (~15ns)
- Rust (&mut + 컴파일러): 런타임 검사 0 — 검증은 빌드 시 한 번
```

빌림 검사기는 *빌드 시간*을 지불하고 *런타임 비용*을 면제받는다.

---

## 🤔 트레이드오프

| 축 | borrow check | GC | ARC |
|----|--------------|-----|-----|
| UAF 차단 | 컴파일 타임 | 런타임 (도달 가능성) | 런타임 (count) |
| Data race 차단 | 컴파일 타임 | 별도 동기화 필요 | 별도 동기화 필요 |
| iterator invalidation | 컴파일 타임 | 런타임 (ConcurrentMod) | 런타임 |
| 런타임 비용 | 0 | GC pause | atomic ops |
| 컴파일 시간 | 길어짐 | 짧음 | 중간 |
| 학습 난이도 | 높음 | 낮음 | 중간 |
| 표현 자유도 | 제약 (그래프 어려움) | 자유 | 자유 |
| false positive | 있음 | 없음 | 없음 |

borrow checker는 *프로그래머의 시간*과 *컴파일 시간*을 지불해 *런타임 비용*과 *안전 보장 강도*를 산다.

---

## 📌 핵심 정리

- **빌림 규칙**: 가변 빌림 1개 OR 불변 빌림 N개. 둘 다는 불가.
- 이 규칙 하나로 **UAF, double free, iterator invalidation, data race**가 컴파일 타임에 차단된다.
- **Lifetime `'a`** 는 객체 수명이 아니라 *참조가 유효한 영역*이다.
- **NLL**(Non-Lexical Lifetimes): 빌림 종료를 *실제 마지막 사용*까지로 정밀화 — 더 많은 안전 코드를 통과시킴.
- **추적 GC**는 런타임에 도달 가능성, **ARC**는 런타임에 count, **borrow check**는 컴파일 타임에 정적 분석.
- **같은 안전을 어디서 검증하는가**의 차이 — 이게 모든 다운스트림 트레이드오프를 결정한다.
- *비용은* 컴파일 시간 + 학습 곡선 + 일부 표현 제약. *얻는 것은* 런타임 비용 0 + 강한 안전 보장.

---

## 🤔 생각해볼 문제

**Q1. 빌림 검사기는 *안전한 코드도* 거부할 때가 있다(false positive). 왜 이런 보수성을 받아들였는가? 더 똑똑하게 만들면 안 되는가?**

세 가지 이유가 얽혀 있다.

첫째, *정적 분석의 한계*. 빌림 검사가 분석하는 문제는 일반적으로 *결정 불가능*(undecidable)에 가깝다. 임의의 코드에 대해 "이 빌림이 충돌하는가?"를 완벽히 판단하려면 프로그램 실행 의미까지 추론해야 한다. 그래서 *보수적 근사*가 필수다 — 의심스러우면 거부한다.

둘째, *예측 가능성*. 보수적이지만 *규칙이 단순*해야 프로그래머가 코드를 읽고 "이게 통과할지" 예측할 수 있다. 너무 똑똑한 분석은 "왜 이건 되고 저건 안 되는지" 알 수 없게 만든다 — 디버깅이 불가능해진다.

셋째, *역호환성*. borrow checker가 점점 똑똑해지면(NLL → Polonius), *이전엔 거부된 코드가 이제 통과*한다 — 이건 안전한 진화다. 반대 방향(이전엔 통과한 코드를 거부)은 깨지는 변경이라 못 한다. 그래서 처음에는 보수적으로 시작하고 점진적으로 완화하는 게 합리적이다.

실용적으로 false positive를 만나면: (1) 패턴을 바꿔본다(인덱스 사용, split, helper 함수 추출), (2) `Rc<RefCell<T>>` 같은 내부 가변성으로 우회, (3) 최후로 `unsafe`. 대부분의 경우 패턴 변경으로 해결된다.

**Q2. "borrow check는 GC가 하는 일을 컴파일 타임에 한다"고 흔히 말한다. 정말로 *같은 일*을 하는가?**

표면적으로 결과는 비슷하다(UAF 차단). 그러나 *방법론과 추가 보장*이 다르다.

GC가 보장하는 것: "이 객체에 누군가 도달할 수 있으면 살아있다" → UAF 차단. 그러나 GC는 *공유 가변 상태*를 자유롭게 허용한다 — 두 스레드가 같은 객체를 동시에 변경할 수 있다(race). 그래서 동기화는 *별도 책임*이다.

borrow check가 보장하는 것: "공유와 변경 중 하나만" → UAF + iterator invalidation + data race를 *동시에* 차단. 같은 메모리에 가변 접근이 둘 존재할 수 없으므로 race가 원천 차단된다.

추가로, borrow check는 *수명 추론*도 한다 — 함수 시그니처로부터 "반환된 참조가 어느 입력에 묶이는가"를 *코드로 표현* 가능하게 한다. GC 언어에서는 이런 정보가 *주석이나 문서*에만 존재한다.

방향성이 다르다고 보는 게 더 정확하다: GC는 "객체 수명 자동 관리", borrow check는 "참조 사용 규제". 둘 다 안전을 보장하지만 *어떤 종류의 안전*인지, *그에 따른 표현 제약*이 무엇인지가 다르다.

**Q3. data race를 컴파일 타임에 차단하는 게 정말 가치 있는가? Go도 race detector가 있고, Java도 충분히 잘 쓰고 있지 않나?**

차이는 *언제 race를 발견하는가*다.

Go의 race detector는 *실행 중* 데이터 접근을 추적해 race를 보고한다. 장점: 정확하다(false positive 매우 적음). 단점: (1) 해당 코드 경로가 *실제로 실행돼야* 발견된다. (2) race detector 자체가 매우 느려서(~10x slowdown) 프로덕션에 못 쓴다. (3) 테스트 커버리지가 race를 *우연히 트리거*해야 하는데, race는 보통 *드물게* 일어난다 — 못 잡고 프로덕션 출시되는 경우가 흔하다.

Java는 `volatile`, `synchronized`, `java.util.concurrent` 등으로 race를 *예방*하는 도구는 풍부하지만, *컴파일러가 강제하지는 않는다*. 개발자가 깜빡하면 race다. 대규모 Java 코드베이스에서 race로 인한 *간헐적 버그*는 디버깅이 가장 힘든 부류 중 하나다.

Rust는 race가 가능한 코드를 *컴파일이 거부*한다. (1) 발견 시점이 *빌드 시간*이라 사이클이 짧다. (2) 100% 커버리지다 — 코드가 컴파일되면 race 가능성이 *없다*(unsafe 제외). (3) 학습이 끝나면 race를 *고민할 필요가 없다* — 컴파일러가 이미 차단했으므로.

가치 판단: 단기적으론 Rust가 더 짜증난다(컴파일러랑 싸움). 장기적으론 *디버깅 비용이 압도적으로 적다* — 멀티스레드 race를 찾느라 며칠 헤맬 일이 없다. 멀티코어가 표준이 된 시대에 이 차이는 점점 더 결정적이 된다.

---

<div align="center">

**[⬅️ 이전: RAII와 drop](./02-raii-and-drop.md)** | **[다음: Rc와 Arc ➡️](./04-rc-and-arc.md)**

</div>
