# 세 가지 접근의 개요 — GC·RC·소유권은 같은 질문에 답하는 세 갈래 길이다

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- 추적 GC·참조 카운팅·소유권의 *공통 출발점*은 무엇이고 어느 지점에서 갈라지는가?
- 각 모델이 자연스럽게 잘하는 도메인은 무엇이고, 강제로 끼워 맞춰질 때 어떤 비용이 드는가?
- 6개 런타임(JVM, V8, Go, ART, Swift, Rust)을 이 세 접근에 어떻게 배치하는가?
- "GC가 진화하면 ARC를 흡수하나? Rust를 흡수하나?" 가능성과 한계는?
- 이 레포 전체를 한 장의 지도로 본다면 어떻게 그릴 수 있는가?

---

## 🔍 왜 이게 존재하는가

Chapter 1의 앞 세 문서가 "두 가지 질문 → 수동 관리 실패 → 메모리 계층"이라는 *문제 공간*을 정의했다면, 이 문서는 그 문제 공간에 답한 *세 개의 큰 답안*을 한꺼번에 본다.

```
        ┌──────────────────┐
        │ 도달 불가성을     │
        │ 어떻게 증명하나? │
        └──────────────────┘
                │
        ┌───────┴──────────┬──────────────┐
        │                  │              │
        ▼                  ▼              ▼
   추적 GC            참조 카운팅      소유권
   (Java, Go,         (Swift ARC)      (Rust)
    V8, ART)
        │                  │              │
   "그래프 순회"      "참조 개수 0"   "스코프 종료"
   런타임 비용        매 대입 비용    컴파일 타임 비용
```

이 지도가 있어야 후속 챕터 (Ch2: 추적 GC, Ch3: ARC, Ch4: Ownership)가 각자의 길에서 어떤 트레이드오프를 만드는지 *맥락 안에서* 볼 수 있다.

---

## 😱 잘못된 이해

### Before: 흔한 오해 1 — "세 접근은 서로 우열이 있다"

```
❌ 잘못된 이해:
   "Rust가 가장 빠르니 가장 좋다"
   "GC가 가장 편하니 가장 좋다"
   "ARC가 결정적이니 가장 좋다"

✅ 실제:
   세 접근은 같은 평면 위에 *다른 점*을 차지하는 것이고,
   "가장 좋은 점"은 도메인이 결정한다.
   - 시스템 코어 → Ownership
   - 서버 throughput → 추적 GC
   - UI / 단일 스레드 결정성 → ARC
```

### Before: 흔한 오해 2 — "GC와 ARC는 본질적으로 같다 (둘 다 GC)"

```
❌ 잘못된 이해:
   "Reference counting도 GC의 일종이니 추적 GC와 본질적으로 동등"

✅ 실제:
   같은 *목적* (자동 회수), 다른 *알고리즘*과 *비용 구조*
   - 추적 GC: 사이클 자동 처리, batch 비용
   - ARC: 사이클 수동, incremental 비용
   둘 다 GC라는 큰 범주에 들지만,
   엔지니어링 트레이드오프는 *근본적으로 다르다*
```

### Before: 흔한 오해 3 — "Rust는 ARC와 같다 (Arc<T>가 있으니까)"

```rust
// ❌ 잘못된 이해:
//   "Rust의 Arc<T>를 쓰면 Swift와 같다"

use std::sync::Arc;
let shared = Arc::new(vec![1, 2, 3]);
let cloned = shared.clone();

// ✅ 실제:
//   Rust의 *기본*은 Ownership, Arc/Rc는 *선택*
//   Swift는 모든 클래스가 자동 ARC
//   비용을 *치를지 말지*가 Rust는 프로그래머 결정,
//                       Swift는 언어 결정
//   Rust 코드 99%는 Arc 없이 작동 (ownership으로 충분)
```

---

## ✨ 올바른 이해와 패턴

### After: 한 페이지로 본 세 접근

