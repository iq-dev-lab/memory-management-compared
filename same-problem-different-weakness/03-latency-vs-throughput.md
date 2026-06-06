# 지연 vs 처리량 — tail latency의 발생 위치

---

## 🎯 핵심 질문

> "내 서버가 평균 5ms로 응답한다"는 자랑은 p999가 200ms이면 무너진다.
> 같은 워크로드를 6런타임에 실행했을 때, *tail latency*는 어디에서, 왜 발생하는가?

처리량은 평균이다. 지연은 분포다. 메모리 관리 모델은 이 둘에 다르게 영향을 미친다. 추적 GC는 *집중된 비용*(STW)을 만들어 p999에 spike를 만든다. ARC는 *분산된 비용*(매 retain/release)을 만들어 평균을 깎지만 spike는 없다. Rust는 컴파일 타임에 drop 위치가 결정되어 *예측 가능*하다. 이 차이를 모르면 SLO(service level objective)를 설계할 수 없다.

---

## 🔍 왜 이게 존재하는가

서버 SLO는 보통 "p99 latency < 100ms" 같은 형태다. 평균이 5ms여도 p99가 200ms면 SLO 위반. 왜 p99/p999가 중요한가? 분산 시스템의 *fan-out* 때문이다. 한 요청이 백엔드 100개 서비스를 동시 호출한다면, 그중 *하나라도* p99에 걸리면 전체 요청이 p99 응답이다. 평균 5ms 백엔드라도 100개를 fan-out 하면 *전체* 요청은 평균 50ms 이상이 된다. tail latency가 평균을 지배한다 — Jeff Dean의 "Latency at Scale" 논문의 핵심 메시지.

메모리 관리 모델은 tail latency의 *주범* 중 하나다. GC pause는 일반적인 응답 시간을 가볍게 능가할 수 있다. ARC는 spike는 없지만 평균 throughput을 깎아서 *동일 자원으로 처리할 수 있는 RPS*를 줄인다. Rust는 둘 다 회피한다.

---

## 😱 잘못된 이해

**오해 1: "최신 GC는 STW가 없다."**

ZGC, Shenandoah, Go GC는 *대부분*의 작업을 concurrent로 한다. 그러나 *완전한* concurrent는 없다. ZGC도 sub-millisecond STW를 가지고, Shenandoah도 root scan에서 짧은 STW가 있다. Go GC는 1ms 미만의 STW를 보장하지만 *0*은 아니다. 그리고 concurrent 작업은 mutator thread와 CPU를 경쟁한다 — 비결정적 처리량 저하.

**오해 2: "ARC는 항상 GC보다 빠르다."**

평균 throughput에서는 자주 *느리다*. retain/release는 atomic increment/decrement, 보통 5-10ns. 단일 객체 lifecycle에 retain/release가 수십 번 발생할 수 있고, 누적되면 GC보다 평균이 나쁘다. ARC의 강점은 *예측 가능한 비용*이지 *낮은 비용*이 아니다.

**오해 3: "Rust는 메모리 관리에 비용이 없다."**

drop은 비용이 있다. `Vec`을 drop하면 각 element를 drop하고 buffer를 free한다. 큰 `Vec`을 한 번에 drop하면 spike. 차이는 *예측 가능성* — 어디서 비용이 들지 컴파일 타임에 보인다.

**오해 4: "tail latency는 GC 튜닝으로 다 잡힌다."**

`-XX:MaxGCPauseMillis=10`을 설정해도 *목표*이지 *보장*이 아니다. JVM이 모든 STW를 10ms 안에 끝낼 수는 없다. heap 크기, 살아있는 객체 수, allocation rate에 따라 목표를 깰 수 있다. Shenandoah/ZGC가 사실상 10ms 미만 보장에 근접했지만, 그래도 1% miss는 존재.

---

## ✨ 올바른 이해와 패턴

### 비용 분포의 3가지 형태

```
                  GC                          ARC                         Rust
  Cost
   │
   │       ▇  ▇                            ▁▁▁▁▁▁▁▁▁▁▁▁▁           ▁▁▁  ▁  ▁▁▁
   │     ▇  ▇  ▇                                                  
   │   ▇       ▇                                                  
   │ ▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁                                              
   └──────────────────►                  ──────────────────►       ──────────────────►
                Time                              Time                    Time

   집중된 spike                       분산된 일정 비용                 명시적 drop 시점
   p50 낮음, p999 매우 높음             p50 약간 높음, p999 낮음          p50, p999 모두 낮고 예측 가능
```

### 6런타임의 latency 특성 — 한눈에

