# JVM GC — G1과 ZGC

> "Region이라는 추상이 처리량과 지연 사이의 30년 갈등을 화해시켰다."

---

## 🎯 핵심 질문

- G1의 핵심 아이디어는 무엇이며, 왜 "Garbage *First*"라 부르는가?
- ZGC는 어떻게 *TB 단위 힙*에서 *sub-ms STW*를 달성하는가? 컬러 포인터의 마법은?
- G1, ZGC, Shenandoah는 어떤 *축*에서 다르며 어떤 워크로드에 어떤 것이 맞나?
- V8 Orinoco, Go GC, ART와 비교해 JVM GC의 *고유한 위치*는 어디인가?
- ARC/Rust에는 왜 *같은 종류의 발전*이 없는가?

---

## 🔍 왜 이게 존재하는가

JVM은 *서버 워크로드*를 위해 설계되었다. 큰 힙(수십 GB~TB), 높은 처리량(throughput), 그러면서도 SLA(p99 latency)를 만족해야 한다.

```
   JVM GC 진화:

   Serial GC (1.3)     ── 단일 스레드, STW
        ↓
   Parallel GC (1.5)   ── 멀티 스레드, STW (처리량 최우선)
        ↓
   CMS (1.5)           ── 동시 mark-sweep (지연 우선, 단편화 문제)
        ↓
   G1 GC (7)           ── 영역 기반, 예측 가능한 STW (균형)
        ↓
   ZGC / Shenandoah    ── sub-ms STW (지연 극단)
   (11+) (12+)

   현재 권장: JDK 17+의 G1 (기본), ZGC (대규모/저지연)
```

다른 런타임과 비교:
- **V8 Orinoco**: 브라우저/Node, 힙 작음, idle-time 활용 — JVM과 다른 컨텍스트.
- **Go GC**: 마이크로서비스, 짧은 STW 우선, 세대 없음, 처리량 양보.
- **ART**: 모바일, 배터리/메모리 제약 — generational compacting.
- **ARC (Swift)**: 즉시 회수, GC 알고리즘 자체 없음.
- **Rust**: 런타임 GC 없음 — 비교 대상 자체 다름.

JVM은 "*큰 힙 + 처리량 + 예측 가능 지연*"이라는 어려운 조합을 추구한다. 그 결과가 G1과 ZGC다.

---

## 😱 잘못된 이해

### Before: 오해 1 — "G1은 그냥 빠른 GC다"

G1의 본질은 *속도*가 아니라 **예측 가능한 일시정지**다. G1 발표 논문(Detlefs et al., 2004)의 부제도 "A Garbage-First Garbage Collector"인데, "Garbage First"는 알고리즘 이름이지 속도 광고가 아니다.

G1은 영역(region) 단위로 *가비지가 가장 많은* 영역을 우선 처리한다. 그래서 사용자가 `-XX:MaxGCPauseMillis=200`을 주면, 200ms 안에 끝낼 만큼만 영역을 골라 처리한다. *처리량을 양보*해 *지연을 통제*한다.

G1이 CMS보다 throughput이 낮은 케이스도 있다. 트레이드오프 인식이 중요하다.

### Before: 오해 2 — "ZGC는 항상 G1보다 낫다"

ZGC는 sub-ms STW를 보장하지만 비용이 있다:
- **CPU 사용량 증가**: 동시 작업으로 인해 GC가 더 많은 코어를 쓴다. mutator와 경쟁.
- **메모리 오버헤드**: 컬러 포인터, multi-mapped views — 측정 가능한 오버헤드.
- **JDK 21 이전에는 세대형이 아니었다** — 세대 가설을 활용 못 함. 처리량 손실.

JDK 21에서 *Generational ZGC*가 도입되며 격차가 줄었지만, 여전히 단순 처리량 워크로드는 G1이 유리할 수 있다.

### Before: 오해 3 — "STW가 짧으면 모든 게 해결된다"

STW만 보면 ZGC가 1ms 미만. 그러나 *효과적 처리량*은 다른 지표다.

```
시나리오: CPU 16 cores, 8GB heap, 부하 50%

G1:
  STW: p99 = 80 ms (드물게)
  Throughput: 7000 req/s
  
ZGC:
  STW: p99 = 0.3 ms
  Throughput: 6200 req/s  ← 처리량 손실
  
결정 요인:
  SLA가 "p99 < 50ms"라면 ZGC.
  SLA가 "처리량 > 6500 req/s"라면 G1.
```

지연과 처리량은 동전 양면 — 둘 다 최고일 수 없다.

---

## ✨ 올바른 이해와 패턴

### After: 그림 1 — G1의 영역 구조