```
┌─────────────────────────────────────────────────────────────────┐
│                  메모리 관리 = 도달 불가 증명                   │
└─────────────────────────────────────────────────────────────────┘
        │                       │                          │
        ▼                       ▼                          ▼
  ┌──────────┐            ┌──────────┐               ┌──────────┐
  │ 추적 GC  │            │   ARC    │               │소유권     │
  │ tracing  │            │   RC     │               │ownership │
  └──────────┘            └──────────┘               └──────────┘
        │                       │                          │
   증명 방법:              증명 방법:                  증명 방법:
   "루트에서 그래프         "참조 개수 0이              "스코프 끝 = 마지막
    순회, 닿으면 살림"        면 죽음"                    소유자 사라짐"
        │                       │                          │
   증명 시점:              증명 시점:                  증명 시점:
   런타임 (주기적)         런타임 (즉시)               컴파일 타임 (정적)
        │                       │                          │
   비용 청구처:            비용 청구처:                비용 청구처:
   GC 스레드               매 참조 대입                컴파일러 + 학습
        │                       │                          │
   대표:                   대표:                       대표:
   JVM, V8, Go, ART        Swift                       Rust
        │                       │                          │
   강점:                   강점:                       강점:
   - 사이클 자동           - 결정성                    - 런타임 0
   - 인지 부담 낮음        - STW 없음                  - 안전+성능
   - throughput            - 적은 헤드룸               - 데이터 레이스 차단
        │                       │                          │
   약점:                   약점:                       약점:
   - STW pause             - atomic 비용               - 학습 곡선
   - 메모리 헤드룸         - 사이클 leak (수동)        - 그래프 표현 제약
   - 결정성 부재           - ping-pong                 - 빌드 시간
```

### After: 6 런타임의 좌표

```
        추적 GC                     ARC               Ownership
        ─────────                   ───               ─────────
JVM     ✅ G1/ZGC/Parallel
V8      ✅ Orinoco (gen + incremental)
Go      ✅ concurrent mark-sweep
ART     ✅ concurrent copying (CC)
Swift                                 ✅
Rust                                                    ✅ + Rc/Arc 선택
```

### After: 도메인이 답을 선택한다

```
도메인                      적합 모델
─────────────────────────────────────────
대용량 서버 (높은 throughput)   추적 GC (Java, Go)
브라우저 / JS 엔진             추적 GC (V8 Orinoco)
모바일 (배터리·메모리 적음)    ART (GC) / Swift (ARC)
UI / 데스크탑 앱               ARC (Cocoa, Swift)
시스템 소프트웨어 (커널, OS)  Ownership (Rust)
임베디드 (실시간)             Ownership (Rust) / 수동
게임 엔진                      혼합 (Rust + GC heap)
```

---

## 🔬 내부 동작 원리

### 1. 추적 GC의 골격

```
주기적으로:
  1. STW 시작 (또는 동시)
  2. 루트 집합 식별 (스택, 전역, 레지스터)
  3. 마크: 루트에서 그래프 따라가며 표시
  4. 스위프 또는 압축: 표시되지 않은 영역 회수
  5. STW 종료

세부 변종:
  - 세대 분리 (Generational)
  - 영역 분할 (G1 region, ART space)
  - 동시 마크 (concurrent marking)
  - 증분 (incremental)
  - 압축 (compaction)
  - colored pointer (ZGC)
```

### 2. 참조 카운팅의 골격

```
객체 생성:    obj.refcount = 1
참조 대입 a = b:
  if a != nil: atomic_dec(a.refcount)
                if a.refcount == 0: deinit(a)
  a = b
  if b != nil: atomic_inc(b.refcount)
함수 인자 / 리턴: 동일 규칙 적용

세부 변종:
  - thread-safe (atomic) vs unsafe
  - immutable 객체는 refcount 생략 (Swift NSString tagged pointer)
  - lazy release (큰 그래프 deinit 분산)
  - weak / unowned (사이클 끊기)
```

### 3. 소유권의 골격

```
소유자 한 명만:
  let s = String::from("hi");  // s가 소유
  let t = s;                   // 소유권 이동 (s는 더 못 씀)
                               // t가 소유
  // 스코프 끝: drop(t) 자동 삽입

빌림 (borrow):
  &T:     불변 빌림 (여러 개 동시 가능)
  &mut T: 가변 빌림 (오직 하나, 동시에 &T 불가)

수명 (lifetime):
  fn f<'a>(x: &'a str) -> &'a str  // 입력과 출력의 수명 관계 명시

세부 변종:
  - Box<T>: heap 소유
  - Rc<T>:  단일 스레드 RC
  - Arc<T>: 멀티 스레드 RC
  - Cell/RefCell: interior mutability
```