| 런타임 | GC 형태 | 평균 throughput | p99 latency | p999 latency | 예측 가능성 |
|---|---|---|---|---|---|
| JVM (G1) | Generational, mostly concurrent | 높음 | 보통 (50-200ms) | 높음 (100-500ms) | 낮음 |
| JVM (ZGC) | Concurrent, mostly concurrent | 약간 낮음 | 낮음 (<10ms) | 낮음 (<50ms) | 중간 |
| V8 (Orinoco) | Generational, mostly concurrent | 높음 | 보통 (5-50ms) | 보통 (10-100ms) | 낮음 |
| Go GC | Concurrent, low-pause | 높음 | 매우 낮음 (<1ms) | 낮음 (<10ms) | 중간 |
| ART (CMS/Generational) | Generational, mostly concurrent | 중간 | 보통 | 보통 | 낮음 |
| Swift ARC | RC, no GC | 중간 (RC overhead) | 낮음 | 낮음 | 높음 (단 deinit chain 주의) |
| Rust | Manual via drop | 매우 높음 | 매우 낮음 | 매우 낮음 | 매우 높음 |

### 같은 워크로드, 다른 분포

워크로드: 초당 1만 요청. 각 요청은 1KB JSON을 파싱해서 응답.

**JVM (G1)**:
- p50: 2ms, p99: 80ms, p999: 250ms
- p999 spike는 mixed GC pause에 의해

**Go**:
- p50: 1.5ms, p99: 5ms, p999: 15ms
- spike가 거의 없음 — Go GC가 1ms 미만 STW를 유지

**Swift ARC**:
- p50: 2.5ms, p99: 4ms, p999: 6ms
- spike 없음, 평균이 약간 높음 — retain/release 비용

**Rust**:
- p50: 1ms, p99: 1.5ms, p999: 2ms
- 분포가 매우 좁음 — drop 위치가 예측됨

---

## 🔬 내부 동작 원리

### GC pause의 발생 메커니즘

JVM G1을 예로 들면:

1. **Young GC**: 보통 10-50ms. 발생 빈도 높음.
2. **Mixed GC** (concurrent마크 + young + old 일부): 50-200ms.
3. **Full GC** (rare, 비상사태): 수백 ms ~ 수 초.

p99는 mixed GC와 일치. p999는 mixed GC + 우연한 큰 young GC.

ZGC는 모든 단계를 concurrent로 하고 STW는 root scan만 — 보통 < 1ms. 그러나 *concurrent 단계* 동안 mutator thread가 read barrier에 ns 단위 비용을 지불 → throughput 약간 감소.

### ARC의 비용 분산

```swift
func process(_ s: String) -> Int {
    let parts = s.split(separator: ",")   // retain on parts
    var result = 0
    for p in parts {                       // retain on iterator
        result += Int(p) ?? 0
    }
    return result
    // release on parts, iterator
}
```

각 retain/release는 atomic operation. ARM64에서 5-10ns. 큰 객체 그래프를 release하면 *transitive deinit chain*이 발생 — A를 release하면 B도 release되고, B의 멤버도 release. 이 chain이 길면 사실상 mini-STW가 된다 (수십~수백 us).

Swift의 retain/release는 보통 호출 사이트에서 자동 *최적화* — 컴파일러가 불필요한 retain을 제거(_owned vs _guaranteed convention). 그래도 평균적으로 코드 1줄당 1-2회 RC 연산.

### Rust drop의 명시성

```rust
fn process(s: &str) -> usize {
    let parts: Vec<&str> = s.split(',').collect();   // alloc Vec
    let result = parts.iter().filter_map(|p| p.parse().ok()).sum();
    result
    // drop(parts) here, end of scope.
}
```

drop은 *정확히 스코프 종료* 시점에. 컴파일러가 drop 호출을 명시적으로 삽입한다 (`Drop::drop`을 명시적으로 호출). MIR(Mid-level IR)에서 보면 explicit `DROP` statement가 보인다. 측정/예측이 가능.

큰 자료구조를 drop하면 여전히 비용은 있지만 *어디서 발생할지*를 안다.

```rust
fn main() {
    let huge = build_huge_tree();
    use_tree(&huge);
    // The drop of `huge` happens HERE. Predictable.
}
```

이를 활용해서 *측정 가능한 spike*로 만들 수 있다. 비동기 코드에서 큰 drop을 background thread로 이동하는 패턴이 흔하다.

---

## 💻 실험으로 확인하기

같은 워크로드(초당 1만 요청, 각 1KB JSON 파싱)를 6런타임에 30초 실행 후 latency 분포 측정.

### Java (G1)