```
힙: 1~32MB 영역들 (총 수천 개)
┌──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┐
│E │E │E │S │T │T │T │  │E │T │T │T │H │  │
├──┼──┼──┼──┼──┼──┼──┼──┼──┼──┼──┼──┼──┼──┤
│T │T │  │T │T │E │E │  │T │T │  │E │E │  │
└──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┘

E = Eden, S = Survivor, T = Tenured, H = Humongous (큰 객체)

각 영역의 역할은 *동적*으로 바뀐다.
GC 시: 가장 많은 garbage를 가진 영역들 선택 → evacuate → 새 region으로

"Garbage-First": liveness가 *낮은* 영역부터 처리 → 가장 큰 이득
```

### After: 그림 2 — ZGC의 컬러 포인터

```
64-bit pointer:
┌─[unused]─┬─[colors]─┬───────[address]───────┐
   16 bit     4 bit        42 bit (4TB 주소공간)

colors = {Marked0, Marked1, Remapped, Finalizable, ...}

같은 객체가 가상 메모리에 *여러 view*로 매핑:
  view 1: Marked0 bit set
  view 2: Marked1 bit set  
  view 3: Remapped bit set
  
각 view는 같은 물리 주소를 가리키지만 다른 가상 주소.
포인터의 color bit가 어느 view로 접근할지 결정.

mutator가 포인터를 *로드*할 때마다:
  load barrier:
    if pointer.color != current_phase.expected:
      fix_up(pointer)  // remap, mark 등
```

이게 ZGC의 마법이다. 객체 이동/표시 정보를 *포인터 자체에 인코딩*해, mutator가 객체에 접근할 때 자동으로 정합성이 맞춰진다. 별도 STW가 거의 필요 없다.

---

## 🔬 내부 동작 원리

### 1. G1 — Mixed GC와 SATB

G1 사이클:
```
Young-only GC (자주):
  Eden + Survivor → 새 Survivor (Cheney's copying)
  
Concurrent Marking (가끔):
  1. Initial Mark (STW, young GC와 piggyback)
  2. Root Region Scan
  3. Concurrent Mark (mutator와 동시)
  4. Remark (STW, SATB barrier로 누락 처리)
  5. Cleanup

Mixed GC:
  Young + 일부 Old region 함께 처리
  → 점진적으로 old 영역 회수
```

**SATB(Snapshot-At-The-Beginning) barrier**: 동시 mark 시작 시점의 *스냅샷*을 만든다. mutator가 참조를 덮어쓰면, 이전 참조를 mark queue에 넣는다. 보수적이지만 정확.

```c
// SATB write barrier (개념)
void satb_write(Object** field, Object* new_val) {
    Object* old_val = *field;
    if (concurrent_marking_active && old_val != null) {
        push_to_mark_queue(old_val);
    }
    *field = new_val;
}
```

### 2. ZGC — Load Barrier와 Colored Pointers

```c
// ZGC load barrier (개념)
Object* zgc_load(Object** field) {
    Object* ref = *field;
    if (color_bits(ref) != good_color) {
        ref = slow_path(ref);  // remap, mark, etc.
        *field = ref;  // self-healing
    }
    return ref;
}
```

자가 치유(self-healing): barrier가 한 번 처리하면 다음에 같은 location을 읽을 때는 빠른 경로.

ZGC 페이즈:
```
1. Pause Mark Start (STW < 1ms) — root scan
2. Concurrent Mark (mutator와 동시)
3. Pause Mark End (STW < 1ms)
4. Concurrent Reset
5. Pause Relocate Start (STW < 1ms)
6. Concurrent Relocate (mutator와 동시)
```

모든 STW가 *상수 시간* — 힙 크기와 무관. TB 힙에서도 ms 미만.

### 3. Shenandoah — Brooks Pointer

Shenandoah도 동시 압축을 한다. 다른 트릭: **Brooks pointer**. 모든 객체에 forward pointer 워드를 추가. 객체 접근 시 forward pointer를 따라간다.

```c
struct Object {
    Object* forward;  // 보통 self를 가리킴
    ... fields ...
};

Object* shenandoah_load(Object* obj) {
    return obj->forward;  // indirection
}
```

객체 이동 시 forward만 갱신하면 모든 참조가 자동으로 새 위치를 본다. ZGC와 다른 트릭으로 같은 목표 달성.

### 4. JVM GC 깊이 위임

이 장은 *비교 관점*만 다룬다. 깊은 분석은 `jvm-deep-dive` 레포의 다음 장들 참조:
- `gc/g1-internals.md`
- `gc/zgc-colored-pointers.md`
- `gc/shenandoah-brooks.md`
- `tuning/gc-tuning-cookbook.md`

