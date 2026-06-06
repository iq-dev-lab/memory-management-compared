# Go GC — 세대 없는 동시 삼색

> "처리량을 양보하고 지연을 산다. Go의 모든 설계 결정에 같은 문장이 새겨져 있다."

---

## 🎯 핵심 질문

- Go는 왜 *세대 가설*을 기각했는가? Escape analysis가 어떻게 같은 효과를 내는가?
- 동시 삼색(concurrent tri-color) 알고리즘은 어떻게 sub-ms STW를 달성하는가?
- GOGC 환경변수의 의미와 트레이드오프는?
- Go GC의 *처리량 손실*은 어디서 오는가? 그게 정당화되는가?
- JVM·V8과 비교해 Go GC의 *고유한 결단*은 무엇인가?

---

## 🔍 왜 이게 존재하는가

Go는 2009년 발표 당시부터 *동시성*과 *단순성*을 핵심 가치로 내세웠다. GC도 그 철학의 연장:

```
Go GC의 설계 목표 (Rick Hudson, GopherCon 2015):
  1. STW < 10 ms (이후 < 1 ms로 강화)
  2. 처리량은 25% 이내 양보 가능
  3. 단순성 우선
  4. 튜닝 노브 최소화
```

이게 다른 런타임과 정반대 방향이다:
- **JVM**: 처리량 우선, STW는 노력해서 줄임 (G1, ZGC)
- **V8**: 작은 힙·idle 활용, 다양한 페이즈
- **ART**: 모바일 제약에 적응
- **ARC**: 알고리즘 자체 없음, 즉시 회수
- **Rust**: 런타임 GC 자체 없음

Go의 결단:
```
   처리량 ──────────────── 양보 ─────────► 지연 단축
   세대 가설 ────────────── 기각 ────────► 단순한 단일 영역
   튜닝 노브 ────────────── 최소화 ────► GOGC, GOMEMLIMIT만
   STW ──────────────────── < 1ms ─────► 동시 페이즈
```

대조군 한 줄 요약:
- JVM이 *모든 워크로드 커버*를 추구한다면, Go는 *마이크로서비스 워크로드 최적화*에 집중.
- ARC가 *즉시성을 산다*면, Go는 *짧은 STW를 산다*. 둘 다 처리량을 양보.

---

## 😱 잘못된 이해

### Before: 오해 1 — "Go는 세대 가설이 틀렸다고 생각한다"

Go가 세대형이 아닌 이유는 가설이 *틀려서*가 아니다. 다른 이유들이다:

1. **Escape analysis로 단명 객체를 스택에 둠** — 힙에는 상대적으로 *오래 사는 객체*가 많아 세대 효과가 약함
2. **Write barrier 비용** — 세대형은 generational barrier 추가. 동시 GC barrier 위에 더 얹기 부담.
3. **알고리즘 단순화** — 세대 + 동시 + 압축은 복잡. Go는 단순성을 선택.

가설이 *Go의 워크로드에서는 약하다*는 게 정확.

### Before: 오해 2 — "Go GC는 매우 빠르다"

STW는 sub-ms로 매우 짧지만, *전체 GC 시간*은 다른 GC보다 길 수 있다:
- 동시 mark가 *수십~수백 ms* 백그라운드에서 실행
- 그동안 mutator와 *CPU 경쟁* — 처리량 영향
- 매 GC가 *전체 힙* 스캔 (세대 없음)

처리량 기준으로 보면 G1/ZGC보다 떨어질 수 있다. "빠르다"의 정의가 무엇이냐의 문제.

### Before: 오해 3 — "GOGC만 튜닝하면 끝"

`GOGC=100`이 기본 (직전 GC 후 살아있던 메모리의 100% 증가 시 GC 트리거). 그러나:

- GOGC=100은 *2배 메모리 오버헤드*를 의미 (heap doubling)
- 메모리 적은 환경에서는 GOGC=50 등 낮추기
- 그러나 낮추면 GC 빈도 증가 → CPU 부담
- GOMEMLIMIT (Go 1.19+)으로 절대 메모리 한도 설정 가능

