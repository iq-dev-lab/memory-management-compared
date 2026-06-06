# 비교 프레임 — 다섯 가지 평가 축으로 모든 모델을 줄세우기

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- 메모리 관리 모델을 비교할 때 *어떤 축*을 두어야 공정한가?
- 5축 (지연·처리량·메모리 오버헤드·결정성·복잡도)이 *서로 독립*인가, 트레이드오프인가?
- 같은 추적 GC라도 JVM G1과 Go GC를 *축별로* 갈라낼 수 있는가?
- 도메인이 주어졌을 때 어느 축을 우선해야 하고, 그것이 모델 선택을 어떻게 결정하는가?
- 이 5축이 후속 챕터에서 어떻게 *반복 사용*되는가?

---

## 🔍 왜 이게 존재하는가

비교를 정직하게 하려면 **고정된 평가 축**이 필요하다. 같은 모델을 한 글에서는 "빠르다"고 칭찬하고 다른 글에서는 "느리다"고 비난하는 일이 흔한데, 알고 보면 *다른 축*에서 본 것이다.

이 문서는 6개 런타임(JVM, V8, Go, ART, Swift ARC, Rust)을 **5개 축**으로 분해하는 *비교 프레임*을 정립한다. 이후 모든 챕터는 이 5축으로 모델을 평가한다.

```
       지연                  처리량
        ↑                       ↑
        │     ┌────┐            │
        │     │ZGC │  Go        │
        │     └────┘            │     ┌────┐
   짧음 │  Rust    Swift        │고처리│ G1 │
        │                       │량   └────┘
        │     C++                │
        │                       │
        └──────────────────►   └──────────►
          모델                    모델

       메모리 OH               결정성                  복잡도
        ↑                       ↑                       ↑
        │                       │                       │
   적음 │ Rust  C              결정적│Rust Swift     낮음 │ Go
        │                       │                       │  JVM
        │  Swift                │                       │   V8
        │   Go                  │                       │     ART
   많음 │   G1  V8 ART       비결정│Java Go V8 ART   높음 │  Swift
        │   ZGC                                          │   Rust
        └──────────►             └──────────►            └──────────►
```

---

## 😱 잘못된 이해

### Before: 흔한 오해 1 — "GC가 느리다"

```
❌ 잘못된 이해:
   "GC가 있으면 무조건 C++보다 느리다"

✅ 실제:
   GC는 *throughput* 축에서 C++과 비슷하거나 우월할 수도 있다
   (예: short-lived 객체 할당이 많은 워크로드)
   "느리다"는 보통 *지연(latency)* 축에서의 STW를 가리킴
   같은 GC라도 ZGC는 짧고 G1은 길다
   축을 명시하지 않은 비교는 무의미
```

### Before: 흔한 오해 2 — "결정성과 성능은 같이 간다"

```
❌ 잘못된 이해:
   "결정적 회수 = 빠른 회수"
   "ARC는 결정적이니 GC보다 빠르다"

✅ 실제:
   결정성과 성능은 *직교 축*이다
   ARC는 결정적이지만 멀티스레드에서 throughput이 떨어질 수 있음
   GC는 비결정적이지만 throughput이 매우 높을 수 있음
   "언제 회수되는지 안다"와 "얼마나 빨리 회수되는지"는 다른 질문
```

### Before: 흔한 오해 3 — "복잡도가 낮은 모델이 항상 우월"

```
❌ 잘못된 이해:
   "Go GC는 쉽고 Rust는 어려우니 Go가 낫다"

✅ 실제:
   복잡도는 *학습 비용*과 *유지보수 비용*에 영향
   그러나 메모리 / 지연 / 안전성을 절대 양보할 수 없는 도메인 (커널, 임베디드, 보안)에서는
   복잡도를 감수하고 Rust를 선택
   "어디서 누가 쓰는가"가 복잡도의 가치를 결정
```

---

## ✨ 올바른 이해와 패턴

### After: 5축의 정의