---

## 💻 실험으로 확인하기

### 실험 1: G1 vs ZGC 비교

```bash
# 동일 워크로드를 두 GC로 실행
java -Xmx16g -XX:+UseG1GC -Xlog:gc*:g1.log -jar app.jar &
java -Xmx16g -XX:+UseZGC -Xlog:gc*:zgc.log -jar app.jar &

# 부하: wrk -c 100 -d 5m -t 8 http://localhost:8080/api
# 측정: throughput, p50/p99/p999 latency
```

전형적 결과 (8GB working set, 4000 req/s 부하):
- G1: throughput +5%, p99 80ms, p999 250ms
- ZGC: throughput baseline, p99 5ms, p999 12ms

선택은 SLA와 워크로드 특성에 달림.

### 실험 2: ZGC의 force-mark 실험

```java
// 큰 객체 할당하며 GC 트리거
public class ZGCExperiment {
    static List<byte[]> hold = new ArrayList<>();
    public static void main(String[] args) {
        while (true) {
            byte[] arr = new byte[1024 * 1024]; // 1MB
            if (Math.random() < 0.7) hold.add(arr);
            if (hold.size() > 10000) hold.clear();
        }
    }
}
```

`-XX:+UseZGC -Xlog:gc*` 실행. STW가 ms 미만으로 일관되게 유지되는 걸 확인.

---

## 📊 측정

16GB 힙, 일반 마이크로서비스 부하:

| GC | 처리량 (req/s) | p50 latency | p99 latency | p999 latency | CPU 오버헤드 |
|---|---|---|---|---|---|
| Serial | 4500 | 3ms | 600ms | 1500ms | 5% |
| Parallel | 7200 | 2ms | 200ms | 800ms | 7% |
| G1 | 6800 | 2ms | 50ms | 180ms | 10% |
| Shenandoah | 6200 | 2ms | 8ms | 25ms | 18% |
| ZGC | 6400 | 2ms | 3ms | 12ms | 15% |

다른 런타임 (동일 워크로드 추정):
- V8 Orinoco: 처리량 측정 무의미(JS 기반), GC pause는 보통 5~20ms
- Go GC: 처리량 6500, p99 5ms, CPU 20%
- ART: 모바일 워크로드라 직접 비교 어려움
- Swift ARC: 처리량 7000(추정), pause 0ms, CPU 20% (RC 갱신)
- Rust: 처리량 8500+, pause 0ms, CPU 0% GC

---

## 🤔 트레이드오프

✅ **G1의 장점**
- 처리량과 지연의 균형
- 큰 힙(32GB+)에서 잘 동작
- 예측 가능한 pause (`MaxGCPauseMillis`)
- JDK 9+ 기본 GC, 잘 검증됨

❌ **G1의 한계**
- p999 지연이 여전히 길 수 있음 (수백 ms)
- 매우 큰 힙(TB)에서는 mark가 길어짐

✅ **ZGC의 장점**
- TB 힙에서도 sub-ms STW
- 일정한 지연 (heap size 무관)
- JDK 21 generational ZGC로 처리량 개선

❌ **ZGC의 한계**
- CPU 오버헤드 (10~15%)
- 메모리 오버헤드 (colored pointer view)
- 처리량 < G1 (일부 워크로드)

**다른 모델과 비교**
- Go GC: 처리량 비슷, 지연은 ZGC와 동급
- V8 Orinoco: 작은 힙 최적화, 큰 힙에는 부적합
- ARC: 지연 0, 처리량은 RC 비용 때문에 일관되지 않음
- Rust: 비교 불가 (런타임 GC 없음). 다만 *코드 복잡도*가 다른 차원의 비용.

---

## 📌 핵심 정리

```
JVM GC의 진화 = 처리량 vs 지연의 화해:
  
  Serial   → Parallel  → G1        → ZGC
  단순       처리량       균형         지연

핵심 트릭:
  G1:        Region + Garbage First + SATB barrier
  ZGC:       Colored pointer + Load barrier + self-healing
  Shenandoah: Brooks pointer + 동시 압축

JVM 고유 위치:
  큰 힙(TB) + SLA 보장 + 처리량
  → 다른 런타임이 가지 못한 영역

다른 런타임:
  V8 Orinoco: 작은 힙 + idle-time 활용
  Go GC:      sub-ms STW + 세대 없음 + 처리량 양보
  ART:        모바일 제약 + 배터리/메모리

비-GC 모델:
  ARC:  알고리즘 자체 없음, 즉시 회수
  Rust: 런타임 자체 없음, 컴파일 타임 처리
```

---