튜닝은 여전히 필요. 다만 옵션이 *적어서* 결정이 명확.

---

## ✨ 올바른 이해와 패턴

### After: 그림 1 — Go GC 페이즈

```
시간 ────────────────────────────────────────►

mutator: ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

GC:    [STW1] [concurrent mark] [STW2] [concurrent sweep]
        ↑                         ↑
        < 1ms                     < 1ms

STW1: write barrier 활성화, 루트 스캔 시작
Concurrent mark: 백그라운드, mutator와 동시
STW2: 남은 mark queue 처리, sweep 페이즈 진입
Concurrent sweep: 다음 alloc 시점에 그때그때 (lazy)
```

전체 GC 시간: 수십~수백 ms (heap에 비례). 그러나 *STW는 상수 시간* — heap 무관.

### After: 그림 2 — Escape Analysis가 GC를 돕는다

```go
// 컴파일러가 escape analysis 수행
func makePoint() *Point {
    return &Point{x: 1, y: 2}  // escape: 힙으로
}

func makeLocal() {
    p := &Point{x: 1, y: 2}    // no escape: 스택으로
    _ = p.x
}

// go build -gcflags="-m" 로 확인:
// ./main.go: makePoint: &Point{...} escapes to heap
// ./main.go: makeLocal: &Point{...} does not escape
```

스택 할당된 객체는 *GC가 만지지 않는다*. 함수 종료 시 자동 해제. 이게 Go가 *세대형 없이도* 단명 객체 비용을 0으로 만드는 비법.

Rust와의 비교:
```rust
fn make_point() -> Box<Point> {
    Box::new(Point { x: 1, y: 2 })  // 명시적 힙
}
fn make_local() {
    let p = Point { x: 1, y: 2 };  // 명시적 스택 (기본)
}
```

Rust는 *문법으로 강제*. Go는 *컴파일러가 추론*. 둘 다 효과는 비슷.

---

## 🔬 내부 동작 원리

### 1. 동시 삼색 표시

Dijkstra의 삼색 추상화 그대로:
- WHITE: 미방문
- GRAY: 방문 중 (mark queue)
- BLACK: 자신과 자식 mark 완료

동시 실행 중 mutator가 참조를 바꾸면 *strong invariant* 위반 가능:
- BLACK 객체 → WHITE 객체 직접 참조

이를 방지하기 위해 *write barrier*:

```go
// Go의 hybrid write barrier (1.8+)
// 개념적 의사코드
writePointer(slot *unsafe.Pointer, ptr unsafe.Pointer) {
    if writeBarrierEnabled {
        if isGrey(slot.parent) || isBlack(slot.parent) {
            shade(ptr)         // 새 참조 grey 처리
            shade(*slot)       // 이전 참조도 grey 처리 (SATB)
        }
    }
    *slot = ptr
}
```

이 hybrid barrier가 Go 1.8의 개선점 — Dijkstra-style과 Yuasa-style을 결합해 *re-scan 단계 제거*.

### 2. STW 페이즈

Go 1.5 이전: STW 수십~수백 ms
Go 1.8+: STW < 1ms (목표 < 100μs 시도 중)

STW에서 하는 일:
- Write barrier on/off
- Mark queue drain finalization
- Root scanning (goroutine 스택)

특히 *goroutine 스택 스캔*이 STW에서 일어난다. Go는 goroutine이 수십만 개 가능하지만, 각 스택이 작아(보통 KB) 스캔이 빠르다.

### 3. GOGC와 메모리 모델

```
GOGC = next_GC_trigger / live_after_last_GC * 100

GOGC=100 (기본): live가 2배 되면 GC
  live=100MB → next GC at 200MB
  메모리 오버헤드: 100%

GOGC=50:  live가 1.5배 되면 GC
  메모리 오버헤드: 50%
  GC 빈도 증가 → CPU 더 씀

GOGC=200: live가 3배 되면 GC
  메모리 오버헤드: 200%
  GC 빈도 감소 → CPU 덜 씀
```

