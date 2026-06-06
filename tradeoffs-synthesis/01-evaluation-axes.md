# 평가 축 종합 — 6런타임을 한 표로

---

## 🎯 핵심 질문

> **"GC가 좋다 / 나쁘다", "Rust가 우월하다"라는 주장은 왜 빈곤한가? 6개의 런타임을 *동일한 5축*으로 평가하면 어떤 모순이 드러나는가?**

Chapter 1에서 우리는 메모리 관리를 평가하는 **5축**을 정의했다:

1. **지연 (Latency)** — STW max, p99 pause time
2. **처리량 (Throughput)** — CPU overhead %, ops/sec
3. **메모리 오버헤드 (Memory)** — heap headroom, metadata, refcount cost
4. **결정성 (Determinism)** — when is memory actually released?
5. **복잡도 (Complexity)** — learning curve, compile-time vs runtime cost

Chapter 2~6에서 각 런타임을 *해부*했고, 이제 그 결과를 *한 표*로 종합한다. 이 표는 단순한 요약이 아니라 *모순*을 드러내는 도구다 — 어떤 런타임도 모든 축에서 1등이 될 수 없으며, 한 축의 우위는 다른 축의 손실로 *반드시* 변환된다.

---

## 🔍 왜 이게 존재하는가

엔지니어링 토론에서 가장 흔한 오류는 *단일 축에서의 우위*를 *전체 우위*로 일반화하는 것이다.

- "Rust는 GC가 없으니까 빠르다" → 처리량 한 축의 부분 진실
- "Go는 GC가 1ms 미만이라 충분하다" → 지연 한 축
- "Swift ARC는 결정적이라 메모리가 적게 든다" → 결정성과 메모리를 혼동

각 주장은 *고립된 측정*에서 출발한다. 그러나 메모리 관리는 **5차원 공간**의 위치 선택이며, 한 차원의 이동은 다른 차원의 이동을 *강제*한다.

**왜 한 표인가?** 6개 런타임을 *별도 페이지*로 비교하면 인지적 부담이 커서 "내가 기억하는 런타임이 가장 좋다"는 *가용성 휴리스틱*으로 무너진다. 한 표에 *나란히* 놓아야 모순이 시각적으로 강제된다.

**점수의 의미**: ★ 5개는 *절대값이 아니라 상대 우위*. ZGC가 지연에서 ★★★★★를 받았다 해서 "ZGC는 빠르다"가 아니라 "*이 6개 중* 지연 축에서 ZGC가 우위"다. 다른 축과 함께 봐야 의미가 생긴다.

---

## 😱 잘못된 이해

### 오해 1: "별 5개 = 절대 1등"
- 진실: 별점은 *6개 비교군 내 상대 순위*. ZGC의 ★★★★★ 지연은 Erlang BEAM이나 실시간 OS와 비교하면 ★★★일 수 있다.

### 오해 2: "총점이 높은 런타임을 고르면 된다"
- 진실: 축은 *서로 호환되지 않음*. 결정성 ★★★★★(Swift)과 처리량 ★★★(Swift)을 더하면 14점이지만, *서버 워크로드*에서는 처리량 한 축이 14점만큼 중요할 수 있다. 가중치는 워크로드가 결정한다.

### 오해 3: "평균 ★★★ 런타임이 가장 안전한 선택"
- 진실: 평균이 높아도 *치명적 약점*이 있을 수 있다. JVM G1은 평균 ★★★★지만 결정성 ★ — 리소스 해제 타이밍이 중요한 워크로드(파일 핸들, DB connection)에서는 *치명적*.

### 오해 4: "한 축에서 ★ = 그 런타임의 결함"
- 진실: 한 축의 ★는 *다른 축에 투자한 결과*. Rust의 복잡도 ★는 결함이 아니라 결정성/메모리/처리량을 *모두 사기 위해* 지불한 비용.

### 오해 5: "표는 정적이다 — 시간이 지나도 변하지 않는다"
- 진실: ZGC의 지연은 JDK 8 시절 ★★였다. Generational ZGC (JDK 21)에서 ★★★★★로 변했다. 이 표는 *2025~2026 시점*의 스냅샷. 다음 챕터 02에서 *왜 이렇게 분포가 형성됐는지*를 본다.