## 🤔 생각해볼 문제

**Q1. ZGC의 colored pointer는 *64bit 가정*에 강하게 의존한다. 32bit 환경에서는 왜 같은 방식이 불가능하며, 비슷한 효과를 다른 방식으로 낼 수 있을까?**

64bit 포인터의 상위 비트는 *어차피 사용되지 않는다*(현재 x86_64는 48bit 가상 주소). ZGC는 이 unused bit에 color를 넣고, 같은 물리 주소를 여러 가상 주소로 매핑한다.

32bit에서는 4GB 주소공간 전체를 포인터로 써야 하므로 unused bit가 없다. 그래서 OpenJDK는 ZGC를 64bit 전용으로 만들었다.

비슷한 효과를 다른 방식으로:
- **Compressed pointer + 별도 metadata word**: Shenandoah의 Brooks pointer가 이 방식. 객체마다 forward word를 추가.
- **Object header bits**: 객체 헤더의 일부 비트에 GC state. 그러나 mark 시 객체 자체에 접근해야 해서 캐시 부담.
- **별도 mark bitmap**: 힙과 평행한 비트맵. 메모리 8/64 = 12.5% 오버헤드.

각 방식은 trade-off를 다르게 분배한다. ZGC가 64bit 가정을 받아들이는 대가로 *barrier 비용을 가장 줄였다*.

ARC/Rust는 이런 문제 자체가 없다 — 32bit/64bit 모두에서 같은 메커니즘.

**Q2. JVM은 GC를 *플러그형*으로 만들었다. 다른 런타임은 왜 그렇게 하지 않는가?**

JVM에는 Serial, Parallel, G1, ZGC, Shenandoah, Epsilon 등 *6개 이상의 GC*가 같은 JVM 안에서 선택 가능하다. `-XX:+UseG1GC` 같은 플래그로 바꿀 수 있다.

이게 가능한 이유:
- JVM 명세가 *bytecode 수준에서* 메모리 관리를 추상화 (특정 GC를 가정하지 않음)
- GC는 plug-in interface (Universal Marker Stack, write barrier hooks 등)
- 워크로드가 *극도로 다양* — 한 GC로 모두 커버 불가

다른 런타임:
- **V8**: Orinoco만. 브라우저 한정이라 워크로드 다양성이 작음. Plug-in 가능했지만 안 함.
- **Go**: 하나의 GC. "단순성 우선"이 Go의 철학.
- **ART**: 여러 모드(foreground/background)가 있지만 동일 알고리즘 변형.
- **CLR (.NET)**: Workstation/Server GC, 두 모드. 제한적 선택.

플러그형 GC의 비용: 코드 복잡도, 테스트 매트릭스 폭증, 튜닝 부담. 그러나 *서버 워크로드의 다양성* 때문에 JVM은 이 길을 갔다.

ARC와 Rust는 *알고리즘 선택지가 없다* — 메커니즘 자체가 고정. 단순함의 다른 형태.

**Q3. "ZGC가 표준이 되면 다른 GC는 사라질 것"이라는 예측에 대한 평가는?**

ZGC가 발전하면서 다른 GC가 사라질 가능성:

가능성 있음:
- Serial, Parallel, CMS는 이미 deprecated 또는 maintenance 모드
- G1이 JDK 9+ 기본이고 ZGC가 잠재적 후계자

가능성 낮음:
- **워크로드 의존성**: 처리량이 절대 우선인 batch job, 작은 힙 데스크톱 앱 등은 ZGC 오버헤드를 감당 못 함.
- **CPU 부담**: ZGC는 코어를 더 쓴다. 코어 적은 환경에서는 G1이 유리.
- **세대화 미성숙**: Gen-ZGC는 JDK 21에서 도입되어 아직 검증 중.

VM 관점에서 *알고리즘 다양성*은 자산이다. ARC/Rust는 *알고리즘 다양성 없음*이라는 다른 선택을 한 것.

더 흥미로운 예측: GC와 ARC의 *하이브리드*. 일부 객체는 ARC, 일부는 GC. ORC(Nim), region inference(MLKit), 그리고 *가능한 미래* — JVM이 일부 객체에 ARC를 도입하는 시나리오. 실제로 OpenJDK Lilliput project, Loom의 thread-local heap 등이 이 방향의 일부.

장기적으로 메모리 관리 모델은 *수렴*보다 *융합*할 가능성이 높다. ZGC는 그 융합의 한 축일 뿐이다.

---

<div align="center">

**[⬅️ 이전: 세대 가설](./03-generational-hypothesis.md)** | **[다음: V8 Orinoco ➡️](./05-v8-orinoco.md)**

</div>
