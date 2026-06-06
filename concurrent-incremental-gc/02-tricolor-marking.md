# 삼색 표시 — 동시 표시의 불변식

---

## 🎯 핵심 질문

> **"GC가 그래프를 순회하는 동안 그래프가 *바뀌면* 어떻게 정확성을 보장하는가?"**
>
> STW를 없애려면 뮤테이터와 GC가 *동시에* 그래프를 만진다.
> 이 순간 GC가 "이미 다 봤다"고 판단한 노드에 *새로운 참조가 들어오면* 어떻게 될까?
> 그 새 참조는 영영 발견되지 못하고 *살아 있는 객체가 회수되는* 재앙이 일어난다.
>
> 삼색 표시는 이 문제를 *세 가지 색*과 *두 불변식*으로 푼다.
> JVM G1, ZGC, Go GC, ART CC — 이름은 다 다르지만 *모두 이 언어로 말한다*.

---

## 🔍 왜 이게 존재하는가

Dijkstra, Lamport, Steele이 1970년대에 만든 추상화다.
*동시 마킹*을 안전하게 만들기 위한 *최소 어휘*다.

세 가지 색:

```
WHITE: 아직 방문하지 않음 → 마킹 끝에 남으면 garbage
GREY:  방문했지만 자식들이 아직 모두 마킹되지 않음 → 작업 큐에 있음
BLACK: 자기와 모든 자식이 마킹 완료 → 더 이상 안 봐도 됨
```

초기 상태: 모든 객체 WHITE, 루트들이 GREY가 되어 큐에 들어감.
종료 조건: GREY가 하나도 없으면 마킹 완료. 남은 WHITE가 garbage.

이 어휘의 *위력*은, *어디까지가 안전한지를 정확히 정의*할 수 있다는 점이다.
"BLACK에서 WHITE로 가는 참조가 생기면 안 된다 — 단, GREY를 거치면 괜찮다." 이 한 문장이 동시 GC 전체를 떠받친다.

대조적으로:
- **ARC**는 그래프 순회 자체가 없다. 색칠할 필요 없음.
- **Rust**는 컴파일 타임에 수명이 정해져 *순회할 그래프가 존재하지 않는다*.

---

## 😱 잘못된 이해

### Before: "마킹은 그냥 DFS다. 순서대로 따라가면 끝"

처음 GC를 배운 사람의 흔한 오해:

```c
// "마킹은 그냥 DFS잖아"
void mark(Object* obj) {
    if (obj == NULL || obj->marked) return;
    obj->marked = true;
    for (Object* child : obj->refs) {
        mark(child);  // recurse
    }
}
```

이 코드는 *STW 환경*에서는 정확하다. 하지만 동시 환경에서는:

```
시점 t1: mark(A) 호출 → A.marked = true
시점 t2: 뮤테이터가 A.next = D (새 객체)
시점 t3: A의 자식들 순회 → 이미 D는 빠졌음
시점 t4: D는 WHITE로 남음 → 회수됨
시점 t5: A.next 역참조 → use-after-free
```

문제의 본질은 *"marked"가 boolean 한 개*라는 점이다. "방문했다"와 "자식들도 다 봤다"가 구분되지 않으니, 변화가 어디까지 따라잡혀야 하는지 알 수 없다.

또 다른 오해는 "write barrier만 잘 걸면 된다"는 생각이다. 하지만 *write barrier가 무엇을 해야 하는지*를 결정하는 것이 바로 삼색 불변식이다. 불변식 없이 배리어를 설계할 수는 없다.

---

## ✨ 올바른 이해와 패턴

### After: "삼색은 *작업 진행 상태*를 표현하는 언어다"

```
WHITE: 아직 보지 않음 (garbage 후보)
GREY:  보긴 했는데 자식들이 마킹 큐에 들어있음 (frontier)
BLACK: 자기와 모든 직계 자식이 마킹 완료 (안전)
```

마킹은 *GREY 집합을 비우는 작업*이다. 매 단계:

```
1) GREY에서 객체 하나 꺼냄 (X)
2) X의 모든 WHITE 자식을 GREY로 칠하고 큐에 넣음
3) X를 BLACK으로 칠함
```

종료: GREY가 빌 때. 남은 WHITE = garbage.

**핵심 불변식**: 동시 마킹이 안전하려면 *BLACK → WHITE 직접 참조가 생기면 안 된다*. 왜?

```
B(black) → W(white)

GC는 B를 더 이상 안 본다 (BLACK)
따라서 W는 마킹 큐에 들어갈 기회가 없음
→ W는 회수되지만 살아 있는 객체 → 메모리 안전성 붕괴
```