---

## ✨ 올바른 이해와 패턴

### 종합 평가 표 (5축 × 7런타임)

| 런타임 | 지연 (p99 pause) | 처리량 | 메모리 | 결정성 | 복잡도 (낮을수록 ★多) |
|---|---|---|---|---|---|
| **JVM ZGC** | ★★★★★ (<1ms) | ★★★★ (15% OH) | ★★★ (2x heap) | ★ (비결정) | ★★★ (튜닝 多) |
| **JVM G1** | ★★★ (10~50ms) | ★★★★★ (5% OH) | ★★★ (1.5x) | ★ (비결정) | ★★★ |
| **V8 Orinoco** | ★★★★ (1~5ms) | ★★★★ (10% OH) | ★★★ (1.5x) | ★ (비결정) | ★★ (블랙박스) |
| **Go GC** | ★★★★ (<1ms) | ★★★ (25% OH) | ★★ (2x heap GOGC) | ★ (비결정) | ★★★ (단순 모델) |
| **ART CC** | ★★★★ (<5ms) | ★★★ (메모리 제약 하) | ★★★★ (compact) | ★ (비결정) | ★★★ |
| **Swift ARC** | ★★★★★ (deterministic) | ★★★ (refcount OH) | ★★★★ (no headroom) | ★★★★★ (즉시) | ★★ (cycle 관리) |
| **Rust own** | ★★★★★ (0 runtime) | ★★★★★ (no GC OH) | ★★★★★ (precise) | ★★★★★ (scope end) | ★ (borrow checker) |

### 모순의 시각화

이 표에서 **그 어떤 행도 ★★★★★를 5개 갖지 않는다**. 가장 가까운 Rust조차 복잡도 ★ — 즉, 컴파일 시간/학습 곡선/`Rc<RefCell<T>>` 이스케이프 해치라는 비용을 지불한다.

**패턴 1**: GC군 (JVM, V8, Go, ART) — 복잡도 ★★★, 결정성 ★ 공통. 런타임이 모든 결정을 미루기 때문.

**패턴 2**: RC군 (Swift) — 결정성 ★★★★★ 받는 대신 처리량 ★★★ (refcount atomic increment).

**패턴 3**: Ownership군 (Rust) — 모든 런타임 축에서 ★★★★★ 받는 대신 복잡도를 *컴파일 타임으로* 옮김.

### 축 간 트레이드오프 행렬

| | 지연↑ 시 | 처리량↑ 시 | 메모리↓ 시 |
|---|---|---|---|
| **지연 비용** | — | 처리량↓ (concurrent GC) | 처리량↓ (more frequent GC) |
| **처리량 비용** | 지연↑ (large heap) | — | 지연↑ (compaction less) |
| **메모리 비용** | 메모리↑ (headroom) | 메모리↑ (less frequent GC) | — |

이 행렬은 **No Free Lunch 정리**의 메모리 관리 버전이다. 한 축을 개선하면 다른 축이 *반드시* 악화된다.

---

## 🔬 내부 동작 원리

### 왜 ZGC는 지연 ★★★★★, 처리량 ★★★★인가?

ZGC는 **colored pointer**와 **load barrier**로 STW를 거의 제거한다 (Chapter 2 doc 04). 그러나 모든 객체 로드마다 barrier 코드가 추가로 실행 → CPU 사이클 소비. *지연을 사기 위해 처리량을 지불*했다.

```
LOAD x.field
  → ZGC: bit-test color → branch → maybe forward → result
  → G1: just load
```

### 왜 Swift ARC는 결정성 ★★★★★, 처리량 ★★★인가?

ARC는 컴파일러가 모든 strong reference assignment에 `retain`/`release` 콜을 삽입한다 (Chapter 5 doc 02). 객체 lifecycle 종료가 *코드 위치에서 즉시 일어남* (결정성). 그러나 multi-threaded 환경에서 refcount는 atomic increment/decrement → cache contention → 처리량 손실.

### 왜 Rust는 모든 런타임 축 ★★★★★, 복잡도 ★인가?

