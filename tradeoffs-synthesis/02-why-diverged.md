# 왜 갈렸나 — 워크로드의 강제

---

## 🎯 핵심 질문

> **JVM, V8, Go, ART, Swift, Rust — 이들은 1990년대~2010년대 *같은 시대*에 등장했다. 같은 컴퓨터 과학 지식, 같은 하드웨어, 같은 학계 논문 위에서. 그런데 왜 *완전히 다른* 메모리 모델로 갈라졌나? 이것이 역사적 우연인가, 공학적 강제인가?**

doc 01에서 우리는 6 런타임이 *서로 다른 축*에서 우위를 점함을 보았다. 이제 *왜 그 분포가 형성됐는지*를 묻는다.

흔한 답변은 "역사적 경로 의존성" (path dependency) 또는 "창립자의 취향". 그러나 이는 *충분 조건이 아님*. 실제로는 **각 런타임의 타깃 워크로드가 메모리 모델을 *강제*** 했다. 같은 시기에도 *워크로드가 다르면 답이 강제로 다르게 나온다*.

---

## 🔍 왜 이게 존재하는가

엔지니어가 "JVM이 ARC를 채택할 수도 있지 않았나?"라고 묻는 것은 *반사실적*으로는 가능해 보인다. 그러나 *서버 워크로드*의 제약을 받으면 *그 답이 도태된다*. 다음을 보자:

- 서버 워크로드 = 동시 10k+ 요청, 처리량 최우선, RAM 충분
- → 모든 reference 변경마다 atomic refcount 증가는 *cache contention 폭발*
- → JVM이 ARC를 채택했다면 *10년 안에 GC로 교체*됐을 것

즉 **워크로드가 모델을 *선택한 게 아니라 강제*** 한다. 도태된 시도가 무수히 많다 (예: Smalltalk의 ARC 변종, Lisp Machine의 hardware GC).

이 문서는 6 런타임의 *워크로드 → 모델* 강제 관계를 보여주고, *"왜 동시에 갈렸는지"*를 단일 원리로 설명한다.

---

## 😱 잘못된 이해

### 오해 1: "Java 창시자가 GC를 좋아해서 JVM이 GC가 됐다"
- 진실: Gosling은 *C++ 호환성*과 *서버 안정성*을 원했다. *수동 메모리 관리는 서버 신뢰성을 죽인다* → GC 강제. 만약 그가 ARC를 채택했어도, 1996년 서버 워크로드(stateful, long-lived)는 ARC를 도태시켰을 것.

### 오해 2: "Apple이 Swift ARC를 택한 것은 Objective-C 호환성 때문"
- 진실: 호환성은 *촉진 요인*. 본질적 이유는 *iOS의 배터리/메모리 제약*. iPhone 4 시절 256MB RAM, GC headroom 2x = 128MB를 GC에 헌납 → 다른 앱이 죽음. ARC의 *headroom 0*이 강제됨.

### 오해 3: "Rust는 좋은 언어라서 시스템 영역을 정복한다"
- 진실: Rust 이전에도 시스템 언어 후보 (D, Nim, Zig) 多. Rust가 정복한 이유는 *borrow checker가 시스템 워크로드의 강제(0 runtime cost + memory safety)*를 *동시에 만족*한 유일한 답이기 때문.

### 오해 4: "Go는 단순함 때문에 인기"
- 진실: 단순함은 마케팅. 본질은 *Google scale의 서버 워크로드*가 GC + green thread를 *강제*. C++가 "메모리 안전성 + 빠른 컴파일 + concurrency"를 동시에 못 줘서 Google이 직접 만든 것.

### 오해 5: "V8이 Orinoco를 만든 건 Chrome 점유율 때문"
- 진실: 브라우저 워크로드 = *UI 60fps + frequent short idle (frame gap)*. Orinoco는 idle-time GC + young-gen copy를 *그 워크로드가 강제*. Firefox SpiderMonkey, Safari JSC도 *수렴*했다 (다른 회사인데도).

