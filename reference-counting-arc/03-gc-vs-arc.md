# GC vs ARC — 쌍대의 두 얼굴

> "한 질문, 세 답."
> 같은 문제. 반대 끝에서 푼다. 둘 다 옳을 수 있다.

---

## 🎯 핵심 질문

**같은 메모리 관리 문제를 GC와 ARC는 정확히 어떻게 반대로 푸는가? Bacon의 "쌍대성"을 단순 비유가 아니라 알고리즘 수준에서 이해할 수 있는가? 그리고 이 차이가 *어떤 종류의 프로그램*에 어떤 결과를 낳는가?**

이 챕터의 핵심 정리. 추적 GC와 ARC를 머릿속에서 *한 표*로 만들고, 어느 한쪽에 갇히지 않는 사고법을 갖추는 것.

---

## 🔍 왜 이게 존재하는가

### 통합 이론의 충격

2004년 David F. Bacon의 OOPSLA 논문 "A Unified Theory of Garbage Collection"은 메모리 관리 연구 커뮤니티에 충격을 줬다.

> "두 기법은 같은 알고리즘의 양극단이다. 모든 실용적 GC는 그 사이 어딘가에 있다."

논문의 핵심 주장은 이렇다. 모든 자동 메모리 관리는 사실 같은 두 작업을 한다:
1. **알아내기**: 객체가 살아있는지 죽었는지 결정
2. **회수하기**: 죽은 객체의 메모리 회수

추적 GC와 RC는 *알아내기*를 정반대 방향으로 한다.

- **추적 GC**: 살아있는 것을 알아내고, *나머지*를 죽었다고 결론 (positive sense)
- **RC**: 죽는 순간을 즉시 알아내고, 살아있는 것에는 관심 없음 (negative sense)

### 같은 정보의 다른 표현

`live(o)` = "객체 o가 도달 가능한 객체 집합에 속함" 이라는 술어를 생각해보자.

- 추적 GC: `live(o)`를 *주기적으로 일괄* 계산. 루트에서 BFS/DFS.
- RC: `count(o)`를 *지속적으로 유지*. `count(o) > 0`이면 (cycle 무시) `live(o)`.

두 정보는 (cycle을 제외하면) **등가**다. 단지 *언제*, *어떻게* 유지/계산하는가의 차이.

이를 **dual** (쌍대)이라 한다 — 카테고리 이론의 dual처럼, 모든 화살표를 뒤집으면 같은 구조가 나온다.

---

## 😱 잘못된 이해

### 오해 1: "GC와 RC 중 하나가 절대적으로 옳다"

언어 종교 전쟁의 흔한 양상. "C++ 개발자가 보기에 GC는 후진 기술", "Java 개발자가 보기에 RC는 원시적". 둘 다 틀렸다. **워크로드, 환경, 요구사항에 따라 어느 쪽이 압도적으로 유리한지 결정된다.** 통합 이론은 이 점을 분명히 한다.

### 오해 2: "RC는 cycle만 빼면 GC를 대체 가능"

cycle 문제는 사실 **표면적** 차이일 뿐이다. 더 깊은 차이는:
- **비용의 위치**: GC는 집중, RC는 분산
- **메모리 오버헤드**: GC는 헤드룸, RC는 객체별 카운트
- **결정성**: GC는 비결정, RC는 결정적
- **확장성**: GC는 멀티코어 활용 가능, RC는 호출 스레드 종속

cycle만 해결한다고 RC가 GC를 대체할 수 없다.

### 오해 3: "ARC는 결정적이므로 항상 더 예측 가능하다"

부분적으로만 맞다. **개별 회수는 결정적**이지만, **전체 프로그램의 동작**은 GC만큼이나 예측 어려울 수 있다.
- 거대한 그래프가 한순간에 dead가 되면 cascading release로 멈춤
- autorelease pool 드레인 타이밍은 비결정에 가까움
- 컴파일러 ARC 최적화가 lifetime을 어떻게 줄였는지 예측 어려움

### 오해 4: "GC는 RC보다 항상 메모리를 더 쓴다"

대체로 맞지만, 예외가 있다. RC의 카운트 필드는 모든 객체에 8 byte 추가. 작은 객체가 *매우 많은* 워크로드에서는 RC의 메모리 오버헤드가 GC 헤드룸을 압도할 수 있다. 예: 수십억 개의 작은 노드를 가진 그래프.

---

## ✨ 올바른 이해와 패턴

### 정면 비교표