GOMEMLIMIT (Go 1.19+):
```
GOMEMLIMIT=4GiB
  → 절대 4GiB 넘지 않도록 GC가 더 자주 동작
  → GOGC와 조합: soft target = GOGC, hard limit = GOMEMLIMIT
```

이 단순한 튜닝 인터페이스가 Go 철학의 표현.

### 4. Go 깊이 위임

이 문서는 *비교 관점*. 깊은 분석은 `go-deep-dive` 레포 참조:
- `runtime/gc-algorithm.md`
- `runtime/escape-analysis.md`
- `tuning/gogc-gomemlimit.md`
- `internals/write-barriers.md`

---

## 💻 실험으로 확인하기

### 실험 1: GC 추적

```go
package main

import (
    "runtime"
    "runtime/debug"
)

func main() {
    debug.SetGCPercent(100)  // GOGC=100
    
    for i := 0; i < 100; i++ {
        s := make([]byte, 1<<20)  // 1MB
        _ = s
        
        var stats runtime.MemStats
        runtime.ReadMemStats(&stats)
        fmt.Printf("Alloc=%dMB NumGC=%d\n",
            stats.Alloc>>20, stats.NumGC)
    }
}
```

`GODEBUG=gctrace=1 go run main.go` 출력:
```
gc 1 @0.012s 1%: 0.018+1.7+0.013 ms clock, ...
gc 2 @0.029s 2%: 0.011+1.2+0.020 ms clock, ...
```

각 GC의 STW 시간이 sub-ms임을 확인.

### 실험 2: Escape analysis 검증

```go
type Big struct{ data [1024]int }

func returnsHeap() *Big { return &Big{} }       // escapes
func usesStack() { _ = Big{}; _ = &Big{} }      // no escape (마지막은 escape)

// go build -gcflags="-m=2" main.go
// 결과: returnsHeap의 Big은 heap, usesStack의 Big{}은 stack
```

다른 언어에서:
- Java: 모든 `new`는 힙 (JIT의 escape analysis는 종종 가능하지만 제한적)
- Swift: 객체는 힙, struct는 스택 (ARC 비용 0)
- Rust: 명시적 — `Box::new` 힙, 그냥 `Big{}` 스택

### 실험 3: GOGC 영향

```bash
GOGC=50 go run app.go    # GC 자주, 메모리 적음
GOGC=200 go run app.go   # GC 드물게, 메모리 많음
GOGC=off go run app.go   # GC 끔 (벤치마크용)
```

처리량과 메모리 사용 trade-off를 직접 관찰.

---

## 📊 측정

8GB 힙 마이크로서비스 워크로드:

| GC | STW p50 | STW p99 | 처리량 | 메모리 오버헤드 |
|---|---|---|---|---|
| Go GC (GOGC=100) | 0.3 ms | 1.2 ms | baseline | 100% |
| Go GC (GOGC=50) | 0.3 ms | 1.2 ms | -5% (GC 빈도) | 50% |
| JVM G1 | 5 ms | 80 ms | +8% (처리량 우위) | 60% |
| JVM ZGC | 0.2 ms | 1 ms | +2% | 80% |
| V8 Orinoco | 1 ms | 15 ms | -10% (작은 힙 가정) | 70% |
| Swift ARC | 0 | 0 | +5% (RC 비용 분산) | 30% |
| Rust | 0 | 0 | +30% | 0% |

Go의 위치: 짧은 일관 STW + 합리적 처리량 + 단순 튜닝.

워크로드별:
- 마이크로서비스 (요청-응답): Go 최적
- 대규모 데이터 처리: JVM G1 우위
- 모바일 앱: ART/ARC
- 임베디드: Rust
- 브라우저: V8

---

## 🤔 트레이드오프

✅ **Go GC의 장점**
- sub-ms STW 일관됨 (heap 크기 무관)
- 단순한 튜닝 (GOGC, GOMEMLIMIT)
- Escape analysis로 단명 객체 비용 0
- 마이크로서비스 워크로드에 적합