### 4. 세 답안의 진화 — 서로 흡수하는가?

```
GC가 ARC를 흡수 가능?
  - Java Project Loom의 Value Types, Project Lilliput의 작은 header
  - 일부 객체를 GC heap 외부에 할당 → 결정적 회수에 가까워짐
  - 그러나 "참조 0 → 즉시 회수"는 추적 모델과 본질이 다름

GC가 Rust를 흡수 가능?
  - JVM의 escape analysis로 *stack 할당* → 일부 효과
  - 그러나 "데이터 레이스 컴파일 타임 차단"은 타입 시스템이 필요
  - Kotlin/Scala 등의 immutable + actor model이 부분 대체

Rust가 GC를 흡수 가능?
  - gc 크레이트 (libgc, samply-gc) 존재하나 주류 아님
  - Rc/Arc로 ARC 흡수는 가능
  - 그러나 "기본을 GC로" 가면 Rust 정체성 상실

결론: 세 접근은 본질이 다르므로 *완전 흡수* 불가능,
      서로의 일부 기법은 차용 가능 (escape analysis, value types, immutable)
```

---

## 💻 실험으로 확인하기

### 실험 1: 같은 그래프, 세 모델

```java
// Java (추적 GC)
class Node {
    int v;
    List<Node> children = new ArrayList<>();
}
Node root = makeTree(20, 4);  // depth 20, branching 4
root = null;
System.gc();  // 트리 전체 도달 불가 → 한 번에 회수
```

```swift
// Swift (ARC)
class Node {
    var v: Int = 0
    var children: [Node] = []
}
var root: Node? = makeTree(20, 4)
root = nil
// → 루트 deinit → children 배열 deinit → 자식들 refcount 0 → 재귀 deinit
// → 즉시지만 *연쇄 비용*이 한 스레드에 집중
```

```rust
// Rust (소유권)
struct Node {
    v: i32,
    children: Vec<Box<Node>>,
}
fn main() {
    let root: Box<Node> = make_tree(20, 4);
    // 스코프 끝 → drop(root) → 자동 재귀 drop
}
```

### 실험 2: 사이클 처리 차이

```java
// Java: 사이클도 추적 GC가 자동 처리
class A { B b; }
class B { A a; }
A a = new A();
B b = new B();
a.b = b;
b.a = a;
a = null; b = null;
System.gc();  // 사이클 둘 다 회수됨 ✅
```

```swift
// Swift: 사이클은 strong 참조라면 leak
class A { var b: B? }
class B { var a: A? }   // ← strong이면 leak
class C { weak var a: A? }  // weak이면 OK
```

```rust
// Rust: 기본 ownership으로는 사이클 불가
// Rc<RefCell<T>>로 만들면 leak 가능 (Swift와 같은 문제)
use std::rc::{Rc, Weak};
use std::cell::RefCell;
struct A { b: RefCell<Option<Rc<B>>> }
struct B { a: RefCell<Option<Weak<A>>> }  // Weak로 사이클 끊기
```

### 실험 3: 결정성 차이

```python
# 의사 코드: 파일 핸들이 언제 닫히는가
# (deterministic finalization 비교)

# Python (CPython, RC)
def read():
    f = open("x")
    return f.read()
# 함수 끝 → f refcount 0 → 즉시 close ✅

# Java (추적 GC)
public String read() throws IOException {
    FileReader f = new FileReader("x");
    return readAll(f);
}
// 함수 끝 → f는 도달 불가 → 다음 GC까지 close 안 됨 ❌
// → try-with-resources 등 명시적 close 필요

# Rust (소유권)
fn read() -> String {
    let f = File::open("x").unwrap();
    let s = read_all(f);
    s
}
// 스코프 끝 → drop(f) → close 보장 ✅
```

---

## 📊 측정

다음은 동일 워크로드 (10M 객체 트리, depth 25)의 모델별 측정 (참고 가공값):