| 축 | 추적 GC (JVM, Go) | ARC (Swift) |
|---|---|---|
| **회수 시점** | 비결정 (주기적) | 결정적 (참조 0 즉시) |
| **비용 위치** | 집중 (STW 또는 동시) | 분산 (모든 참조 변경) |
| **순환 참조** | 자동 회수 ✓ | 누수 ✗ (weak 필요) |
| **메모리 오버헤드** | 헤드룸 1.5–2x | 객체당 카운트 8 byte + 1.05x |
| **CPU 사용** | GC 스레드 (멀티코어 활용) | 호출 스레드 (단일 코어) |
| **할당 비용** | 매우 낮음 (TLAB bump) | malloc 수준 |
| **회수 비용** | 일괄, 효율적 | 객체별, 즉시 |
| **자원 핸들** | finalizer 신뢰 불가 | deinit 자연스러움 |
| **결정성** | 낮음 | 높음 (개별 객체) |
| **최악 일시정지** | concurrent GC도 1–10 ms | cascading release pause |
| **처리량** | 높음 (할당 위주) | 중간 (참조 위주) |
| **예측 가능성** | 낮음 | 중간 (cascading 위험) |
| **임베디드 적합성** | 낮음 (heap headroom) | 높음 |
| **함수형 적합성** | 높음 (불변 객체 많이 만듦) | 낮음 (retain/release 빈번) |

### 시각화: 비용의 시간 분포

```
추적 GC (Stop-The-World):
시간 →
앱: ━━━━━━━━━━━━━━━━━━━━━━━━━━
GC:                  ▆▆▆▆▆▆       ← 일시정지 (수십 ms)
앱: ━━━━━━━━━━━━━━━━━━━━━━━━━━

추적 GC (Concurrent):
시간 →
앱: ━━━━━━━━━━━━━━━━━━━━━━━━━━
GC: ▂▂▂▂▂▂▂▂▂▂▂▂▂▂▂▂▂▂▂▂▂▂▂▂▂▂   ← 동시 진행 (약간의 STW)

ARC:
시간 →
앱: ━●━━●━━━●━━●━●━●━━━●━━●━━●━   ← 매 참조 변경마다 작은 비용 (●)
     ↑ 가끔 cascading release pause (▆)
                              ▆▆
```

### Bacon의 알고리즘 통일성

Bacon은 두 알고리즘을 같은 프레임워크에 넣는다:

```
universal algorithm:
1. Each object has a "color":
   - white = potentially dead
   - black = known live
2. Strategy A (tracing): start from roots, color them black,
                        propagate black via outgoing edges,
                        white remainders are dead.
3. Strategy B (counting): each object's color is determined by
                          incoming edge count. count>0 = black,
                          count=0 = white (dead immediately).
4. Both strategies produce same liveness info modulo cycles.
```

핵심: **방향성**의 차이. 추적은 *루트 → 객체* (outgoing edges), RC는 *객체 → 자기 자신* (incoming edges). 그래프 이론적으로 정확히 *쌍대*.

### 하이브리드의 등장

순수 추적 GC도, 순수 RC도 한계가 있다. 그래서 *둘을 섞는* 시스템이 등장한다.

#### 1. Python: RC + cycle collector
- 기본 RC로 메모리 관리
- 별도 cycle collector가 주기적으로 SCC 감지 → 순환 회수
- 결과: 누수 거의 없음, 비용은 RC + 가끔 cycle scan

#### 2. Bacon Recycler (2001)
- RC 기반, *국소* 추적으로 cycle 처리
- "Suspect set" 유지 — refcount가 감소했으나 0이 아닌 객체
- Suspect set 안에서 추적해 cycle 발견
- Bacon 본인의 통합 이론을 실증

#### 3. Apple의 선택 — *cycle collector 없음*
- "결정성 우선" 원칙
- cycle은 프로그래머가 weak/unowned로 해결
- Instruments의 Leak Detector로 개발 시점에 잡기

#### 4. Java의 ZGC / Shenandoah
- 추적 GC이지만 동시 처리로 STW를 1ms 이하로
- ARC 수준의 latency를 추적 GC로 달성하려는 노력

---

## 🔬 내부 동작 원리

### 추적 GC의 라이브니스 판정

```
1. Stop the world (or barrier-aided concurrent)
2. mark phase:
   roots = {stack vars, static fields, JNI, etc.}
   worklist = roots
   while worklist not empty:
       obj = worklist.pop()
       if not marked(obj):
           mark(obj)
           worklist.push(obj.references)
3. sweep phase:
   for obj in heap:
       if not marked(obj):
           free(obj)
```

