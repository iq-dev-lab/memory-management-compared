# 수동 관리의 문제 — UAF·이중해제·누수가 만든 자동화의 필요성

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- C/C++의 수동 메모리 관리는 *왜* 자동화로 대체되었는가? 단순히 "버그가 있어서"가 답인가?
- Use-after-free, double-free, leak — 이 세 버그의 근본 원인은 같은가 다른가?
- 자동화의 비용은 "사라진" 것이 아니라 *어디로 옮겨간* 것인가?
- GC·ARC·Ownership은 각각 어떤 수동 관리 버그를 어떤 가격으로 제거하는가?
- "수동 관리 = 빠름" 신화는 어디서 깨지는가?

---

## 🔍 왜 이게 존재하는가

1972년 K&R C가 `malloc`/`free`를 표준화한 이래 약 30년간 수동 관리는 시스템 프로그래밍의 표준이었다. 그러나 2000년대 들어 누적 통계가 명확해졌다:

```
Microsoft Security Response Center (2019):
  Microsoft 제품 CVE의 약 70%가 메모리 안전 문제
  
Chromium 보안 버그 분석 (2020):
  심각도 high/critical 버그의 약 70%가 메모리 안전 문제
  
대표 카테고리:
  - use-after-free (UAF)
  - double-free
  - buffer overflow
  - 메모리 누수 (denial of service 경로)
```

이 데이터는 단순한 "프로그래머가 부주의해서"가 아니다. 수동 관리는 **모든 호출 지점에서 객체의 수명을 정확히 추적**할 것을 인간에게 요구한다. 객체가 함수 경계, 콜백, 스레드를 넘나들 때 인간의 작업 메모리는 곧 한계에 도달한다.

이 문서는 세 가지 대표 버그를 분해하고, GC·ARC·Ownership 각각이 *어떤 비용을 지불해* 그 버그를 제거하는지 본다.

---

## 😱 잘못된 이해

### Before: 흔한 오해 1 — "조심하면 수동 관리도 안전하다"

```c
// ❌ 잘못된 이해: "use-after-free는 코드 리뷰로 잡힌다"

char* get_name(int id) {
    char buf[64];
    sprintf(buf, "user_%d", id);
    return buf;   // ← 스택 변수 주소 반환 (UAF의 시작)
}

void caller() {
    char* name = get_name(42);
    printf("%s\n", name);  // 운이 좋으면 출력, 나쁘면 쓰레기, 최악은 보안 침해
}

// ✅ 실제:
// 단일 함수에선 명백해 보여도,
// 함수 경계 + 콜백 + 스레드를 넘으면 인간은 추적 못 함
// "조심하면 된다"는 통계적으로 거짓
```

### Before: 흔한 오해 2 — "메모리 누수는 GC만 막을 수 있다"

```cpp
// ❌ 잘못된 이해: "RAII 같은 C++ 기법은 누수의 근본 해결책이 아니다"

void leak() {
    int* arr = new int[1000];
    if (some_condition()) return;   // delete 잊음 → 누수
    delete[] arr;
}

// ✅ 실제:
// C++ unique_ptr / shared_ptr (스마트 포인터)도 자동 관리
// 사실상 컴파일 타임 ownership + 런타임 RC
// "GC만이 자동 관리"가 아님

std::unique_ptr<int[]> arr(new int[1000]);
if (some_condition()) return;  // unique_ptr 소멸자가 자동 delete
```

### Before: 흔한 오해 3 — "자동화는 비용이 없다"

```javascript
// ❌ 잘못된 이해: "JS는 GC라서 메모리에 신경 안 써도 된다"

const handlers = [];
function attach(el) {
    const handler = () => console.log(el.id);
    el.addEventListener('click', handler);
    handlers.push(handler);  // 핸들러를 전역 배열에 보관
}
// 노드를 DOM에서 제거해도 handlers 배열이 잡고 있어 GC 못 함

// ✅ 실제:
// GC도 "도달 가능한 객체는 안 지운다"
// 의도치 않은 강한 참조 = GC 시대의 누수
// 자동화는 비용을 "사라지게" 한 게 아니라 "성격을 바꿈"
```