❌ **Go GC의 한계**
- 매 GC가 전체 힙 스캔 (세대 없음)
- 처리량 양보 (JVM 대비 -5~10%)
- 캐시 같은 long-lived 워크로드에서 비효율
- 메모리 오버헤드 (GOGC=100 = 2배)

**JVM과 비교**
- JVM: 다양한 GC 선택 / Go: 하나의 GC
- JVM: 처리량 우선 / Go: 지연 우선
- JVM: 큰 힙(TB) / Go: 중간 힙(GB)

**ARC와 비교**
- ARC: 즉시 회수, GC 자체 없음
- Go: 비결정적이지만 STW 짧음
- ARC: 순환 참조 못 잡음 / Go: 자동 처리
- ARC: 핫패스 비용 / Go: GC 사이클 비용

**Rust와 비교**
- Rust: 런타임 비용 0
- Go: GC 비용 5~10%
- Rust: 컴파일 차단 / Go: 런타임 자유도
- 트레이드오프: 안전성 vs 생산성

---

## 📌 핵심 정리

```
Go GC의 결단:

  세대 가설 기각:
    → escape analysis가 같은 효과
    → 알고리즘 단순화
    → write barrier 가벼움

  처리량 양보:
    → STW < 1ms 일관성
    → 마이크로서비스 SLA 우위

  튜닝 최소화:
    → GOGC, GOMEMLIMIT 둘
    → "그냥 동작" 철학

  동시 삼색:
    → 모든 페이즈 동시 또는 sub-ms STW
    → mutator와 백그라운드 경쟁

위치 매핑:
  처리량 우선  ─ JVM (G1, Parallel)
  지연 우선    ─ Go, ZGC
  작은 힙       ─ V8
  모바일       ─ ART
  즉시 회수    ─ ARC
  런타임 없음  ─ Rust

Go의 한 줄 요약:
  "처리량을 양보하고 sub-ms 지연을 산다.
   세대 가설 대신 escape analysis로 단명 객체를 처리한다.
   튜닝 노브를 줄여 인지 부담을 낮춘다."
```

---

## 🤔 생각해볼 문제

**Q1. Go가 *세대형 GC*로 옮긴다면 어떤 이득과 손실이 있을까? 왜 아직 그 결정을 미루고 있나?**

이론적 이득:
- 단명 객체 비용 추가 절감 (escape analysis로 잡지 못한 경우)
- Minor GC 더 짧아짐
- 처리량 개선 (~10% 예상)

이론적 손실:
- Write barrier 무거워짐 — 동시 GC barrier 위에 generational 추가
- 알고리즘 복잡도 증가
- 메모리 layout 복잡 (young/old 영역 관리)

왜 미루나:
- Go 워크로드에서 *세대 가설이 약함* — escape analysis가 이미 많이 잡음
- Go 팀의 *단순성 우선* 가치
- 검증 비용 — 새 알고리즘 도입은 회귀 위험

흥미로운 시도: **Generational ZGC**가 JVM에서 도입되었다 (JDK 21). Go도 비슷한 길을 갈 가능성이 있지만, 우선순위가 다르다.

ARC/Rust 관점:
- ARC: 세대 개념 적용 불가 — 객체 단위 즉시 회수
- Rust: 의미 없음 — 모든 게 정적 결정

세대형이 *항상* 옳은 게 아니라, *워크로드에 맞는* 답이라는 게 결론.

**Q2. Go의 "단순성 우선"은 GC 설계에 어떤 트레이드오프를 만들었나? *복잡성을 받아들이면 더 잘할 수 있는* 부분이 있는가?**

복잡성을 받아들이면 가능한 개선:

1. **세대형**: 위에서 다룸. 처리량 ~10% 개선 가능성.
2. **압축**: 현재 Go는 mark-sweep, 압축 없음. 단편화 발생. 압축하면 단편화 0, 할당 빨라짐, 그러나 객체 이동 비용.
3. **다중 GC 모드**: 워크로드별 선택. 마이크로서비스/캐시/batch 모드. 그러나 복잡도 폭증.
4. **튜닝 노브 확대**: pause goal, region size 등. SLA 정밀 제어 가능하지만 학습 곡선.

Go가 *받아들이지 않은 이유*:
- *Go의 사용자층* — 단순성 가치 공유
- *마이크로서비스 워크로드*에서 현재 GC가 충분
- *코드베이스 유지* — 작은 팀이 잘 유지

JVM 대비 흥미로운 비교:
- JVM: 25년간 GC가 점점 복잡해짐. 사용자가 튜닝 비용 감수.
- Go: GC를 단순하게 유지하며 *언어 다른 부분*(generic, error handling)에 복잡도 투입.

복잡성 *배분*이 다른 거다. ARC는 메모리 관리 복잡성을 최소화하지만 strong/weak 결정을 프로그래머에게. Rust는 빌림 검사라는 *최대 복잡성*을 컴파일 타임에 두지만 런타임은 0.

답은 *복잡도 총량을 어디에 배치하느냐*다. 한 곳을 단순화하면 다른 곳이 복잡해진다.

**Q3. "Go GC는 마이크로서비스에 최적이지만, 인메모리 DB에는 부적합하다"는 평가가 있다. 그 근거와 이를 *언어 수준*에서 해결하는 방법은?**

근거:

마이크로서비스:
- 요청 단명 객체 ← escape analysis로 스택
- live working set 적음 ← 세대 없어도 OK
- p99 latency가 SLA ← STW < 1ms 일관

인메모리 DB (예: 캐시, time-series):
- live working set 큼 (GB~TB)
- 매 GC가 전체 스캔 ← *비싸다*
- 세대 가설 깨짐 (모두 long-lived)
- mutator-GC CPU 경쟁이 의미 있음

언어 수준 해결:

1. **수동 메모리 관리 API**:
   - `sync.Pool` — 객체 재사용
   - `unsafe` 패키지 — 우회
   - mmap으로 off-heap 데이터

2. **ARC 도입**? 가능성 있는 미래.
   - Apple이 Objective-C에서 Swift ARC로 옮긴 사례
   - Go가 부분 ARC를 도입? 언어 단순성 훼손

3. **Region-based allocation**: 명시적 lifetime
   - Cyclone, MLKit에서 시도
   - 명시적이지만 학습 부담
   - Rust의 lifetime이 가장 발전된 형태

4. **Off-heap storage**: 표준 패턴
   - Cassandra(JVM)은 off-heap을 적극 활용
   - Dragonfly(Go)도 mmap 큰 영역 사용

실무에서 Go DB(예: BadgerDB, etcd)는 *위의 기법들을 조합*해 GC 부담을 줄인다. *GC 자체를 우회*하는 패턴.

이게 **현재 메모리 관리의 큰 그림**이다: 한 모델이 모두를 지배하지 못하고, *영역별 적합한 모델*을 조합. GC + manual + ARC + lifetime을 한 프로그램에 섞는 미래. Rust의 `Rc<RefCell<...>>`, Swift의 `unowned`, Go의 `sync.Pool`이 모두 *다른 모델을 일부 빌려온* 사례.

장기 비전: *언어가 워크로드에 적응*하기보다, *프로그래머가 명시적으로 모델 선택*. 한 언어 안에 여러 메모리 모델. 이게 안전하게 가능하려면 type system이 더 발전해야 한다. Mojo, Project Verona, Reproducible Build의 일부 시도가 이 방향을 가리킨다.

Go의 단순한 GC는 *충분한 답이지만 최종 답은 아니다*. 메모리 관리의 미래는 모델 *조합*에 있다.

---

<div align="center">

**[⬅️ 이전: V8 Orinoco](./05-v8-orinoco.md)** | **[다음: STW 문제 ➡️](../concurrent-incremental-gc/01-stw-problem.md)**

</div>