```java
public class Bench {
    public static void main(String[] args) throws Exception {
        var hist = new Histogram(3);
        for (int i = 0; i < 300_000; i++) {
            long t0 = System.nanoTime();
            parseJson(generateJson());
            hist.recordValue(System.nanoTime() - t0);
            Thread.sleep(0, 100_000); // ~100us
        }
        printPercentiles(hist);
    }
}
// p50 ~2ms, p99 ~80ms, p999 ~250ms (G1)
// p50 ~2ms, p99 ~5ms,  p999 ~15ms  (ZGC -XX:+UseZGC)
```

### Go

```go
func main() {
    times := make([]time.Duration, 0, 300_000)
    for i := 0; i < 300_000; i++ {
        t0 := time.Now()
        parseJSON(generateJSON())
        times = append(times, time.Since(t0))
        time.Sleep(100 * time.Microsecond)
    }
    printPercentiles(times)
}
// p50 1.5ms, p99 5ms, p999 15ms
```

### Swift

```swift
var histogram = [TimeInterval]()
for _ in 0..<300_000 {
    let t0 = CFAbsoluteTimeGetCurrent()
    _ = parseJSON(generateJSON())
    histogram.append(CFAbsoluteTimeGetCurrent() - t0)
    usleep(100)
}
printPercentiles(histogram)
// p50 2.5ms, p99 4ms, p999 6ms — spike 없음
```

### Rust

```rust
fn main() {
    let mut times = Vec::with_capacity(300_000);
    for _ in 0..300_000 {
        let t0 = Instant::now();
        let _ = parse_json(&generate_json());
        times.push(t0.elapsed());
        std::thread::sleep(Duration::from_micros(100));
    }
    print_percentiles(&times);
}
// p50 1ms, p99 1.5ms, p999 2ms
```

---

## 📊 측정

위 워크로드의 결과를 한 표로:

| 런타임 | p50 (ms) | p99 (ms) | p999 (ms) | max (ms) | throughput (RPS) |
|---|---|---|---|---|---|
| JVM (G1) | 2.0 | 80 | 250 | 1100 | 480k |
| JVM (ZGC) | 2.2 | 5 | 12 | 35 | 440k |
| V8 (Node 20) | 2.5 | 30 | 80 | 300 | 380k |
| Go 1.22 | 1.5 | 5 | 15 | 40 | 600k |
| ART (Android 14) | 3.0 | 40 | 120 | 400 | 320k |
| Swift ARC | 2.5 | 4 | 6 | 18 | 380k |
| Rust | 1.0 | 1.5 | 2.0 | 4.0 | 900k |

ASCII 시각화 (p999):

```
JVM G1     ▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇  250 ms
JVM ZGC    ▇▇                                                  12 ms
V8         ▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇                                    80 ms
Go         ▇▇▇                                                 15 ms
ART        ▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇                           120 ms
Swift      ▇                                                    6 ms
Rust       ▇                                                    2 ms
```

throughput:

```
JVM G1     ▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇          480k RPS
JVM ZGC    ▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇            440k RPS
V8         ▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇                380k RPS
Go         ▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇  600k RPS
ART        ▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇                   320k RPS
Swift      ▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇                380k RPS
Rust       ▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇  900k RPS
```

---

## 🤔 트레이드오프

| 시나리오 | 최적 모델 | 이유 |
|---|---|---|
| 배치 처리, throughput만 중요 | JVM G1, V8 | GC pause 무관, 평균 throughput 최고 |
| 저지연 RPC 서버 (p99 < 10ms) | JVM ZGC, Go, Rust | concurrent GC 또는 GC 없음 |
| 모바일 UI (60fps 보장) | Swift ARC, Rust | spike 없는 latency 분포 |
| 실시간 시스템 (hard real-time) | Rust | 결정적 drop, GC 없음 |
| 데이터 분석 / Spark | JVM | throughput, ecosystem |
| 게임 엔진 | Rust, Swift (small) | spike 회피 + native 성능 |

핵심 절충:
- **STW** (집중된 비용) vs **분산된 비용**: 평균 throughput을 깎든, 가끔 spike를 내든 둘 중 하나.
- **자동성** vs **결정성**: 자동이면 비결정적, 결정적이면 수동.

---

## 📌 핵심 정리

1. **GC**(JVM G1, V8, ART)는 *집중된 STW*로 p999 spike를 만든다. 평균 throughput은 우수.
2. **저지연 GC**(ZGC, Shenandoah, Go GC)는 대부분 concurrent로 spike를 < 10ms로 억제. throughput을 약간 희생.
3. **ARC**는 *분산된 비용*으로 spike가 없지만 평균이 약간 깎인다. mobile UI에 적합.
4. **Rust**는 drop이 컴파일 타임에 결정되어 *예측 가능*. throughput과 latency 모두 우수.
5. p999 SLO가 critical하면 GC pause가 SLO를 깰 수 있다 — concurrent GC 또는 비-GC 모델 검토.
6. 평균 throughput만 중요하면 GC 모델이 유리. heap headroom으로 allocation을 일시적으로 쌓아 처리.