---

## ✨ 올바른 이해와 패턴

### After: 세 가지 버그의 *근본* 분류

```
                   소유권 정보 부족             vs.        소유권 정보 잘못
                   ─────────────                          ───────────────
  ┌──────────────────────────────────────────┐
  │ 누수 (leak):         "언제 끝나는지 아무도 모름"  │  ← Q1에 답 못 함
  │ UAF:                 "끝났는데 누가 아직 본다"   │  ← Q1을 잘못 답함
  │ Double-free:         "끝났는데 또 끝낸다"        │  ← Q1을 두 번 답함
  └──────────────────────────────────────────┘

근본 원인:  "도달 가능성"을 사람이 머릿속에서 시뮬레이션해야 함
            → 함수·스레드 경계에서 시뮬레이션 실패
            → 자동화가 답
```

### After: 자동화의 *3대 전략*

```
        UAF         Double-free      Leak (사이클)
─────────────────────────────────────────────────────────────
GC      O (도달성)    O (한 번만 수집)  O (사이클도 도달성으로 처리)
ARC     O (refcount)  O (count로 보호)  X (사이클은 수동 weak)
Rust    O (borrow ck) O (move semantics) △ (Rc 사이클 시 수동)
```

`O`는 *자동적으로* 막아준다는 뜻. `△`는 안전하지만 메모리는 샐 수 있다는 뜻.

### After: 비용은 사라지지 않고 *옮겨간다*

```
수동 관리:
    [CPU]  ↓ 거의 0
    [인지] ↑↑ 함수마다 수명 추적
    [버그] ↑↑ UAF/DF/leak

GC:
    [CPU]  ↑ 주기적 스캔
    [인지] ↓ "그냥 두면 됨"
    [버그] ↓ UAF/DF 자동 해소, leak은 *의도치 않은 참조*로 변형

ARC:
    [CPU]  ↑ 매 대입마다 atomic
    [인지] ↓ "참조하면 자동 +1"  (단, weak 표기 필요)
    [버그] ↓ UAF/DF 자동 해소, leak은 *사이클*로 잔존

Ownership:
    [CPU]  ↓ drop 한 번
    [인지] ↑↑ borrow checker 요구사항 학습
    [버그] ↓↓ 컴파일 타임에 UAF/DF 차단, leak은 의도적 외엔 거의 없음
```

---

## 🔬 내부 동작 원리

### 1. Use-after-free의 메커니즘과 세 가지 해법

UAF의 본질: *살아있는 참조*와 *해제된 메모리*가 동시에 존재.

```c
// C: UAF
char* p = malloc(64);
free(p);
strcpy(p, "boom");  // 해제된 메모리에 쓰기 — 정의되지 않은 동작
```

**GC**: 도달 가능한 한 free되지 않는다. `p`가 살아있으면 그 객체는 도달 가능 → 회수 안 함 → UAF 불가.

**ARC**: 참조가 있으면 refcount ≥ 1 → free 안 됨. 회수의 *전제*가 "참조가 모두 사라짐"이므로 UAF가 정의상 불가.

**Rust**: 컴파일러가 lifetime을 검사 — `p`의 lifetime이 해제 후까지 이어지면 *컴파일 에러*.

```rust
let p;
{
    let s = String::from("hi");
    p = &s;
}  // s 소멸
println!("{}", p);  // ← 컴파일 에러: "borrowed value does not live long enough"
```

### 2. Double-free의 메커니즘과 세 가지 해법

Double-free의 본질: 같은 객체를 두 번 해제 → allocator 내부 자료구조 파괴 → 보안 침해 경로.

```c
// C: Double-free
char* p = malloc(64);
free(p);
free(p);  // 같은 주소 두 번 → 힙 corruption
```

**GC**: 회수 자체가 GC 한 주체의 단일 결정 → 같은 객체를 두 번 회수할 길 없음.