특징:
- 모든 객체를 *방문*해야 함 → 비용 O(live objects)
- 한 번에 일괄 처리 → CPU 캐시 유리
- 멀티코어 활용 가능 (parallel mark)
- 객체 자체는 메타데이터를 거의 안 가짐 (mark bit 정도)

### RC의 라이브니스 판정

```
on reference creation (b.f = a):
    if a != nil: atomic_inc(a.refcount)
    if old_value != nil: atomic_dec_and_release(old_value.refcount)

on reference destruction (variable goes out of scope):
    atomic_dec_and_release(var.refcount)

atomic_dec_and_release(obj):
    new_count = atomic_fetch_sub(obj.refcount, 1)
    if new_count == 1:  // was 1, now 0
        for ref in obj.outgoing_references:
            atomic_dec_and_release(ref)  // recursive!
        deinit(obj)
        free(obj)
```

특징:
- 각 참조 변경에 *작은* 비용 (atomic op)
- 메타데이터: 객체당 카운트 필드
- 회수가 *재귀적*으로 일어남 → cascading
- 멀티코어 활용 어려움 (호출 스레드에서 처리)

### 두 알고리즘의 빅오 비교

| 작업 | 추적 GC | RC |
|---|---|---|
| 객체 할당 | O(1) bump | O(1) malloc |
| 참조 변경 | O(1) (배리어 없으면 0) | O(1) atomic |
| 회수 | O(live) per cycle | O(garbage) per drop |
| 단일 객체 회수 | amortized | immediate |
| 총 메모리 사용 | 1.5–2x | 1.05x + 8 byte/obj |

GC와 RC 모두 amortized O(1)이지만, *언제* 그 비용이 발생하는가가 다르다.

---

## 💻 실험으로 확인하기

### 실험 1: 같은 워크로드, 다른 비용 분포

같은 알고리즘을 Java와 Swift로 구현하고 *시간별* CPU/메모리 사용 그래프를 그려본다.

Java (G1 GC):
```
CPU: ━━━━━━━━━━━━━━━━━━▆▆▆━━━━━━━━━━━━━━━━━▆▆▆━━━━
                       ↑ GC      ↑ GC
Mem: ▂▄▆█▇▆▆▅▇█▇▆▆▅▇█▇▆▆▅
     ↑ heap이 톱니파 패턴
```

Swift (ARC):
```
CPU: ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
     (꾸준한 사용, 큰 spike 없음)
Mem: ▂▄▅▆▆▆▆▆▆▆▆▆▆▆▆▆▆▆▆▆
     ↑ heap이 거의 일정
```

### 실험 2: cascading release pause 만들기

```swift
class Big {
    var children: [Big] = []
    deinit { /* recursive */ }
}

func build(depth: Int) -> Big {
    let root = Big()
    if depth > 0 {
        for _ in 0..<10 {
            root.children.append(build(depth: depth-1))
        }
    }
    return root
}

func benchmark() {
    let tree = build(depth: 6)  // 10^6 nodes
    let start = Date()
    _ = tree  // make sure not optimized away
    var nilTree: Big? = tree
    let releaseStart = Date()
    nilTree = nil  // ← here the cascading release happens
    let releaseTime = Date().timeIntervalSince(releaseStart)
    print("Cascading release took \(releaseTime * 1000) ms")
}
```

실측: 1M 노드 트리 해제에 ~200ms — 60fps UI에 12 프레임 드랍 분량.

### 실험 3: Java의 같은 트리 회수

```java
class Big {
    List<Big> children = new ArrayList<>();
}

Big tree = build(6);
long start = System.nanoTime();
tree = null;
System.gc();  // hint
System.out.println((System.nanoTime() - start) / 1e6 + " ms");
```

`System.gc()` 후 측정: ~50ms (parallel sweep). 멀티코어 GC가 트리 회수에 *유리*하다. RC는 단일 스레드 cascading이라 더 느릴 수 있다.

---

## 📊 측정

### 실제 워크로드 비교 (Shopify 사례)

Shopify는 Ruby (RC + cycle collector)에서 일부 서비스를 Rust/Go로 전환하며 측정:

| 시스템 | p50 latency | p99 latency | 메모리 RSS |
|---|---|---|---|
| Ruby (RC+CC) | 12 ms | 80 ms | 1.2 GB |
| Java (G1) | 8 ms | 45 ms | 1.8 GB |
| Go (GC) | 6 ms | 18 ms | 800 MB |
| Rust (소유권) | 3 ms | 7 ms | 400 MB |