```
① 지연 (Latency)
   - STW pause max, p99 / p99.9 응답 지연
   - 사용자 인지 측면: 100ms 이상이면 체감
   - 실시간 시스템: 1ms 이하 필요

② 처리량 (Throughput)
   - 단위 시간당 처리 가능한 작업량
   - GC overhead %: 앱 CPU 대비 GC 스레드 CPU 비율
   - throughput = (1 - GC overhead) × peak performance

③ 메모리 오버헤드 (Memory Overhead)
   - heap headroom: 실 사용 대비 추가로 필요한 공간 (보통 50~100%)
   - per-object overhead: 객체 헤더, refcount 필드
   - 모바일·임베디드에서 결정적

④ 결정성 (Determinism)
   - 메모리가 *언제* 해제되는지 알 수 있는가
   - 파일 핸들·소켓·DB 커넥션 등 *resource* 관리에 영향
   - try-with-resources, RAII, ownership 같은 보완 메커니즘 필요성

⑤ 복잡도 (Complexity)
   - 학습 곡선 (배우는 데 걸리는 시간)
   - 런타임 복잡도 (디버깅, 프로파일링 어려움)
   - 컴파일 타임 복잡도 (빌드 시간, 에러 메시지)
   - 도구 체인 (sanitizer, profiler 필요 수준)
```

### After: 5축의 *상호 작용* — 독립이 아니다

```
                지연  처리량  메모리  결정성  복잡도
                ────  ─────  ─────  ─────  ─────
지연 ↓ 추구    ★      ↓     ↑      —      ↑
                       (read   (헤드룸  
                        barrier  더 필요)
                        오버헤드)

처리량 ↑ 추구  ↑      ★     ↑      ↓      —
                (STW          (큰 heap)
                 길어짐)

메모리 ↓ 추구  ↑      ↓     ★      ↑      ↑
                (자주 GC)

결정성 ↑ 추구  —      ↓     —      ★      ↑
                       (ARC          (사이클 관리,
                        ping-pong)    weak/unowned)

복잡도 ↓ 추구  ↑      ↓     ↑      ↓      ★
                (튜닝       (수동 풀  
                 옵션 적음)   불가)
```

축 사이에는 **트레이드오프**가 있다 — 한 축을 향상하면 다른 축이 희생된다. *모든 축에서 최고*인 모델은 존재할 수 없다.

### After: 6 × 5 표 템플릿

```
                지연 (max pause)  처리량(GC%)  메모리(OH)  결정성   복잡도
────────────────────────────────────────────────────────────────────────────
JVM G1          ~20ms             ~5~10%      ~50% extra   낮음     중간
JVM ZGC         <1ms              ~10~15%     ~30% extra   낮음     중간
JVM Parallel    ~100ms            ~3~5%       ~100% extra  낮음     낮음
V8 Orinoco      ~2~10ms           ~5%         ~50%         낮음     중간
Go GC           <1ms              ~25%        ~100%        낮음     매우 낮음
ART CC          ~4ms              ~10%        ~30%         낮음     낮음
Swift ARC       N/A (deinit spike)~10% atomic ~20% (header)높음     중간
Rust Box        N/A               <1%         ~0%          매우 높음 매우 높음
Rust Arc        N/A               ~5% atomic  ~10%         높음     높음
C malloc        N/A               <1%         ~0%          매우 높음 매우 높음+위험
```

(괄호 안 숫자는 가공된 참고 수치)

---

## 🔬 내부 동작 원리

### 1. 지연 축의 내부 분해

지연은 단일 숫자가 아니라 *분포*다:

```
   pause distribution (예시, JVM G1)
   
   p50:   ~2ms
   p90:   ~8ms
   p99:   ~18ms
   p99.9: ~45ms
   max:   ~120ms
   
   ZGC 같은 모델:
   p50:   <1ms
   p99:   <1ms
   max:   ~2ms (대부분 read barrier 비용)
```

지연 분포 형태가 다르므로 "평균"만 보면 오해. *tail latency* (p99/p99.9)가 진짜 중요.

### 2. 처리량 축의 내부 분해

```
처리량 = (앱 CPU 시간) / (전체 시간)
        = 1 - (GC CPU 시간 / 전체 시간) - (barrier 오버헤드)

JVM G1: GC overhead ~5~10% (워크로드별)
ZGC:    GC overhead 높음 (read barrier) but pause 짧음
Go:     GC overhead ~25% (concurrent로 펼쳐짐)
Swift:  "GC overhead 0"이지만 매 참조 대입 비용이 분산되어 잠재 비용

→ 처리량은 *총합*만 보면 안 됨, *어디에 분포*되는지가 더 중요
```