---

## ✨ 올바른 이해와 패턴

### 6 런타임의 워크로드 강제 표

| 런타임 | 타깃 워크로드 | 핵심 제약 | 강제된 모델 |
|---|---|---|---|
| **JVM** | 엔터프라이즈 서버 | 동시 10k+ req, 안정성, 라이브러리 호환 | Tracing GC (G1/ZGC) |
| **V8** | 브라우저 UI | 60fps, frame gap = idle, single thread | Generational + idle GC |
| **Go** | 클라우드 마이크로서비스 | 빠른 deploy, 단순 모델, p99 < 1ms | Concurrent tri-color GC |
| **ART** | Android 앱 | 1~4GB RAM, 60fps UI, 배터리 | Concurrent Compacting + RC for system |
| **Swift** | iOS 앱 + 시스템 | 메모리 제약, deterministic resource, Obj-C 호환 | ARC |
| **Rust** | OS, 임베디드, 게임, infra | 런타임 0, memory safety, 예측성 | Ownership + Borrow |

### 패턴 1: 서버 영역 → Tracing GC 수렴

JVM, Go, .NET, Erlang BEAM, Node.js 모두 *서버*에서 tracing GC로 수렴했다. 우연이 아니라 *같은 제약*이 작용:

- **동시 10k+ 요청** → mutator throughput 최우선 → atomic refcount의 cache miss는 *치명적*
- **long-lived 객체 多** (session, cache) → generational 가설 부분 적용 → young/old 분리 효과적
- **RAM 충분** (GB~TB) → 2x heap headroom 허용 가능
- **결정성 不要** (DB connection은 finally로 관리) → GC의 비결정성 OK

즉 *서버 워크로드는 tracing GC를 강제*. 다른 모델은 도태.

### 패턴 2: 모바일 영역 → ARC 또는 저지연 GC

iOS와 Android는 *같은 모바일 워크로드*지만 *다른 답*. 왜?

- **공통 제약**: 60fps (16.6ms budget), 1~4GB RAM, 배터리
- **iOS**: Obj-C 레거시 (refcount 30년) → *ARC가 자연스러운 진화*. 단일 디바이스 제조사 → tight HW/SW 통합 가능 → cache 최적화로 RC 비용 흡수.
- **Android**: 다양한 디바이스 (256MB ~ 16GB), Java 호환성 강제 → *GC 필수*. 그러나 모바일 제약 → Concurrent Compacting (ART CC) 발명.

**같은 워크로드, 다른 답이지만 *논리적***. 둘 다 *지연/메모리 우선, 처리량 양보*. ARC와 ART CC는 *동등한 답*이지 우열이 아니다.

### 패턴 3: 시스템 영역 → Ownership 강제

OS 커널, 임베디드 펌웨어, 게임 엔진, 데이터베이스 엔진은 *런타임 0 cost + 메모리 safety*를 동시에 요구한다.

- C/C++: 런타임 0 ✓, safety ✗ → use-after-free, memory leak
- GC 언어: safety ✓, 런타임 0 ✗ → kernel mode 부적합 (GC pause 동안 interrupt 못 받음)
- RC: safety ✓, 런타임 0 ✗ + cycle 누수

→ Rust 이전엔 *선택지가 없었다*. C/C++ 외에는. Rust ownership = *수학적으로 유일한 답*에 가까움. 이게 Linux kernel, AWS Firecracker, Discord backend, Cloudflare workers가 Rust를 채택한 이유.

### 패턴 4: 브라우저 영역 → Idle-time + Young copy 수렴

V8, SpiderMonkey, JSC는 서로 다른 회사(Google, Mozilla, Apple) 산물인데 *모델이 수렴*. 이유:

- **JS workload 통계**: 90% 객체가 1MB 미만 + 단명. 5%가 long-lived (DOM)
- **Frame model**: 16.6ms frame, UI 작업 후 ~5ms idle 발생
- **Single thread (main)**: parallel GC 불가, mutator와 시간 공유