이를 방지하는 두 가지 *불변식*이 있다:

**강한 삼색 불변식 (Strong Tricolor Invariant)**:
> *어떤 BLACK 객체도 WHITE 객체를 직접 가리키지 않는다.*

가장 안전하지만 가장 엄격하다. 모든 write가 잠재적으로 WHITE를 GREY로 승격시켜야 한다.

**약한 삼색 불변식 (Weak Tricolor Invariant)**:
> *BLACK 객체가 WHITE 객체를 가리키더라도, 그 WHITE에 도달하는 GREY 경로가 *반드시 존재*한다.*

조금 더 관대하다. BLACK에서 WHITE로의 참조를 허용하되, *다른 GREY 경로로 발견될 수 있음*을 보장한다.

각 동시 GC는 *어느 불변식을 어떻게 지킬지*를 두고 다른 선택을 한다:

| GC | 사용 불변식 | 방법 |
|---|---|---|
| G1, Shenandoah | 강한(SATB 변형) | Snapshot at Beginning |
| Go GC | 강한(Dijkstra) | Incremental Update |
| ZGC | 강한(load barrier) | colored pointer |
| ART CC | 강한(Brooks) | read barrier |

---

## 🔬 내부 동작 원리

### 1. 삼색 표시 알고리즘 (의사 코드)

```
// Initialize
for each object o: color[o] = WHITE
for each root r: color[r] = GREY; enqueue(r)

// Main loop (runs concurrently with mutator)
while not empty(grey_queue):
    o = dequeue()
    for each ref r in o.refs:
        if color[r] == WHITE:
            color[r] = GREY
            enqueue(r)
    color[o] = BLACK

// Sweep
for each object o:
    if color[o] == WHITE: free(o)
```

이게 단순 STW 버전이다. 동시 환경에서는 write barrier가 추가된다 — 다음 챕터의 주제.

### 2. ASCII로 보는 색 변화

초기:
```
       [Root]
        |
        v
WHITE [A] -> WHITE [B] -> WHITE [C]
        |
        v
WHITE [D]

GREY queue: [Root]
```

루트 처리 후:
```
       BLACK [Root]
        |
        v
GREY  [A] -> WHITE [B] -> WHITE [C]
        |
        v
GREY  [D]

GREY queue: [A, D]
```

A 처리:
```
       BLACK [Root]
        |
        v
BLACK [A] -> GREY [B] -> WHITE [C]
        |
        v
GREY  [D]

GREY queue: [D, B]
```

B 처리:
```
... BLACK [B] -> GREY [C] ...
```

종료 후:
```
모든 살아있는 객체: BLACK
남은 WHITE: garbage → 회수
```

### 3. 동시 변이가 만드는 위험 시나리오

뮤테이터가 마킹 중에 참조를 옮기는 두 가지 패턴:

**시나리오 A**: BLACK이 WHITE를 새로 참조
```
초기: B(black)  W(white)  (둘 사이 참조 없음)
       G(grey) -> W       (G가 W에 도달 가능)

뮤테이터: B.field = W       (BLACK → WHITE 참조 생성)
뮤테이터: G.field = NULL    (GREY → WHITE 끊김)

결과: W는 GREY 경로가 끊겼고, BLACK에서만 가리킴
     → GC는 B를 다시 안 봄
     → W가 WHITE로 남음 → 회수 → use-after-free
```

이게 *missing reference*의 가장 순수한 형태다.

**시나리오 B**: 단순 BLACK→WHITE
```
초기: B(black)  W(white)
       어디서도 W를 GREY로 가리키지 않음

뮤테이터: B.field = W

결과: 위와 동일한 문제
```

해결책의 두 갈래:
- **SATB**: "스냅샷 시점에 살아 있었던 것"을 모두 GREY로 — *과거 참조를 보존*
- **Incremental Update**: "새로 쓰여진 참조"의 대상을 GREY로 — *새 참조를 추적*

두 방식 모두 *약하든 강하든 삼색 불변식*을 유지한다.

ARC와 Rust 비교:
- ARC: write에서 `release(old); retain(new)` — *카운터만* 갱신. 그래프 색칠 없음.
- Rust: `let x = obj.field = new` — *이동/대여 검사*는 컴파일 타임. 런타임 코드 0.

---

## 💻 실험으로 확인하기

### 실험 1: HotSpot에서 삼색 상태 관찰

HotSpot의 G1은 *마킹 비트맵*에 색 상태를 저장한다. JFR(Java Flight Recorder)로 마킹 단계 진행을 볼 수 있다:

```
$ java -XX:+UseG1GC -XX:+UnlockDiagnosticVMOptions \
       -XX:+PrintGCDetails -Xlog:gc+marking=trace App

[gc,marking] Concurrent Mark Cycle
[gc,marking]   Concurrent Clear Claimed Marks 0.012ms
[gc,marking]   Concurrent Scan Root Regions 4.5ms
[gc,marking]   Concurrent Mark 142.8ms
[gc,marking]     Mark From Roots: 142.6ms
[gc,marking]     Preclean: 0.2ms
[gc,marking]   Concurrent Mark Abort 0.0ms
[gc,marking]   Pause Remark 8.2ms              ← STW
[gc,marking]   Concurrent Sweep 12.3ms
[gc,marking]   Pause Cleanup 1.1ms             ← STW
```

- `Mark From Roots` = GREY 큐 처리
- `Preclean` = SATB 큐 정리
- `Pause Remark` = 최종 GREY→BLACK 변환 (STW로 정확성 마무리)

### 실험 2: Go GC의 삼색 진행 추적

```go
// GODEBUG=gctrace=2 ./prog
gc 1 @0.012s 0%: 0.024+0.85+0.013 ms clock, 0.097+0.038/0.82/0.41+0.054 ms cpu
// 0.024 = sweep termination STW
// 0.85  = concurrent mark/scan (삼색 진행)
// 0.013 = mark termination STW (drain final GREY)
```

Go의 GC는 `runtime/mgc.go`에 *명시적으로 삼색 단어*를 사용한다:

```go
// runtime/mbitmap.go (simplified)
// Mark stack contains GREY objects
// Scan a GREY object's children, GREYing any WHITE
func scanobject(b uintptr, gcw *gcWork) {
    for ... {
        obj := ...
        if marked(obj) { continue }      // already GREY/BLACK
        greyobject(obj, ...)             // WHITE -> GREY
    }
    // implicitly BLACK now
}
```

---

## 📊 측정

| GC | 마킹 시간 (1GB 힙) | STW 단계 | 비동시 작업 |
|---|---|---|---|
| Serial GC | ~800ms (전부 STW) | initial + sweep | 100% STW |
| G1 | ~150ms concurrent + 8ms STW | initial mark, remark, cleanup | 5% STW |
| ZGC | ~120ms concurrent + <1ms STW | initial mark, mark end | <1% STW |
| Go GC | ~80ms concurrent + <1ms STW | sweep term, mark term | <1% STW |
| ART CC | ~10ms concurrent + <2ms STW | flip, mark complete | ~5% STW |
| **ARC** | **N/A** | **없음** | **0%** |
| **Rust** | **N/A** | **없음** | **0%** |

마킹 *총 시간*은 STW GC가 가장 짧다(barrier 비용 없음). 하지만 *체감 STW*는 동시 GC가 압도적으로 짧다.

---

## 🤔 트레이드오프

**삼색이 얻는 것**:
- *동시성*: 마킹과 뮤테이션이 병렬
- *증명 가능성*: 두 불변식이 정확성을 *수학적으로* 보장
- *공통 어휘*: 모든 동시 GC가 같은 모델로 추론 가능

**삼색이 잃는 것**:
- *Write barrier 비용*: 매 참조 갱신마다 코드 추가 (5~15% throughput)
- *Floating garbage*: 마킹 중에 죽은 객체가 다음 사이클까지 살아남음
- *복잡도*: 디버깅, 정확성 증명, 튜닝 모두 어려움

**ARC와의 비교**:
- ARC는 마킹이 없으므로 floating garbage도 없다 — 단, *순환만 빼면*
- ARC의 retain/release 비용은 삼색 GC의 write barrier 비용과 *비슷한 자리*에 있다 — 매 참조 연산마다 코드 삽입

**Rust와의 비교**:
- Rust는 *컴파일러*가 삼색을 *정적으로* 수행한다고 볼 수도 있다 (수명 추적)
- 런타임 비용 0의 대가는 *프로그래머의 인지 부담*

> **선택 가이드**:
> - "마킹 정확성을 어떻게 증명하지?" → 삼색 + 불변식 (모든 동시 GC)
> - "마킹 자체를 없애려면?" → ARC (참조 카운팅)
> - "마킹과 런타임 정리 *둘 다* 없애려면?" → Rust (정적 수명)

---

## 📌 핵심 정리