### 3. 메모리 오버헤드 축의 내부 분해

```
total memory = live data + headroom + per-object overhead + fragmentation

JVM:    live data + ~50~100% headroom + 16 bytes header (object) + 단편화
V8:     live data + ~50% headroom + ~24 bytes header + 단편화
Go:     live data + ~100% headroom + ~16 bytes + 적은 단편화
ART:    live data + ~30% headroom (모바일 최적) + ~12 bytes
Swift:  live data + 8 bytes per object (refcount + isa) + 거의 0 단편화
Rust:   live data + 0 headroom + ~0 bytes + allocator 단편화
```

ART가 모바일에 적합한 이유 중 하나: heap headroom을 30%로 압축한 수년의 튜닝.

### 4. 결정성 축의 내부 분해

```
결정성 = "메모리/리소스가 언제 회수되는지 정적 코드만 보고 안다"

GC:    결정성 0 (다음 GC 사이클 = 시점 미지정)
       → finalizer는 *언제 호출될지 모르므로* 리소스 관리에 부적합
       → try-with-resources / using으로 *명시적 close* 필요
       
ARC:   결정성 부분적 (refcount 0 시점 = 마지막 참조 사라질 때)
       → defer / autoreleasepool로 추가 제어
       → 사이클 leak 시에는 결정성도 무너짐
       
Rust:  결정성 완전 (스코프 끝 = 정적으로 알 수 있음)
       → 컴파일러가 drop 호출 위치를 알려줄 수 있음
       → 리소스 관리에 가장 친화적
```

### 5. 복잡도 축의 내부 분해

```
복잡도 = 학습 + 디버깅 + 도구 + 빌드

Go:     학습 매우 낮음 + 디버깅 낮음 + 도구 풍부(pprof) + 빌드 빠름
Java:   학습 낮음 + 디버깅 중간 + 도구 매우 풍부 + 빌드 중간
V8/JS:  학습 매우 낮음 + 디버깅 중간 + 도구 풍부 + 빌드 N/A
Swift:  학습 중간 (strong/weak/unowned) + 디버깅 중간 + 도구 풍부 + 빌드 중간
Rust:   학습 매우 높음 (borrow checker) + 디버깅 낮음 (RC/Arc 외) 
        + 도구 풍부 (cargo, miri) + 빌드 느림
```

---

## 💻 실험으로 확인하기

### 실험 1: 같은 워크로드를 5축으로 측정

```python
# 의사 코드: 1M 객체 트리, 100 cycles
workload = TreeWorkload(nodes=1_000_000, iters=100)

results = {}
for runtime in [JVM_G1, JVM_ZGC, Go, V8, Swift, Rust]:
    r = run(workload, runtime)
    results[runtime.name] = {
        "latency_p99":    r.gc_pause_p99,
        "throughput":     r.ops_per_sec,
        "memory_peak":    r.peak_rss,
        "determinism":    r.has_deterministic_finalization,
        "complexity":     r.lines_of_code + r.error_messages,
    }
```

### 실험 2: 같은 모델에서 축을 *튜닝*해보기

```
JVM 옵션 변경 시 축 이동:

  -Xmx (heap size 증가)
    → 지연 ↑ (drogon pause 길어짐)
    → 처리량 ↑ (GC 빈도 줄어듦)
    → 메모리 ↑↑
    
  -XX:+UseZGC vs -XX:+UseG1GC
    → 지연 ↓↓ (ZGC)
    → 처리량 ↓ (read barrier)
    → 메모리 ↑ (forwarding tables)
```

### 실험 3: 같은 도메인에 다른 축 우선

```
도메인: 게임 서버 (60 FPS, 1ms 이내 프레임)

  옵션 A: Java + G1 (낮은 학습 비용, throughput OK)
    → 지연: ❌ (10ms pause는 frame drop)
    
  옵션 B: Go (concurrent, sub-ms pause)
    → 지연: ✅, throughput: 약간 ↓
    
  옵션 C: Rust (run-time 0)
    → 지연: ✅✅, 복잡도: ❌

  도메인이 지연을 최우선 → B 또는 C가 유리
```