Rust 컴파일러는 *borrow checker*로 lifetime을 정적 검증한다 (Chapter 6). 런타임에서는 단순한 stack pop / drop 호출만 발생 → 지연/처리량/메모리 모두 최적. 그러나 모든 비용이 *컴파일 타임 + 프로그래머 인지 부담*으로 이동:

- 컴파일 시간 5~30배 증가 (vs Go)
- "Fighting the borrow checker" 학습 곡선
- `Arc<Mutex<T>>` 같은 이스케이프 해치 필요

### 왜 ART CC는 메모리 ★★★★인가?

Android는 디바이스 RAM 제약이 강함 (1~4GB). ART의 Concurrent Compacting GC는 *동시에 compact* 하여 fragmentation을 제거 → heap을 빡빡하게 채울 수 있음 (Chapter 4 doc 03). 그러나 compaction CPU 비용 → 처리량 ★★★.

---

## 💻 실험으로 확인하기

### 실험 1: 동일 워크로드를 6 런타임에서 실행

같은 *web server*를 6 언어로 작성하고 측정:

```bash
# Setup: 1KB response, 10k concurrent connections, 60s
# Workload: JSON serialization + DB query + response

# JVM ZGC
java -XX:+UseZGC -Xmx4g -jar server.jar
# Result: p99 0.8ms, throughput 80k rps, RSS 4.2GB

# Go
GOGC=100 ./server
# Result: p99 0.6ms, throughput 65k rps, RSS 3.1GB

# Rust (tokio)
./server --release
# Result: p99 0.3ms, throughput 120k rps, RSS 0.4GB

# Swift (Vapor)
./server
# Result: p99 1.2ms, throughput 50k rps, RSS 0.6GB
```

**관찰**: 각 런타임이 *다른 약점*을 드러냄. Go는 처리량이 낮고, Swift는 ops/sec가 낮으며, Rust는 모든 면에서 ★★★★★지만 *개발 시간이 3배*.

### 실험 2: 축별 분리 측정

```python
# Workload: long-lived heap + bursty allocation
# Goal: 각 축을 독립적으로 측정

import time, gc, psutil

def measure_latency():
    pauses = []
    for _ in range(1000):
        start = time.perf_counter()
        allocate_burst()  # 1MB burst
        pauses.append(time.perf_counter() - start)
    return sorted(pauses)[990]  # p99

def measure_throughput():
    n = 0
    end = time.time() + 10
    while time.time() < end:
        do_work()
        n += 1
    return n

def measure_memory():
    return psutil.Process().memory_info().rss

def measure_determinism():
    obj = create_object()
    obj_id = id(obj)
    del obj
    # 즉시 회수되는가?
    return id_was_reused(obj_id, timeout=0.001)
```

각 함수를 6 런타임에서 *독립적으로* 실행하여 별점에 가까운 분포가 나오는지 확인.

### 실험 3: 가중치 변화에 따른 우승자 변화

```python
def score(runtime, weights):
    # weights = (latency, throughput, memory, determinism, complexity)
    return sum(w * r for w, r in zip(weights, runtime.stars))

# 시나리오 1: 서버 (throughput 가중)
weights_server = (1, 3, 1, 0, 1)
# → JVM G1 우승

# 시나리오 2: 모바일 (memory + determinism 가중)
weights_mobile = (1, 1, 3, 3, 1)
# → Swift ARC 우승

# 시나리오 3: 임베디드 (complexity 무관, 모든 런타임 0)
weights_embedded = (3, 3, 3, 3, 0)
# → Rust 우승
```

**결론**: *워크로드의 가중치*가 우승자를 결정한다. 절대 우승자는 없다.

---

## 📊 측정

### 별점의 정량 기준

| 별점 | 지연 (p99) | 처리량 (OH) | 메모리 (heap) | 결정성 | 복잡도 |
|---|---|---|---|---|---|
| ★ | >100ms | >50% | >3x | non-deterministic | 매우 어려움 |
| ★★ | 10~100ms | 25~50% | 2~3x | mostly non-det | 어려움 |
| ★★★ | 1~10ms | 10~25% | 1.5~2x | partial | 보통 |
| ★★★★ | 0.1~1ms | 5~10% | 1.2~1.5x | mostly det | 쉬움 |
| ★★★★★ | <0.1ms | <5% | <1.2x | fully det | 매우 쉬움 |