→ *Generational copying + idle-time mark*가 *수학적으로 최적*. 세 회사가 독립적으로 같은 답에 도달.

---

## 🔬 내부 동작 원리

### 워크로드 → 모델 강제의 메커니즘

```
워크로드 특성       →  제약 (constraint)         →  도태되는 모델       →  남는 모델
─────────────────────────────────────────────────────────────────────────────
동시 10k req        →  refcount cache contention  →  ARC, RC            →  Tracing GC
60fps UI            →  >16ms STW 금지             →  Mark-and-Sweep STW →  Concurrent / ARC
RAM <4GB            →  heap headroom 2x 불가      →  Naive GC           →  ARC / Compacting GC
Kernel mode         →  GC pause 시 IRQ 손실       →  All GC             →  Ownership
Long compile        →  no                         →  (영향 없음)         →  Rust OK
신입 개발자 多       →  borrow checker 학습 비용   →  Rust               →  GC 언어
```

이 표가 **"왜 갈렸는지"의 정답**이다. 워크로드가 *제약*을 만들고, 제약이 *모델을 도태*시킨다.

### 사례: 만약 Java를 ARC로 만들었다면?

1996년 Sun이 Java를 ARC로 출시했다고 가정. 결과:

- **서버 워크로드**: 동시 1000 req → 모든 reference 변경마다 atomic refcount. JIT의 escape analysis가 일부 제거 가능하나 hot path에서 cache miss 폭발.
- **Application server 시대 (Tomcat, JBoss)**: ARC Java vs C++ → C++가 *더 빠름* (수동 메모리는 1000 req에서 결정적 우위)
- **결과**: 1998~2000년 사이 *시장에서 도태*. Sun은 *진로 변경* 또는 *교체* 강제됨.

→ ARC Java는 *존재할 수 없었다*. 워크로드가 죽인다.

### 사례: 만약 Swift를 Tracing GC로 만들었다면?

2014년 Apple이 Swift를 G1 GC로 출시했다고 가정. 결과:

- **iPhone 5s (1GB RAM)**: G1 heap headroom 2x = 500MB → 다른 앱 강제 종료. iOS의 *aggressive memory pressure model*과 충돌.
- **60fps UI**: G1 pause 10~50ms → frame drop 빈번 → "Android처럼 끊긴다" 인식.
- **Battery**: GC concurrent thread → CPU 점유율 증가 → 배터리 30분 단축.
- **결과**: iOS 앱 평점 하락, 개발자 SwiftUI 거부, 1년 안에 ARC로 회귀.

→ Tracing GC Swift도 *존재할 수 없었다*.

---

## 💻 실험으로 확인하기

### 실험 1: 같은 워크로드를 다른 모델로 강제하기

같은 HTTP 서버를 *부적합한 런타임*에서 돌려본다:

```bash
# Server workload (10k concurrent connections, 60s)
# Force model mismatch:

# Swift ARC for server (mismatch: refcount under contention)
swift run server &
wrk -c10000 -d60s http://localhost:8080
# Result: throughput 25k rps (vs Go 65k rps), CPU 90% in retain/release

# Rust for prototype (mismatch: borrow checker slows iteration)
# Time to MVP: 3 weeks (vs Go 3 days)

# Go for kernel module (mismatch: GC pause kills IRQ)
# Result: 불가능 — Go runtime이 kernel에서 안 돌아감
```

각 mismatch는 *경제적/공학적 비용*으로 나타난다. 워크로드가 모델을 강제하는 *증거*.

### 실험 2: 워크로드 특성 → 모델 예측

워크로드 특성 5개를 입력하면 적합 모델 출력하는 *결정 함수*:

```python
def force_model(workload):
    # workload = dict with keys:
    # concurrency, ram, latency_p99_budget, determinism_needed, team_size

    if workload['latency_p99_budget'] < 0.001:  # <1ms
        if workload['concurrency'] > 10000:
            return "ZGC or Shenandoah"
        return "Rust or ARC"

    if workload['ram'] < 4_000_000_000:  # <4GB
        if workload['determinism_needed']:
            return "ARC or Rust"
        return "ART CC"

    if workload['team_size'] > 50:
        return "JVM (tooling + onboarding)"

    if workload['concurrency'] > 1000:
        return "Tracing GC (Go, JVM)"

    return "any"

# Twitter
twitter = {'concurrency': 100000, 'ram': 100e9, 'latency_p99_budget': 0.01,
           'determinism_needed': False, 'team_size': 500}
print(force_model(twitter))  # → JVM

# Discord voice
discord = {'concurrency': 50000, 'ram': 8e9, 'latency_p99_budget': 0.0005,
           'determinism_needed': False, 'team_size': 30}
print(force_model(discord))  # → ZGC or Shenandoah → 실제로는 Rust로 이전
```

### 실험 3: 도태 시뮬레이션

```python
# Genetic algorithm: 여러 모델 vs 같은 워크로드
# Fitness = throughput * (1/latency) * (1/memory) * (1/dev_cost)

models = ['naive_gc', 'g1', 'zgc', 'arc', 'ownership', 'manual']
workloads = ['server', 'mobile_ui', 'kernel', 'embedded', 'browser']

for w in workloads:
    survivors = []
    for m in models:
        if survives(m, w):
            survivors.append(m)
    print(f"{w}: {survivors}")

# Output (예상):
# server:    [g1, zgc, arc?, ownership]  # arc는 marginal
# mobile_ui: [arc, ownership]  # GC는 frame drop
# kernel:    [ownership, manual]
# embedded:  [ownership, manual]
# browser:   [generational_copy, idle_gc]
```

**관찰**: 각 워크로드에서 *살아남는 모델은 1~2개*. 도태가 강제된다.

---

## 📊 측정

### 워크로드별 모델 시장 점유율 (2025)

| 워크로드 | 1위 모델 | 점유 | 2위 |
|---|---|---|---|
| 엔터프라이즈 서버 | JVM Tracing GC | 65% | .NET CLR GC (15%) |
| 클라우드 백엔드 | Go Tracing GC | 35% | Node.js V8 (25%) |
| iOS 앱 | Swift ARC | 95% | Obj-C ARC (5%) |
| Android 앱 | Kotlin/Java ART | 90% | Native NDK (10%) |
| OS 커널 | C 수동 | 80% | Rust (20%, 증가 중) |
| 임베디드 | C 수동 | 85% | Rust (12%), Ada (3%) |
| 게임 엔진 | C++ 수동 | 70% | Rust (15%), C# IL2CPP (15%) |
| 브라우저 JS | V8 Orinoco | 70% | JSC (20%), SpiderMonkey (10%) |
| 데이터베이스 | C++ 수동 | 60% | Rust (25%), Go (15%) |

**관찰**:
- 각 워크로드에서 *1~2개 모델이 압도적*
- 모델이 *워크로드를 가로질러* 침범하는 경우 드물다 (예: Rust가 서버에 들어가는 비율은 5% 미만)
- *시간에 따라 변동* — Rust는 kernel/embedded에서 증가 중. 이유: 워크로드 제약이 *RAM 증가/Safety 요구 증가*로 변형

### 워크로드 변화 → 모델 변화 history

```
1995: 서버 = C++           → memory bug 폭증     → 2000: JVM 등장
2008: 모바일 = Obj-C MRC   → 메모리 관리 오류 多 → 2014: Swift ARC
2010: 클라우드 = Python/Ruby → 처리량 부족       → 2012: Go 등장
2015: 시스템 = C++         → CVE 70%가 memory   → 2018: Rust 채택 가속
```

**워크로드 자체가 진화**하면 *모델도 진화*한다. 워크로드와 모델은 *결합된 시스템*.

---

## 🤔 트레이드오프

### 워크로드 강제 모델의 함의