---

## 📊 측정

다음은 1M 객체 LinkedList workload의 5축 측정 결과 (참고 가공값):

```
모델          지연(p99)  처리량      메모리      결정성    복잡도
─────────────────────────────────────────────────────────────────
JVM G1        18 ms      850 K ops/s  1.8 GB     ❌        ★★
JVM ZGC       <1 ms      780 K ops/s  2.0 GB     ❌        ★★
JVM Parallel  120 ms     920 K ops/s  1.6 GB     ❌        ★
Go GC         0.8 ms     700 K ops/s  1.6 GB     ❌        ★
V8 Orinoco    8 ms       450 K ops/s  1.5 GB     ❌        ★★
ART CC        4 ms       550 K ops/s  1.0 GB     ❌        ★
Swift ARC     spike      650 K ops/s  1.2 GB     ✅        ★★★
Rust Box      <0.1 ms    980 K ops/s  1.0 GB     ✅✅      ★★★★★
C malloc      <0.1 ms    1000 K ops/s 0.9 GB     ✅✅      ★★★★★(위험)
```

```
도메인별 *우선* 축 추천

도메인                 우선 축                       모델 추천
─────────────────────────────────────────────────────────────
실시간 (게임, 트레이딩) ① 지연                       Go, Rust, ZGC
서버 throughput        ② 처리량                      Java Parallel, G1, Go
모바일 (배터리/RAM)     ③ 메모리                      ART, Swift
리소스 관리 (DB, 파일)   ④ 결정성                      Swift, Rust
빠른 개발 / 시작        ⑤ 복잡도 ↓                    Go, JS, Java
시스템 / 보안 중요      ② + ④ + 안전성               Rust
```

---

## 🤔 트레이드오프

```
지연 우선 (Latency-first)
  ✅ 사용자 체감 응답성
  ❌ throughput 희생, 메모리 더 필요
  → ZGC, Go, Rust 적합

처리량 우선 (Throughput-first)
  ✅ 단위 시간당 작업량
  ❌ 일시적 stall 허용 필요
  → Java Parallel/G1, V8 적합

메모리 우선 (Memory-first)
  ✅ 작은 RAM 환경에서 작동
  ❌ throughput 일부 희생
  → ART, Swift, Rust 적합

결정성 우선 (Determinism-first)
  ✅ 리소스 관리, 캐시 정책 명확
  ❌ 사이클 처리 인지 부담 또는 표현 제약
  → Swift, Rust 적합

복잡도 우선 (낮은 학습 비용)
  ✅ 빠른 시작, 인력 확보 쉬움
  ❌ 깊은 튜닝 어려움
  → Go, JS, Java 적합
```

---

## 📌 핵심 정리

```
5축 비교 프레임 (반복 사용):
  ① 지연 (max pause, p99 latency)
  ② 처리량 (throughput, GC overhead %)
  ③ 메모리 오버헤드 (heap headroom, per-object)
  ④ 결정성 (예측 가능 시점에 해제되나)
  ⑤ 복잡도 (학습 + 디버깅 + 빌드)

축은 서로 *독립이 아니다* — 한 축 향상 시 다른 축 희생.
"모든 축에서 최고"인 모델은 수학적으로 불가능.

도메인이 우선 축을 결정한다:
  - 게임/트레이딩 → 지연
  - 대용량 서버 → 처리량
  - 모바일 → 메모리
  - 리소스 관리 → 결정성
  - 빠른 개발 → 복잡도 ↓
  - 시스템/보안 → 처리량 + 결정성 + 안전성 (Rust)

이 프레임은 후속 챕터에서 반복됨:
  Ch2 (GC) → 추적 GC 내부에서 5축이 어떻게 갈리는가
  Ch3 (ARC) → ARC의 5축 분석
  Ch4 (Ownership) → Rust의 5축
  Ch5~ → 모델 간 직접 비교 (지연 / throughput / 결정성 / NUMA)
```

---

## 🤔 생각해볼 문제