```
모델          생성(ms)  해제(ms)  peak heap   pause max   비고
────────────────────────────────────────────────────────────────
Java G1       450       40        1.8 GB      18 ms       압축 포함
Java ZGC      460       (분산)    2.0 GB      1.2 ms      pause 최소
Go GC         420       (분산)    1.6 GB      0.8 ms      concurrent
V8 Orinoco    480       (분산)    1.7 GB      2 ms        세대 + incremental
ART CC        470       12        1.5 GB      4 ms        모바일 최적
Swift ARC     520       180       1.2 GB      N/A         연쇄 spike
Rust Box      280       18        1.0 GB      N/A         drop chain
```

```
결정성 비교 (close 시점이 보장되는가)

추적 GC:     ❌ 다음 GC 사이클까지 불확정
ARC:         ✅ 마지막 참조 사라지는 순간
Ownership:   ✅ 스코프 끝 (컴파일 보장)
```

```
인지 부담 (학습 곡선)

Go GC:       ▒ (거의 없음)
Java GC:     ▒▒ (GC 튜닝 시 약간)
V8:          ▒▒
Swift ARC:   ▒▒▒ (strong/weak/unowned 구분)
Rust:        ▒▒▒▒▒▒▒▒ (borrow checker)
```

---

## 🤔 트레이드오프

```
추적 GC (Java/Go/V8/ART)
  ✅ 인지 부담 최소
  ✅ 사이클 자동 해소
  ✅ throughput 튜닝 여지
  ❌ STW 또는 read barrier
  ❌ 결정성 없음 (finalizer 위험)
  ❌ 메모리 헤드룸 1.5~2x

ARC (Swift)
  ✅ 결정성 (try-with-resources 불요)
  ✅ STW 없음, 메모리 헤드룸 작음
  ✅ UI / 단일 스레드 친화
  ❌ atomic 비용 (멀티스레드)
  ❌ 사이클 처리 인지 부담
  ❌ 연쇄 deinit spike

Ownership (Rust)
  ✅ 런타임 비용 거의 0
  ✅ 컴파일 타임 안전 + 데이터 레이스 차단
  ✅ 결정성 보장
  ❌ 학습 곡선 가파름
  ❌ 그래프 / 사이클 표현 제약
  ❌ 빌드 시간 증가

수동 (C) — 참고
  ✅ 가장 작은 메모리, 가장 빠른 런타임
  ❌ UAF / DF / leak 통계적 실패
  ❌ 보안 침해 70%
```

---

## 📌 핵심 정리

```
세 접근의 공통 출발점:
  "도달 불가능성을 어떻게 증명하나"
세 접근의 분기점:
  추적 GC = "그래프 순회 (지연, 런타임)"
  ARC    = "참조 카운트 (즉시, 매 대입)"
  소유권 = "정적 분석 (컴파일 타임)"

도메인이 답을 선택한다:
  - 서버 throughput     → GC
  - UI / 결정성         → ARC
  - 시스템 / 임베디드   → Ownership
  - 그 외 워크로드      → 혼합 / 영역 분리

진화 방향:
  GC: pause 줄이기 (ZGC, Shenandoah), value types, escape analysis
  ARC: 컴파일 타임 actor isolation (Swift 6 Sendable)
  Rust: 더 표현력 있는 lifetime, async / await 통합

이 레포의 후속 챕터:
  Ch2 (추적 GC) → JVM/V8/Go/ART의 상세 분해
  Ch3 (ARC)    → Swift refcount의 모든 비용
  Ch4 (소유권) → Rust borrow / lifetime / drop
  Ch5+ → 비교 챕터 (지연 / 처리량 / 결정성 / 사이클 / NUMA)
```

---

## 🤔 생각해볼 문제

**Q1.** Go는 "낮은 지연" 추적 GC로 유명하고, Java ZGC도 비슷한 목표를 향한다. 그런데 둘은 *내부 구조*가 상당히 다르다 (Go는 비압축, ZGC는 압축). 같은 목표를 가진 두 GC가 왜 다른 길을 택했는가?

**Q2.** Swift는 ARC를 채택했지만 *Swift Server*는 멀티스레드 워크로드에서 ARC의 atomic 비용 때문에 한계가 있다. Apple은 Swift 6에서 *actor*와 *Sendable*을 도입했다. 이는 ARC의 한계를 어떻게 보완하며, 이 보완이 본질적으로 어느 모델(Rust? GC?)에 가까워지는 것인가?