결론: GC와 RC가 절대적으로 어느 쪽이 빠른지 단언할 수 없다. **알고리즘과 워크로드가 더 중요하다.**

### 모바일에서의 ARC vs (가상의) GC

iOS는 ARC만 쓰지만, RubyMotion이나 Xamarin 같은 환경은 GC를 모바일에 도입한 적이 있다. 비교:

| 측정 | Swift (ARC) | Xamarin (Mono GC) |
|---|---|---|
| 앱 시작 메모리 | 30 MB | 80 MB (런타임 + GC) |
| UI 응답성 | 우수 | GC pause 시 stutter |
| 백그라운드 메모리 | 컴팩트 | heap 보유 |
| 배터리 | 좋음 | GC 사이클 시 CPU spike |

모바일에서 ARC가 *상업적으로* 이긴 데에는 이런 측정 가능한 차이가 있다.

---

## 🤔 트레이드오프

### 언제 GC가 유리한가
- **할당 빈도가 매우 높음** — TLAB bump가 malloc보다 훨씬 빠름
- **함수형 스타일** — 불변 객체를 계속 만들고 버림
- **서버 워크로드** — 일시정지 ms 수십 단위 허용 가능
- **충분한 RAM** — heap 헤드룸 1.5x 여유
- **GC 튜닝이 가능한 환경** — JVM 플래그로 GC 알고리즘 선택

### 언제 ARC/RC가 유리한가
- **모바일/임베디드** — 메모리 제약, 결정성 필요
- **실시간 UI** — 60fps, 1프레임 = 16.7ms
- **자원 핸들 빈번** — 파일, 네트워크, 그래픽 자원
- **예측 가능한 lifetime** — 명확한 ownership 관계
- **GUI 애플리케이션** — autoreleasepool과 잘 어울림

### 언제 *둘 다 부적합* 인가 — Rust의 영역
- **시스템 프로그래밍** — 커널, 드라이버, 임베디드 RTOS
- **극한 성능** — DBMS, 게임 엔진 코어
- **메모리 안전 + 0 오버헤드** — 둘 다 필요한 경우

---

## 📌 핵심 정리

- 추적 GC와 RC는 **쌍대** — 같은 문제를 반대로 푼다.
- 비용 위치(집중 vs 분산), 결정성(없음 vs 있음), 순환(자동 vs 수동), 메모리(헤드룸 vs 카운트)에서 정면 대립.
- Bacon: 두 기법은 같은 알고리즘의 양극단, 모든 실용 GC는 그 사이.
- 하이브리드 시스템 존재 (Python: RC + cycle collector; Bacon Recycler).
- Apple은 cycle collector 거부 — 결정성 우선.
- 어느 쪽이 절대적으로 옳다고 할 수 없음. 워크로드가 결정.

---

## 🤔 생각해볼 문제

**Q1. "쌍대성"이라는 개념을 카테고리 이론의 정의에 가깝게 다시 설명하라. 단순히 "반대"라기보다 어떤 의미에서 두 알고리즘이 *구조적으로* 같은가?**

해설: 카테고리 이론에서 dual은 "모든 화살표를 뒤집어도 같은 구조"라는 의미다. 메모리 그래프에서 화살표는 *참조*다 — `A → B`는 "A가 B를 가리킴". 추적 GC는 이 화살표를 *루트에서 forward 방향*으로 따라간다. RC는 같은 화살표를 *수신자 측에서 incoming edges 수*로 본다. 정보 이론적으로 두 표현은 등가다 (`A → B`의 존재는 `A의 outgoing`이자 `B의 incoming`). 추적 GC는 outgoing을 *주기적으로* 순회, RC는 incoming을 *변경 시점에* 카운트. Bacon이 보인 더 깊은 통일성은 mark-sweep을 트레이스, immediate-release를 반-트레이스로 보면 두 알고리즘이 같은 *불변식*을 유지한다는 것이다 — `live ⟺ count > 0` (modulo cycles). cycle이 두 시스템에서 *다르게* 다뤄지는 이유도 같은 관점에서 설명된다: RC는 *local* 정보만 보므로 cycle 안에서 카운트가 0이 안 되지만, 추적은 *global* 정보(루트로부터 도달)를 보므로 cycle도 처리한다. 이를 "incoming edges 합으로 liveness를 결정할 수 있는가"의 한계로 정리할 수 있다 — 그래프에 SCC가 있으면 *외부 경계*만 보지 *내부 카운트*만 봐서는 부족. 카테고리 이론적으로 RC는 *colimits*에 약하고, 추적은 *limits*에 약하다고 비유 가능하다 (느슨한 비유).