**ARC**: refcount가 0이 되어야만 해제. 0이 된 다음에는 그 객체에 접근할 참조가 없음 → 다시 0 만들 길 없음.

**Rust**: Move semantics — `drop(p); drop(p);`는 *컴파일 에러*. 첫 `drop` 후 `p`는 *moved* 상태로 더 이상 쓸 수 없음.

```rust
let s = String::from("hi");
drop(s);
drop(s);  // ← 컴파일 에러: "use of moved value: `s`"
```

### 3. Leak의 메커니즘과 세 가지 해법

Leak의 본질: 더 이상 *논리적으로* 필요하지 않은데 *물리적으로* 도달 가능하다고 시스템이 잘못 판단.

```javascript
// JS: 의도치 않은 강한 참조
let cache = new Map();
function memoize(key) {
    if (!cache.has(key)) {
        cache.set(key, computeExpensive(key));
    }
    return cache.get(key);
}
// cache가 모든 결과를 영원히 들고 있음 → 메모리 무한 증가
```

**GC**: 도달 가능한 한 회수 안 함. 강한 참조가 잡고 있으면 그건 *정의상 leak이 아님* → 인간이 의도와 도달성의 불일치를 *직접 발견*해야 한다. WeakMap/WeakRef로 보완.

**ARC**: 사이클(A → B → A)이면 둘 다 refcount ≥ 1 → 영원히 안 죽음. `weak`/`unowned`로 *프로그래머가 끊어줘야* 함.

```swift
class Person {
    var pet: Pet?
}
class Pet {
    var owner: Person?  // ← 이걸 weak로 안 하면 사이클 leak
}
```

**Rust**: 기본 소유권은 트리 구조 → 사이클 표현 불가 → leak 거의 없음. 단 `Rc<RefCell<T>>`로 사이클 만들면 *안전하지만* leak 가능 (Swift와 동일 문제).

### 4. "왜 자동화가 필요한가" — 인지 한계의 정량화

수동 관리에서 인간이 추적해야 하는 상태 공간:

```
복잡도:
  N개 객체, M개 함수 경계, K개 스레드
  → 가능한 수명 시퀀스: O(N! × 2^M × K^N)
  → 인간 작업 메모리: 4~7 청크
  → 결과: N > 10 즈음부터 통계적 실수
  
사례:
  Linux 커널 commit log: "fix memory leak in ..." 패치가 매년 수백 건
  Postgres source: free 호출과 짝을 맞추기 위해 매크로 시스템 도입
```

자동화의 *필연성*은 인간의 한계에 기반한 통계적 사실이지, "프로그래머가 게을러서"가 아니다.

---

## 💻 실험으로 확인하기

### 실험 1: 세 모델에서 같은 "리스트 회수" 작성

```c
// C — 모든 노드 free 책임이 프로그래머에게
typedef struct Node { int v; struct Node* next; } Node;
void free_list(Node* head) {
    while (head) {
        Node* n = head->next;
        free(head);
        head = n;
    }
}
// 잊거나, 두 번 호출하면 버그
```

```swift
// Swift — 헤드 참조 끊으면 자동 연쇄
class Node {
    var v: Int = 0
    var next: Node?
}
var head: Node? = ...
head = nil  // refcount 0 → deinit 연쇄
```

```rust
// Rust — Box<Node>가 스코프 떠나면 자동
struct Node { v: i32, next: Option<Box<Node>> }
fn main() {
    let head: Option<Box<Node>> = make_list();
    // 함수 끝에서 자동 drop, 컴파일러가 보장
}
```

### 실험 2: UAF를 시도해보기

```c
// C — 동작은 하지만 정의되지 않은 행동
char* p = malloc(64);
strcpy(p, "data");
free(p);
printf("%s\n", p);  // 운에 따라 출력될 수 있음
```

```rust
// Rust — 컴파일러가 차단
fn main() {
    let p;
    {
        let s = String::from("data");
        p = &s;
    }
    println!("{}", p);
    // ↑ error[E0597]: `s` does not live long enough
}
```