1. **삼색은 추상 모델**: 모든 동시 GC가 공유하는 공통 어휘
2. **WHITE/GREY/BLACK**: 미방문/방문중/완료. GREY가 빌 때 종료
3. **강한 불변식**: BLACK→WHITE 참조 금지 (가장 엄격)
4. **약한 불변식**: BLACK→WHITE 허용하되 GREY 경로 보장
5. **변이가 위험**: BLACK→WHITE를 만들면 missing reference
6. **두 방어 전략**: SATB(과거 보존) vs Incremental Update(새 참조 추적)
7. **ARC/Rust는 다른 차원**: 그래프 순회 자체가 없어 삼색 불필요

---

## 🤔 생각해볼 문제

**Q1**: 강한 불변식과 약한 불변식 중, 약한 쪽이 *더 효율적*일 것 같은데 왜 모든 GC가 약한 쪽을 쓰지 않을까?

해설: 약한 불변식은 *덜 엄격해 보이지만 검증이 어렵다*. "GREY 경로가 *존재*한다"를 매 쓰기마다 보장하려면 그래프 구조를 알아야 한다 — 그래프를 안다는 건 곧 마킹과 동등한 작업이다. 그래서 실제 구현은 *강한 불변식의 변형* 또는 *약한 불변식을 강하게 강제하는 형태*로 떨어진다. 예컨대 SATB는 "스냅샷 시점에 살아 있었던 모든 참조"를 GREY로 만들기 때문에 *실질적으로 강한 불변식*에 가깝다. ZGC는 read barrier로 *로드되는 순간 GREY 보장*을 한다 — 이것도 강한 불변식. 약한 불변식의 진짜 활용은 *floating garbage를 더 허용하는 대가로 배리어를 단순화*하는 연구용 GC에서나 보인다. 산업용 GC는 정확성이 더 중요하므로 강한 쪽을 택한다.

**Q2**: 삼색 표시에서 *GREY를 큐에 두는 순서*가 GC 성능에 어떻게 영향을 주는가?

해설: 큰 영향을 준다. (1) **DFS 순서(stack)**: 캐시 지역성이 좋다. 부모를 보고 바로 자식으로 내려가므로 메모리 접근이 *깊은 좁은 패턴*. 하지만 큐 깊이가 *그래프 깊이*에 비례 — 깊은 트리에서 폭발. (2) **BFS 순서(queue)**: 캐시 지역성은 조금 떨어지지만 메모리 사용이 예측 가능. (3) **work-stealing 큐**: 여러 GC 스레드가 병렬로 GREY를 처리. Go GC가 이 방식. 스레드 간 부하 균형을 위해 한 스레드의 큐가 비면 다른 스레드의 큐에서 *훔쳐옴*. (4) **객체 크기 우선**: 큰 객체부터 처리하면 마킹 진척률이 좋아짐 — Shenandoah의 일부 변형. 또한 **prefetch**도 중요한데, GREY에서 객체를 꺼낼 때 *다음 N개를 미리 prefetch* 하면 cache miss를 크게 줄일 수 있다. 이 모든 디테일이 같은 삼색 알고리즘이지만 *처리량이 2배 차이*나는 이유다.

**Q3**: 만약 삼색 대신 *네 가지 색*을 쓰면 무슨 이점이 있을까?

해설: 실제로 일부 연구/산업 GC는 *네 색 이상*을 쓴다. 예시: (1) **Generational GC**: WHITE-young, GREY-young, BLACK-young, plus WHITE-old, GREY-old, BLACK-old — 세대 정보를 색으로 인코딩. JVM G1, ART의 generational 옵션이 비슷한 일을 한다. (2) **Incremental sweep**: BLACK 외에 SWEPT(이번 사이클에 회수 후보 확인 끝)를 추가해 *sweep도 동시*로. ZGC가 비슷. (3) **Logically deleted**: 큰 객체나 finalizer를 가진 객체를 위해 *PURPLE*(회수 보류)를 추가 — Java의 ReferenceQueue 처리. (4) **Color-coded pointer**: ZGC의 colored pointer는 64bit 포인터의 상위 비트로 marked0/marked1/remapped를 인코딩 — *세 가지 메타 상태*를 포인터 자체에 박는다. 본질적으로 ZGC는 *암묵적 사색 GC*다. 다만 *더 많은 색은 더 많은 불변식*을 의미하므로, 정확성 증명과 디버깅이 어려워진다. 그래서 산업 GC는 *삼색 골격을 유지하면서 메타데이터를 추가*하는 방향을 택한다.

---

<div align="center">

**[⬅️ 이전: STW 문제](./01-stw-problem.md)** | **[다음: 쓰기 배리어 ➡️](./03-write-barrier.md)**

</div>