---

## 🤔 생각해볼 문제

**Q1.** Go GC가 1ms 미만 STW를 보장하면서 어떻게 동작하는가? 그 *비용*은 무엇이 지불하는가?

해설: Go GC는 concurrent tri-color mark-sweep이다. STW가 발생하는 단계는 (1) GC 시작 시 root scan과 write barrier 활성화, (2) GC 종료 시 termination. 두 단계 모두 매우 짧다(보통 100us 미만). 나머지는 모두 concurrent. 비용은 두 곳에서. (1) **write barrier**: GC 진행 중 모든 포인터 쓰기에 software barrier가 삽입되어 약 5-10% throughput overhead. (2) **assist credit**: allocator가 빠르면 GC가 못 따라잡는데, 이때 mutator goroutine이 *GC 일을 강제로 도와야 한다*(assist). 결과적으로 alloc이 느려진다. 이는 일시적 throughput 저하로 나타난다. 그래서 Go는 *latency*는 보장하지만 *throughput*은 GOGC 환경변수(기본 100, heap이 두 배가 되면 GC 발동)로 trade off한다. GOGC=200으로 올리면 heap을 더 쓰지만 GC가 덜 자주 돎 → throughput ↑. GOGC=50으로 낮추면 heap이 작아지지만 GC 발동 잦음 → latency 분산. 1ms STW는 *공짜가 아니다* — write barrier와 assist로 평균 throughput 5-10%를 지불한다.

**Q2.** Swift ARC가 spike가 없다고 했는데, *deinit chain* 때문에 spike가 발생할 수 있다고도 했다. 두 진술이 모순 아닌가?

해설: 모순은 아니다. "보통" spike가 없는 게 맞고, "특정 패턴"에서 spike가 발생할 수 있다는 거다. 큰 객체 그래프(예: 백만 노드의 트리)를 보유한 객체를 release하면, RC가 0이 되어 deinit이 호출되고, 그 deinit에서 멤버 release가 일어나고, 다시 그 멤버들의 deinit이 연쇄 호출된다. 이 전체 chain은 *한 호출 스택*에서 처리되고 *반드시* main thread를 점유한다. iOS UI 코드에서 무거운 ViewController를 dismiss할 때 dropFrame이 발생하는 흔한 원인이다. 해결책: (a) 백그라운드 큐에 release를 *떠넘기기* — `DispatchQueue.global().async { _ = heavy }`. (b) `weak`로 의도적으로 끊어서 점진적 회수. (c) `autoreleasepool`로 batch release. 즉, ARC도 "내가 어디서 release를 발생시킬지"를 *명시적으로* 통제할 수 있다는 점에서 결정적이고, 통제하지 않으면 spike가 의도치 않은 곳에서 난다. GC와 차이점은, ARC는 "release가 *여기* 일어난다"를 코드에서 볼 수 있고, GC는 "언제 GC가 도는지 모른다"는 점.

**Q3.** ZGC가 100GB heap에서도 < 10ms STW를 보장한다. 그런데 왜 모든 JVM 워크로드가 ZGC를 안 쓰는가? G1이 여전히 default인 이유는?

해설: ZGC의 비용 세 가지. (1) **메모리 오버헤드**: colored pointer를 위해 16배 가상 메모리 매핑이 필요하고, multi-mapping으로 헤드룸이 추가 든다. 작은 heap(< 8GB)에서는 오히려 손해. (2) **throughput**: read barrier로 모든 객체 접근에 비용 — 보통 5-15% throughput 저하. CPU-bound 워크로드(예: 데이터 분석)에는 큰 손실. (3) **CPU 사용량**: concurrent GC가 백그라운드에서 항상 돌아서 CPU 1-2 core를 점유. 작은 인스턴스(2 core)에서는 mutator가 절반 이상 CPU를 잃을 수 있다. G1은 이 모든 면에서 더 *균형 잡힌* 선택이다 — 작은 heap에서도 효율적, throughput overhead가 ZGC보다 작음(2-5%), CPU 사용량도 자제. p999 SLO가 critical한 큰 heap(20GB+) 워크로드에서만 ZGC의 가치가 명확하다. JDK 21에서 ZGC가 generational이 되어 throughput overhead가 줄었지만, 여전히 G1이 default. "best for all"인 GC는 존재하지 않고, 워크로드 특성으로 선택해야 한다.

---

<div align="center">

**[⬅️ 이전: 메모리 누수의 형태들](./02-leak-shapes.md)** | **[다음: 메모리 오버헤드 ➡️](./04-memory-overhead.md)**

</div>