### 실험 3: ARC 사이클 leak 측정

```swift
class A {
    var b: B?
    deinit { print("A deinit") }
}
class B {
    var a: A?    // strong reference
    deinit { print("B deinit") }
}

func leak() {
    let a = A()
    let b = B()
    a.b = b
    b.a = a   // 사이클
}
leak()
// 출력: (없음) — 둘 다 영원히 살아 있음

// 해결: var a: A? → weak var a: A?
```

---

## 📊 측정

다음은 100,000노드 LinkedList의 생성·해제 측정 결과 (가공 참고값):

```
모델           해제 (ms)   메모리 (MB)   런타임 안전   누수 검출
─────────────────────────────────────────────────────────────────
C malloc/free  0.8         9.5           ❌           valgrind 필요
C++ unique_ptr 1.0         9.5           ✅ (RAII)    Sanitizer
Java G1        4.2         16            ✅           내장
Go GC          3.8         14            ✅           pprof
Swift ARC      2.5         11            ✅           Instruments
Rust Box       0.9         9.6           ✅✅         빌드 시간 차단
```

```
대표 보안 CVE 카테고리 분포 (Chromium 2015~2020)
  
  use-after-free:   ███████████████  44%
  buffer-overflow:  █████████        26%
  double-free:      ██               5%
  type-confusion:   ████             10%
  기타:             ████             15%
  
  메모리 안전 합계: 75% — 자동화의 *경제적* 동기
```

---

## 🤔 트레이드오프

```
C 수동 관리 (malloc/free)
  ✅ 런타임 오버헤드 거의 0
  ✅ 메모리 사용 가장 작음
  ✅ 결정적 회수
  ❌ UAF·DF·leak 통계적 필연
  ❌ 인지 부담 매우 큼
  ❌ 보안 침해 경로 70%

GC (Java/Go/JS)
  ✅ UAF·DF 완전 차단
  ✅ 인지 부담 가장 작음
  ✅ 사이클 자동 처리
  ❌ STW, throughput 비용
  ❌ "의도치 않은 강한 참조" leak 잔존
  ❌ 결정성 부재

ARC (Swift)
  ✅ UAF·DF 차단, 결정적
  ✅ STW 없음
  ❌ atomic 비용
  ❌ 사이클 leak (weak 수동)
  ❌ 매 참조 변경 시 CPU

Ownership (Rust)
  ✅ UAF·DF 컴파일 타임 차단
  ✅ 런타임 비용 거의 0
  ✅ 결정적
  ❌ 학습 곡선 가파름
  ❌ 그래프·사이클 표현 어려움
  ❌ 빌드 시간 증가
```

---

## 📌 핵심 정리

```
수동 관리의 실패는 도덕 문제가 아니라 *인지 한계 문제*다.
  → N개 객체의 수명을 모든 호출 지점에서 인간이 추적 = 통계적으로 실패

세 가지 자동화의 답:
  - GC:    "도달 가능성을 추적해줄게" → UAF·DF 모두 해소, leak은 *모양*만 바뀜
  - ARC:   "참조 개수를 셀게" → UAF·DF 해소, 사이클 leak은 프로그래머 몫
  - Rust:  "수명을 컴파일러가 증명할게" → UAF·DF 빌드 시간 차단, leak 최소

비용은 사라지지 않고 *옮겨간다*:
  - GC:    프로그래머의 시간 → 런타임의 CPU·메모리 헤드룸
  - ARC:   프로그래머의 시간 → 매 대입의 CPU + 사이클 처리 인지 부담
  - Rust:  프로그래머의 시간 → 컴파일러의 시간 + 학습 시간
```

---

## 🤔 생각해볼 문제

**Q1.** "C는 빠르고 Java는 느리다"는 통념의 근거 중 하나는 GC 오버헤드다. 그러나 어떤 워크로드에서는 Java가 C와 비슷하거나 빠를 수 있다. 어떤 워크로드에서, 왜 그런가?