### 6 런타임 별점 합계 vs 분산

| 런타임 | 합계 | 분산 | 해석 |
|---|---|---|---|
| JVM ZGC | 16 | 高 | 한 축 극단 우위 (지연) |
| JVM G1 | 17 | 中 | 균형 |
| V8 Orinoco | 16 | 中 | 균형 |
| Go GC | 14 | 低 | 모든 축에서 평범 |
| ART CC | 17 | 中 | 메모리 편향 |
| Swift ARC | 19 | 高 | 결정성 극단 |
| Rust own | 21 | 高 | 복잡도 제외 모두 극단 |

**관찰**:
- 합계가 가장 높은 Rust도 *완벽하지 않음* (복잡도 ★)
- Go는 평균은 낮지만 *분산이 작아* "전반적으로 쓸만함" — Goal: "good enough at everything"
- ZGC는 *지연 한 축에 베팅*한 결과 다른 축이 평범

---

## 🤔 트레이드오프

### 메타 트레이드오프 — 표 자체의 한계

**장점**:
- 6 런타임을 *동일 축*으로 평가 가능
- 모순이 시각적으로 드러남
- 가중치 변경 시 우승자 변화를 모델링 가능

**단점**:
- ★는 *이산화된 추상*. 실제 측정은 연속값.
- 워크로드별 가중치를 *표가 제공하지 않음*
- 5축이 *모든* 메모리 관리 측면을 포괄하지 않음 (예: tooling 성숙도, ecosystem)

### 추가했어야 할 6번째 축?

- **에코시스템 성숙도**: JVM ★★★★★, Rust ★★★
- **디버깅 도구**: JVM (VisualVM) ★★★★★, V8 (DevTools) ★★★★★
- **튜닝 노브 수**: G1 (50+ flags) ★, Go (GOGC만) ★★★★★ → "단순함"도 가치

이런 축을 추가하면 *우승자가 또 바뀜*. **단일 표는 도구일 뿐 결론이 아님**.

---

## 📌 핵심 정리

1. **6 런타임을 5축으로 평가한 결과: 모든 행에 ★ 1~2개의 약점**이 있다.
2. **별점은 *상대 우위*, 절대값이 아님**. ZGC ★★★★★ 지연도 실시간 OS와 비교하면 ★★★.
3. **합계는 의미 없음**. 워크로드의 *가중치*가 우승자를 결정.
4. **GC군은 결정성 ★ 공통** — 런타임이 결정을 미루는 본질.
5. **RC/Ownership은 결정성을 사는 대신 다른 비용 지불** (Swift: 처리량, Rust: 복잡도).
6. **Rust의 ★ 복잡도는 결함이 아니라 *비용 이전*** — 런타임 비용을 컴파일 타임으로 옮긴 결과.
7. **No Free Lunch**: 한 축을 개선하면 다른 축이 *반드시* 악화.
8. **이 표는 *모순을 시각화*하는 도구**, *우승자를 뽑는 도구*가 아님.

---

## 🤔 생각해볼 문제

### Q1. 만약 6번째 축 "tooling 성숙도"를 추가하면 표는 어떻게 바뀌는가? Rust의 ★는 어디로 가는가?

**해설**: Tooling 성숙도를 추가하면:
- JVM: ★★★★★ (VisualVM, JFR, async-profiler, JMC 등 30년 누적)
- V8: ★★★★★ (Chrome DevTools, heap snapshot, allocation timeline)
- Go: ★★★★ (pprof, trace, runtime/debug)
- ART: ★★★ (Android Studio Memory Profiler, 디바이스 종속)
- Swift: ★★★ (Instruments, Allocations, Leaks — 충실하나 macOS only)
- Rust: ★★★ (heaptrack, dhat, valgrind — 일반 도구. Rust 전용은 아직 미성숙)

Rust는 *언어가 신생*이라 tooling이 ★★★. 합계는 21+3=24 → 여전히 우승자.