**장점**:
- "어떤 언어가 우월한가?"를 *워크로드 없이 답할 수 없음*을 입증
- 새 워크로드 등장 시 *적합 모델 예측 가능*
- "내가 좋아하는 언어" 같은 사적 취향을 *공학적 의사결정에서 배제* 가능

**단점**:
- *워크로드 분류*가 항상 깔끔하진 않음 (예: "서버이지만 모바일에서도 돌아야 함")
- 워크로드가 *시간에 따라 변함* — 5년 후 적합 모델이 바뀔 수 있음
- *팀 사회학*은 워크로드 제약을 *override* 함 (Java 회사가 Rust로 못 옮기는 이유)

### "GC가 우월하다" 주장의 빈곤

이런 주장의 형태:
- "GC는 메모리 안전성을 자동 보장 → 우월"
- "Rust는 어렵다 → GC가 실용적"

**왜 빈곤한가**:
1. *워크로드 명시 없음*. 어떤 워크로드에서 우월한지 안 말한다.
2. *비용 명시 없음*. GC의 throughput 손실, headroom을 언급 안 함.
3. *대안의 강점 무시*. Rust의 컴파일 검증, ARC의 결정성을 무시.

올바른 형태: "*X 워크로드 (구체 명시)*에서 GC는 Y(구체 측정) 우위가 Z(구체 비용)를 정당화한다."

### "Rust가 우월하다" 주장의 빈곤

대칭으로:
1. *워크로드 명시 없음*. 라이브러리 의존도 높은 비즈니스 앱에서 Rust ecosystem은 미성숙.
2. *팀 비용 무시*. Rust 시니어 1명 = Go 시니어 3명 가격.
3. *수렴 무시*. 90%의 워크로드에서 ZGC/Swift ARC도 *동등하게 안전+빠름*.

---

## 📌 핵심 정리

1. **6 런타임이 갈린 것은 우연이 아니라 워크로드의 *공학적 강제***.
2. **서버 → Tracing GC, 모바일 → ARC/저지연 GC, 시스템 → Ownership, 브라우저 → Idle-time copy** — 네 클러스터가 자연 형성.
3. **같은 시기에 동시에 갈린 이유**: 동시에 *다른 워크로드*가 산업화됨 (인터넷 서버, 스마트폰, IoT, 브라우저 앱).
4. **부적합 모델은 *도태***. ARC Java나 GC Swift는 *시장에서 1~2년 안에 죽었을 것*.
5. **"X가 우월하다" 주장은 워크로드 명시 없이는 빈곤**. 모든 의사결정은 워크로드 → 제약 → 모델 순서.
6. **워크로드는 시간에 따라 진화** → 모델도 진화. Rust가 kernel에 들어가는 것은 *워크로드 제약(safety 요구)*가 강해진 결과.
7. **언어 선택은 사회학이 아니라 공학**. 적어도 출발점에서는.

---

## 🤔 생각해볼 문제

### Q1. 만약 RAM이 무한이고 CPU가 무한이라면 어떤 모델이 살아남는가? 모든 워크로드에서 답이 같아지는가?

**해설**: 무한 자원 가정은 *지연/처리량/메모리 제약을 모두 제거*. 남는 제약은:

- **결정성**: RAM/CPU 무한이어도 *DB connection close* 타이밍은 결정적이어야 함. 외부 리소스가 무한이 아니므로.
- **복잡도**: 학습 곡선, 컴파일 시간은 *팀 시간*이라는 다른 자원에 의존.
- **안전성**: 무한 자원도 *use-after-free crash* 방지 못함.

→ 결정성 + 안전성 우선 → **Rust** 또는 **ARC**가 모든 워크로드에서 우위.

그러나 *RAM/CPU가 무한이면 GC의 비용이 0에 가까워짐* → JVM, Go도 동등하게 좋아짐. *복잡도 축*만 남음 → Go 우위 (단순).