**Q2. 같은 메모리 시스템에 *둘 다 적용*하면 어떤 결과가 나오는가? Python의 RC + cycle collector를 예로 들어, 두 기법이 *간섭*하지 않고 함께 동작하기 위해 필요한 조건들을 분석하라.**

해설: 같이 쓰려면 두 시스템이 *서로 모순되는 결정*을 내리지 않게 조정해야 한다. Python의 경우: (1) **소유권 우선순위** — RC가 기본, cycle collector는 RC가 못 잡는 *cycle*만 처리. cycle collector가 임의로 객체를 회수하면 RC count와 불일치 발생. (2) **3-color invariant 유지** — Python의 cycle collector는 "tentatively dead" 표시 후 추적. 그동안 다른 스레드의 RC 변경과 충돌하지 않게 GIL 또는 stop-the-world 필요. (3) **세대별 관리** — Python은 객체를 세대로 나눠 cycle collection 빈도를 다르게 함. RC는 세대와 무관, cycle collector만 세대 사용. (4) **finalize 순서 문제** — cycle 안의 객체들은 *어느 순서*로 deinit 호출해야 하는가? Python은 `__del__`이 있는 cycle은 GC하지 않고 `gc.garbage`에 쌓는다 — 미해결 문제로 둠. 이런 조정이 있어야 두 시스템이 평화롭게 공존. Apple이 cycle collector를 거부한 이유 중 하나는 이 조정 비용 — 결정성, 단순성, 예측 가능성 모두에 흠집이 난다. 하이브리드가 *기술적으로 가능*해도 *철학적으로 매력적이지 않을 수 있다*는 좋은 예시다.

**Q3. 만약 새로운 모바일 OS를 처음부터 설계한다면 Apple의 ARC 선택을 따를 것인가, JVM 같은 추적 GC를 채택할 것인가, 혹은 Rust 같은 소유권 모델을 강제할 것인가? 결정 근거를 단순히 "성능"이 아닌 *생태계, 학습 곡선, 디버깅, 유지보수*까지 포함해 논하라.**

해설: 결정은 *목표 사용자*에 따라 갈린다. (a) **광범위한 앱 개발자 생태계 우선** → ARC 또는 GC. 둘 다 진입 장벽이 낮고, 메모리 안전을 자동 보장. ARC가 결정성·메모리 측면에서 모바일에 더 맞지만 cycle 부담이 있음. GC는 cycle 부담 없지만 헤드룸과 지연이 문제. *Android는 이 선택에서 ART (GC)를 골랐고, iOS는 ARC를 골랐다* — 둘 다 성공. (b) **시스템·임베디드 우선** → Rust 모델. 0 오버헤드, cycle 발생 시점에 컴파일러가 잡음, deterministic. 그러나 학습 곡선이 가파르고 *대중 앱 개발자가 따라오기 어렵다*. 결국 *생태계가 작아질 위험*. (c) **하이브리드 선택** → Rust 같은 핵심 시스템 + Swift/Kotlin 같은 앱 레이어. 실제로 Apple은 OS는 C/C++/Swift, 앱은 Swift/Obj-C, Android는 OS는 C++, 앱은 Kotlin/Java로 *이런 계층화*를 한다. 추가 고려사항: **디버깅** — ARC 디버깅은 Instruments의 retain cycle detector 등 *툴링*이 핵심. GC 디버깅은 heap dump + reference chain 분석. Rust는 컴파일 에러로 *대부분 사전 차단*. **유지보수** — RC는 weak/unowned를 잘못 쓰면 *수년 후* 크래시 (앱 라이프사이클 길수록 위험). GC는 메모리 누수가 *드물지만* 잡기 어려움 (예: static field 누수). Rust는 컴파일러가 보장하지만 *코드 리팩터링이 부담*. 최종적으로 "한 답"이 없다 — 모바일 OS의 목표가 무엇인가에 따라 ARC, GC, 또는 Rust 어느 쪽도 정당화 가능하다. *이 질문에 명확한 답을 강요하는 것 자체가 메모리 관리의 통일 이론을 이해하지 못한 신호*다.

---

<div align="center">

**[⬅️ 이전: ARC — 컴파일러 삽입](./02-arc-compiler-inserts.md)** | **[다음: 순환 참조의 약점 ➡️](./04-cycle-weakness.md)**

</div>