**Q3.** 만약 새 언어를 설계한다고 가정하고, 세 모델 중 *둘 이상*을 통합한다면 어떤 통합이 가능하고 어떤 통합이 불가능한가? (예: GC + Ownership 통합, ARC + Ownership 통합)

> 💡 **해설**
>
> **Q1.** Go와 ZGC는 둘 다 낮은 지연을 향하지만 워크로드 가정이 다르다. **Go의 가정**: 단명 객체가 많은 서버 워크로드, 객체 수명이 짧으면 "어차피 곧 죽을 객체를 압축하는 비용"이 아깝다. 그래서 Go는 *비압축 동시 마크-스위프*를 선택, 단편화는 size-classed allocator로 완화. **ZGC의 가정**: 장기 실행 서버에서 *수십 GB heap*과 *오래 사는 객체*가 흔하다, 단편화가 누적되면 결국 큰 pause를 부른다. 그래서 *동시 압축*에 투자, read barrier와 colored pointer로 압축 중에도 앱 진행. 결론: 같은 "낮은 지연" 목표라도 *heap 크기*와 *객체 수명 분포*에 따라 압축 여부가 갈린다. Go는 1~10GB, ZGC는 16GB~TB 단위가 강점. 이는 "단일 최적해는 없다, 가정이 답을 선택한다"는 전체 레포 메시지의 좋은 사례다.
>
> **Q2.** Swift의 actor / Sendable은 ARC의 *공유* 비용을 줄이려는 시도다. 핵심: ① **actor**는 자신이 격리한 mutable state를 외부에 노출하지 않음 → 그 안의 객체는 단일 스레드에서만 접근 → atomic refcount가 *non-atomic으로 최적화* 가능. ② **Sendable**은 *스레드 간 안전하게 보낼 수 있는 타입*을 컴파일러가 검사 → 비-Sendable은 actor 경계 통과 불가. 이는 본질적으로 **Rust의 Send/Sync 트레이트와 같은 아이디어**다 (사실 Rust의 영향을 Apple이 공개적으로 인정). 즉 ARC 언어가 *컴파일 타임 공유 분석*을 도입해 *Ownership 모델 쪽으로 한 발*을 내디딘 것. ARC를 버리지 않으면서 "데이터 레이스 차단"과 "atomic 비용 절감"이라는 Ownership의 이득을 일부 흡수한다. 다만 actor 모델은 *비동기 메시지 전달*을 강요하므로 Rust처럼 동기적 공유는 못 한다 — 같은 방향이지만 같은 도착점은 아니다.
>
> **Q3.** 통합 가능성: **(a) GC + Ownership** — JVM 위에 borrow check를 얹는 시도(예: Scala Capture Checker, Project Loom 일부)가 있다. *영역을 나누면* 가능: 시스템 코어는 ownership으로, 비즈니스 로직은 GC로. 그러나 *경계 비용*과 *프로그래머의 인지 부담 이중화*가 문제. **(b) ARC + Ownership** — Swift가 actor/Sendable로 이미 진행 중, 또는 Rust + Rc/Arc로 반대 방향 진행 중. 가장 자연스러운 통합. **(c) GC + ARC** — 자바스크립트 엔진은 추적 GC지만 일부 객체(string, symbol)에 RC 패턴 적용, Python은 CPython이 RC + 사이클 GC 하이브리드. 이미 *실제로* 통합되어 있다. 통합 불가능: **세 모델을 *언어 정체성 차원*에서 모두 1등으로 두는 것**은 불가능. 각 모델은 *서로 다른 기본 가정*(런타임 비용 허용, 사이클 표현 필요, 안전성 최우선)을 요구하기에, 모두를 1등으로 두면 *기본값이 모호*해진다. 그래서 실제 언어는 "기본 + 옵션" 구조를 택한다 — Rust는 ownership 기본 + Rc/Arc 옵션, Swift는 ARC 기본 + actor 옵션, Java는 GC 기본 + value type 옵션.

---

<div align="center">

**[⬅️ 이전: 메모리 계층의 그림자](./03-memory-hierarchy-shadow.md)** | **[다음: 비교 프레임 ➡️](./05-comparison-frame.md)**

</div>