**Q1.** "GC가 50ms pause를 만든다"와 "ARC가 매 참조마다 5ns 든다" 중 어느 것이 *더 큰 비용*인가? 워크로드별로 어떻게 계산해야 하는가?

**Q2.** 5축 중 *지연·처리량*은 보통 함께 측정되지만, *결정성·복잡도*는 정량화가 어렵다. 결정성과 복잡도를 어떻게 *공정하게 비교*할 수 있을까?

**Q3.** 만약 한 도메인이 *5축 모두를 동등하게 중요*하다고 주장한다면, 어떤 모델을 선택해야 하는가? 그리고 그런 도메인이 *실제로 존재*하는가?

> 💡 **해설**
>
> **Q1.** *어느 것이 더 큰지*는 두 가지 계산이 필요하다. **(a) 단위 환산**: GC pause 50ms = 5 × 10^7 ns. ARC inc/dec 5ns. 50ms 동안 ARC는 10^7 번까지 가능. 즉 *초당 1천만 회 이하의 참조 대입*만 있다면 ARC가 GC보다 *총 시간*에서 유리. **(b) 분포**: GC는 *한 번에 50ms를 떨궈* 사용자가 즉시 체감 (frame drop, request timeout). ARC는 *분산되어* 사용자가 잘 못 알아채지만 *총합*은 누적되면 처리량을 깎음. **(c) 워크로드 의존**: 함수형 코드(많은 참조 대입) → ARC 누적 비용 큼. UI 메인 스레드 단발 호출 → GC pause가 더 치명적. 결론: 두 비용은 *같은 차원*에서 비교할 수 없고, *지연 우선이면 GC pause가 더 비싸다고 봐야 하고, 처리량 우선이면 워크로드 의존*. 이 문서에서 "지연"과 "처리량"을 별도 축으로 둔 이유.
>
> **Q2.** **결정성 정량화**: ① 코드 단위에서 *static analysis로 free 시점을 알 수 있는 비율* (Rust 100%, Swift 95%, Java 0%), ② *리소스 누수 발생률* (오픈 파일 핸들 / 소켓이 GC를 기다리는 비율), ③ try-with-resources / using 같은 *보완 메커니즘이 코드의 몇 %를 차지하나*. **복잡도 정량화**: ① *해당 언어로 hello world에서 production까지 평균 학습 시간* (Go 1주, Rust 3개월), ② *Stack Overflow 질문 수 / 답변 시간*, ③ *컴파일 에러 메시지의 평균 줄 수*. ④ *팀에서 미들레벨 개발자가 시니어 코드를 리뷰하는 데 걸리는 시간*. 둘 다 완벽한 정량화는 불가능하지만 *근사 지표*를 합의하면 공정한 비교가 가능하다. 이 레포는 후속 챕터에서 모델별로 이런 근사 지표를 자주 사용한다.
>
> **Q3.** 5축 모두를 *동등하게* 우선하는 도메인은 **실제로는 거의 존재하지 않는다**. 모든 도메인은 *암묵적으로* 우선순위가 있다 (게임은 지연, 모바일은 메모리, 빅데이터는 처리량). 만약 진정으로 5축 동등이라면 *5축의 평균*이 가장 높은 모델을 선택하게 되는데, 그건 보통 "어디서나 80점"인 모델 — 즉 **Go**가 그런 위치다 (지연 OK, 처리량 OK, 메모리 OK, 결정성 평범, 복잡도 매우 낮음). 그래서 Go는 *general purpose backend*에서 인기다 — "어디든 무난"하기 때문. 그러나 진짜 한 축이라도 critical하면 (예: 보안 핵심 시스템 → 안전성·결정성) Go보다 Rust가 우월. **"진짜 평균을 원하는가, 진짜 하나의 축을 원하는가"를 도메인 책임자가 결정하는 것이 첫 번째 엔지니어링 의사 결정**. 5축 프레임의 진짜 가치는 이 *질문을 명시적으로* 묻게 만드는 것이다.

---

<div align="center">

**[⬅️ 이전: 세 가지 접근의 개요](./04-three-approaches.md)** | **[다음: 도달 가능성 ➡️](../tracing-gc-reachability/01-reachability.md)**

</div>