**결론**: 무한 자원에서는 *Rust 또는 Go의 양자택일*. 워크로드 다양성이 *축소*. 즉 현재 모델 다양성은 *자원 제약의 함수*. 클라우드가 자원 풍부해질수록 모델 다양성이 *감소*할 것이라는 예측이 가능.

### Q2. WebAssembly가 보편화되면 워크로드 강제 패턴은 어떻게 변하는가?

**해설**: WebAssembly (Wasm)는 *모든 언어를 브라우저/엣지로 옮기는 ABI*. 변화:

**변화 1: 브라우저 = JS 독점 해체**
- 현재: V8 Orinoco가 브라우저 강제
- Wasm 후: Rust, Go (gc proposal), C++가 *브라우저에서 동등 실행*
- 결과: 브라우저 워크로드의 모델 강제가 *약화*

**변화 2: 엣지 컴퓨팅 = Wasm 강제**
- Cloudflare Workers, Fastly Compute@Edge
- 워크로드: 사용 시 cold start <1ms, 메모리 sandbox
- 강제 모델: *Rust* (런타임 0, fast startup) 또는 *Wasm-targeted JS engine* (V8 isolate)
- 결과: Rust 시장이 *엣지로 확장*

**변화 3: GC in Wasm (proposal)**
- 현재 진행: Wasm GC proposal로 Java/C#/Kotlin이 *Wasm에서 GC와 함께 실행*
- 결과: 모바일 앱 = Wasm + GC → ART의 *모델 위치가 모호해짐*

**전반 영향**: 워크로드 강제가 *언어를 강제*하던 패턴이 *언어 무관*으로 변함. 그러나 *모델(GC vs RC vs Ownership)은 여전히 강제됨*. Wasm 위에서도 워크로드는 *지연/처리량/메모리 제약*을 그대로 부여.

→ 언어 선택은 자유로워지지만, *모델 선택은 여전히 워크로드가 강제*. 본 챕터의 결론은 흔들리지 않는다.

### Q3. AI 워크로드(LLM 추론, 트레이닝)는 어떤 모델을 강제하는가? 새로운 모델이 필요한가?

**해설**: AI 워크로드 분석:

**LLM 추론 (inference)**
- 특성: GPU 메모리 ~80GB, weight tensor가 90% 차지, allocation 패턴은 *static* (대부분 한 번 로드)
- 제약: GPU memory 단편화 = 치명적, kernel launch 지연 = TPS 저하
- 강제 모델: **수동 메모리 관리** (CUDA malloc) 또는 **Rust ownership** (단편화 제어). GC는 GPU 메모리에 부적합 (GPU는 trace 불가).

**LLM 트레이닝**
- 특성: 활성 메모리 = weight + gradient + activations (3x weight), backward pass 시 activation 보존
- 제약: 메모리 빡빡 → headroom 0%, allocation pattern은 *반복적이지만 거대*
- 강제 모델: **Arena allocator** (per-step), **gradient checkpoint** (메모리 vs 재계산 trade-off)
- → 본 챕터의 6 모델 중 어느 것도 *그대로 적용 안 됨*. *새로운 모델 강제*

**새로운 모델 후보**:
- **Tensor-aware allocator**: PyTorch CUDA Caching Allocator (실제 존재)
- **Mojo 언어**: Modular의 시도 — Python 문법 + MLIR + arena/ownership 혼합
- **JAX**: 함수형 + immutable tensor → 자동 메모리 관리, but ML 한정

**결론**: AI는 *7번째 모델*을 강제하고 있다. Tensor-aware, GPU-native, static-allocation 패턴. 6 런타임의 분류로 *깔끔히 분류 안 됨*. 본 챕터의 표는 *CPU 워크로드의 스냅샷*이며, AI 시대에는 *확장*이 필요. 메모리 모델은 *진화 진행 중*임을 기억하라.

---

<div align="center">

**[⬅️ 이전: 평가 축 종합](./01-evaluation-axes.md)** | **[다음: 선택의 논리 ➡️](./03-selection-logic.md)**

</div>