**Q2.** Rust의 borrow checker는 UAF·DF를 컴파일 타임에 막지만, 그래프 자료구조를 작성할 때 *과도하게* 거절한다 (false positive). 이 비용을 줄이려면 어떤 우회로가 있고, 그 우회로가 다시 어떤 비용을 만드는가?

**Q3.** 만약 "수동 관리 + 정적 분석기"로 자동화 없이 안전성을 확보하려 한다면 (예: 강력한 lint, MISRA C 같은 가이드라인), 왜 산업계가 결국 GC/ARC/Ownership으로 옮겨갔는가?

> 💡 **해설**
>
> **Q1.** Java가 C와 비슷하거나 빨라지는 워크로드는 **단명 객체가 많은(short-lived allocation heavy) 처리**, 특히 generational hypothesis가 잘 맞는 경우다. Young generation에 단명 객체가 몰리면 G1·ZGC는 *복사 후 일괄 폐기*로 회수하므로 1바이트당 비용이 0에 수렴한다. 반면 C는 매 객체마다 `malloc`/`free`의 *개별 호출 비용*과 메모리 단편화 비용을 치른다. 또한 JIT가 인라이닝·escape analysis로 stack allocation까지 시도하면, 동등한 C 코드의 heap 사용보다 빠를 수 있다. 실제 벤치마크에서 "throughput 중심 서버"는 Java가 C++의 0.8~1.2배 범위에 들어가는 경우가 흔하다. 통념의 근거는 *latency tail*과 *peak memory* 쪽이지, throughput 자체가 항상 느린 것은 아니다.
>
> **Q2.** Rust의 borrow checker는 *공유 변경 가능 참조*를 금지하므로 양방향 연결 리스트·그래프·트라이 등이 직접 표현되지 않는다. 우회로는 ① `Rc<RefCell<T>>` (런타임 RC + 런타임 borrow 검사) — 사이클 leak 가능, RC 오버헤드 부활, ② `unsafe` 블록과 raw pointer — 컴파일러가 안전성 검증 포기, 다시 C의 UAF 위험, ③ 인덱스 기반 자료구조 (`Vec<Node>` + `usize` index) — *논리적* 참조를 인덱스로 표현, 안전하지만 코드 복잡도 증가, GC가 다른 영역으로 변형되는 효과. 즉 우회로는 비용을 *런타임 / 안전성 / 인지 부담* 중 한 곳으로 재분배한다. "공짜 점심은 없다"가 다시 작동한다.
>
> **Q3.** 정적 분석기 접근은 1990~2000년대에 진지하게 시도되었다 (PREfast, Coverity, Klocwork, MISRA C, NASA JPL Coding Standard). 이들은 *상당한* 버그를 잡지만 산업계 전반의 표준이 되지 못한 이유는 세 가지다. ① **불완전성**: 정적 분석은 본질적으로 보수적이라 false positive와 false negative 사이에서 한 쪽을 골라야 한다. 후자를 고르면 안전이 깨지고, 전자를 고르면 개발자 피로가 극심해진다. ② **언어 외부 강제**: C 자체 표준이 아니라 코딩 가이드라인이므로 *준수 강제*가 개별 조직 책임 — 통계적으로 누수가 생긴다. ③ **인지 부담은 그대로**: 분석기가 통과해도 *프로그래머가 수명을 머릿속에 갖고 있어야 함*은 동일. 결국 GC/ARC/Ownership은 "안전성을 *언어 차원*에서 강제"하고 "비용을 *인지 외부로 외주*"한다는 점에서 정적 분석기보다 산업 채택이 우월했다. NASA·항공·자동차처럼 분석기로 충분한 도메인은 여전히 그 길을 가지만, 일반 산업은 자동화로 이동했다.

---

<div align="center">

**[⬅️ 이전: 두 가지 질문](./01-two-questions.md)** | **[다음: 메모리 계층의 그림자 ➡️](./03-memory-hierarchy-shadow.md)**

</div>