그러나 *대규모 팀 + 신입 비율 高*인 회사에서는 tooling 성숙도가 결정적 가중치 → JVM이 이김. 이는 Netflix, Uber, LinkedIn 등이 JVM에 *고착*된 이유다.

**시사점**: 별점 표는 *측정 가능한 축*만 다룰 수 있다. 측정하지 않은 축이 *실제 의사결정에서 더 중요할 수 있음*. 이게 표의 본질적 한계.

### Q2. ★★★★★ 다섯 개를 모두 받는 런타임을 만들 수 있는가? 왜 안 되는가?

**해설**: 수학적/공학적으로 불가능.

**Pigeonhole**: 5축 × 5단계 = 25 상태 공간. 한 런타임은 25개 셀 중 5개 (각 축 하나씩) 점유. 모두 ★★★★★ 점유는 *물리적 제약*을 위반:

- **지연 + 처리량 동시 ★★★★★**: 지연 ↓ 위해 concurrent GC → CPU 추가 사용 → 처리량 손실. 또는 incremental work → throughput burst 시 지연 spike. 이론적으로 *amortized*만 가능.
- **메모리 + 결정성 동시 ★★★★★**: 결정성 (즉시 회수)은 cycle detection이 필요 → 별도 자료구조 필요 → 메모리 오버헤드. Rust는 cycle을 *언어 수준에서 금지*함으로써 이를 회피 → 복잡도 ★ 지불.
- **모두 ★★★★★ + 복잡도 ★★★★★**: 복잡도 ★★★★★ (쉬움)은 *런타임에 결정 위임*을 의미 → 결정성/처리량 손실. Trade-off 행렬 위반.

**예외**: 매우 좁은 워크로드 (예: 단명 객체만, single-threaded)에서는 모든 축 ★★★★★ 가능 (예: Lua의 generational GC). 그러나 *범용 런타임*은 불가능.

**역사적 시도**: Azul Pauseless (지연 ★★★★★ + 처리량 ★★★★★) → 전용 하드웨어 필요 → 메모리/복잡도 ★. 즉 *축 5개를 다 가질 순 없다*.

### Q3. 본인의 워크로드를 가중치 (w₁...w₅)로 표현하고, 어떤 런타임이 이기는지 계산해보라.

**해설**: 예시 워크로드 — *실시간 트레이딩 시스템*

| 축 | 가중치 | 이유 |
|---|---|---|
| 지연 | 5 | tick 처리 지연이 P&L 직접 영향 |
| 처리량 | 2 | 이미 GPU/FPGA로 분산 처리 |
| 메모리 | 1 | 서버 RAM 충분 |
| 결정성 | 4 | order book 메모리 누수 = 파산 |
| 복잡도 | 2 | 팀이 작고 시니어 |

점수 계산 (별점 × 가중치):

| 런타임 | 점수 |
|---|---|
| JVM ZGC | 5×5 + 2×4 + 1×3 + 4×1 + 2×3 = 46 |
| JVM G1 | 5×3 + 2×5 + 1×3 + 4×1 + 2×3 = 38 |
| Go GC | 5×4 + 2×3 + 1×2 + 4×1 + 2×3 = 38 |
| Swift ARC | 5×5 + 2×3 + 1×4 + 4×5 + 2×2 = 59 |
| **Rust** | **5×5 + 2×5 + 1×5 + 4×5 + 2×1 = 62** |

**Rust 우승**. 그러나 *복잡도 ★* 때문에 2위 Swift와 격차가 작음. 만약 가중치가 *복잡도 5*로 바뀌면 Swift가 이긴다.

**시사점**: 같은 도메인(고빈도 트레이딩)에서도 *팀 크기/스킬*에 따라 답이 달라진다. 표는 *대화의 시작*, 결정은 아님. 다음 doc 02에서 *왜 워크로드가 답을 강제*하는지를 본다.

---

<div align="center">

**[⬅️ 이전: 6런타임 측정](../same-problem-different-weakness/06-six-runtime-benchmark.md)** | **[다음: 왜 갈렸나 ➡️](./02-why-diverged.md)**

</div>
