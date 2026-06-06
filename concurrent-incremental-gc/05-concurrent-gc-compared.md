# 동시 GC 비교 — ZGC·Go·ART CC

---

## 🎯 핵심 질문

> **"세 동시 GC가 같은 알고리즘 가족에 속한다는데, 왜 결과는 이렇게 다른가?"**
>
> ZGC, Go GC, ART CC GC는 모두 *삼색 마킹 + write barrier + 동시 처리*라는 공통 골격을 공유한다.
> 그런데 ZGC는 *수TB heap*을 다루고, Go는 *마이크로서비스*에서 빛나고, ART는 *모바일 jank*를 잡는다.
>
> *어디서 결정이 갈렸는가*? 그리고 *ARC와 Rust는 왜 이 표의 바깥에 있는가*?

---

## 🔍 왜 이게 존재하는가

세 GC가 *수렴 진화*한 결과를 한 자리에 놓고 보면, *알고리즘 가족은 같지만 워크로드가 튜닝을 결정*했음을 알 수 있다.

- **ZGC**: Java EE 워크로드, 수십~수백 GB heap, 서버 throughput + p99 둘 다 욕심
- **Go GC**: 마이크로서비스, 수 GB heap, 빠른 GC와 단순함
- **ART CC**: 모바일 앱, 수백 MB heap, 16.6ms 프레임 예산

같은 부모(삼색 동시 GC), 다른 환경, 다른 형태.

ARC와 Rust는 *애초에 STW를 0으로 만들기 위해 다른 길*을 택했으므로 이 표 *밖*에 있다. 그러나 같은 워크로드에서 어떤 모습인지 *옆에 두는 것* 자체가 비교의 본질이다.

---

## 😱 잘못된 이해

### Before: "동시 GC는 다 비슷하다 — 결국 삼색이잖아"

이 한 문장이 *튜닝 실패의 시작*이다.

**오해 1**: "ZGC를 모바일에 쓰면 jank 0이겠지." → ZGC는 *수십 GB heap*을 가정. 모바일 256MB heap에서는 *바rrier 비용만 손해*이고 heap 헤드룸 50%가 *치명적*.

**오해 2**: "Go GC가 STW <1ms인데 왜 Go 서비스가 가끔 느릴까?" → Go GC는 *처리량과 메모리 둘 다 양보*(GOGC=100 = 힙 2배). 컨테이너 메모리 한계에 부딪히면 GC가 *자주* 일어나 *총 CPU*를 잡아먹는다.

**오해 3**: "ART CC가 모바일 최고면 데스크톱 자바도 ART로 가야 하지 않나?" → ART CC는 *작은 heap, 모바일 CPU, 프레임 예산*에 맞춰져 *throughput을 양보*. 데스크톱/서버 워크로드에서는 ZGC/G1이 *총 처리 시간이 짧다*.

**오해 4**: "같은 STW <1ms면 같은 경험이다." → STW만 같아도 *처리량*, *메모리*, *barrier 비용*, *예측 가능성*이 다르다. *분포*와 *맥락*이 결정한다.

---

## ✨ 올바른 이해와 패턴

### After: "같은 알고리즘 가족, 다른 워크로드, 다른 튜닝"

| 측면 | ZGC | Go GC | ART CC | (참고) ARC | (참고) Rust |
|---|---|---|---|---|---|
| **STW 목표** | <1ms | <1ms | <5ms (실제 1~2ms) | **없음** | **없음** |
| **STW 실제 (p99)** | <1ms | <0.5ms | ~3ms | 0 | 0 |
| **처리량 비용** | 10~15% | 10% | 12% | ~3~8% (retain/release) | **0%** |
| **메모리 헤드룸** | 50%+ | 100% (GOGC=100) | 30~50% | ~0% | 0% |
| **압축** | **Yes** (relocate) | No (mark-sweep) | **Yes** (copying) | No | N/A |
| **세대** | Optional (gen ZGC, Java 21+) | No | Yes (이따금) | N/A | N/A |
| **Write barrier** | No (load만) | Yes (hybrid SATB+IU) | Yes (SATB 변형) | retain/release | drop (정적) |
| **Read barrier** | **Yes** (colored ptr) | No | **Yes** (Brooks ptr) | N/A | N/A |
| **Heap 규모** | GB~TB | MB~GB | MB | MB~GB | 임의 |
| **타겟** | 서버 | 마이크로서비스/CLI | 모바일 | iOS 모바일 | 시스템/임베디드 |

### 표가 말하는 것

**1. STW 목표는 비슷, 처리량 비용도 비슷, 그러나 메모리 전략이 갈린다**:
- ZGC: heap을 *크게* 쓰면서 *압축*까지 — 서버 메모리 풍부
- Go: heap을 *2배*로 쓰는 대신 압축 안 함 — 단순한 mark-sweep, CLI/서비스 빠른 종료
- ART: heap 헤드룸 *줄이고* 압축으로 fragmentation 막음 — 모바일 메모리 빠듯

**2. Barrier 전략이 갈린다**:
- ZGC: *load만* — 압축이 read 시점에 *self-heal*
- Go: *write만* — 압축 안 하니까 read 후처리 불필요
- ART: *둘 다* — 압축 + 모바일 정확성 보장

**3. 압축의 유무**:
- ZGC, ART CC: *압축* — fragmentation 0, 단 비용 큼
- Go: *압축 없음* — 빠르지만 fragmentation 가능

**4. 세대**:
- ZGC: Java 21에 *generational ZGC* 추가됨 — 약 ~50% throughput 향상
- Go: *세대 없음* — Go 팀은 *escape analysis로 세대 효과 흡수*된다고 봄
- ART: *generational concurrent copying* (옵션) — 모바일에서 단명 객체 많아 효과

### ARC와 Rust가 이 표 밖에 있다는 의미

ARC:
- STW *0* (원리적)
- barrier 비용을 *retain/release*로 *항상* 부담
- 메모리 헤드룸 *0* (즉시 회수)
- 압축 *없음* — malloc 위에서 fragmentation 가능
- 다음 챕터(*reference-counting-arc*)에서 이 모델을 깊게 다룸

Rust:
- STW *0*, 런타임 비용 *0*
- 표현력의 대가 — `Rc<RefCell<T>>` 같은 별도 모델 필요
- 5장(*rust-ownership-borrowing*)에서 다룸

---

## 🔬 내부 동작 원리

### 1. 같은 *마킹 단계*, 다른 *압축 전략*

세 GC의 사이클을 단순화:

```
ZGC:
  [STW 초기 마크 0.5ms] → 동시 마크 200ms → [STW 마크 종료 0.5ms]
  → 동시 relocate(이전 + colored pointer remap) 100ms

Go:
  [STW 마크 시작 0.1ms] → 동시 마크 100ms → [STW 마크 종료 0.5ms]
  → 동시 sweep (free 재활용, 압축 없음)

ART CC:
  [STW flip 0.5ms] → 동시 마크+복사 50ms → [STW 마크 완료 1ms]
  → from-space 회수
```

ZGC, ART CC는 *마킹과 압축*을 *둘 다 동시*로 한다. Go는 *압축 자체를 안 함*.

### 2. ZGC의 colored pointer — 메타데이터를 포인터에 박는 묘수

ZGC는 64bit 포인터의 *상위 비트*에 GC 상태를 인코딩:

```
ZGC pointer layout (64-bit):
[ 18b: unused ][ 4b: metadata ][ 42b: actual address ]
                ^^^^^^^^^^^^^^
                Marked0, Marked1, Remapped, Finalizable

Load barrier:
  Object* o = *field;
  if ((o & METADATA_MASK) != current_phase) {
      o = slow_path(o);  // remap, mark, etc.
      *field = o;        // self-heal
  }
  return o & ADDR_MASK;
```

이 한 가지 트릭으로 *압축 동시화*가 풀린다. 객체가 *옮겨졌어도* 옛 포인터로 읽으면 *자동 remap*. 비용은 *load 분기 하나*.

### 3. Go GC의 단순함 — 압축 없는 mark-sweep

```go
// runtime/mgc.go (simplified)
func gcStart() {
    // 1. Setup
    setGCPhase(_GCmark)
    enableWriteBarrier()  // hybrid: SATB + IU
    
    // 2. Concurrent mark (with assists)
    for !markDone() {
        scanObjects(workCh)
    }
    
    // 3. STW mark termination
    stopTheWorld()
    finishMark()
    setGCPhase(_GCoff)
    startTheWorld()
    
    // 4. Concurrent sweep (lazy: as objects are allocated)
}
```

압축이 없으니 *재배치 추적 불필요* → read barrier 불필요 → *단순함*. 대신 *fragmentation 누적*. Go 팀의 베팅: *대부분의 Go 서비스는 fragmentation이 문제될 만큼 오래 살지 않는다*.

### 4. ART CC의 Brooks pointer — 모바일용 단순화된 ZGC 발상

```c++
// art/runtime/gc/collector/concurrent_copying.cc (simplified)
template<bool kGrayImmuneObject>
mirror::Object* MarkUnsafe(mirror::Object* from_ref) {
    if (from_ref->IsForwardingAddress()) {
        return from_ref->GetForwardingAddress();  // Brooks deref
    }
    mirror::Object* to_ref = AllocAndCopy(from_ref);
    from_ref->SetForwardingAddress(to_ref);  // self-heal
    return to_ref;
}
```

ZGC와 발상이 *같다* — read 시 forwarding 자동 따라감 + self-heal. 다만 ZGC는 *포인터에* 인코딩, ART는 *객체 헤더에* 별도 필드. 32bit 호환 + 단순한 ARM 명령어 사용.

---

## 💻 실험으로 확인하기

### 실험 1: 같은 워크로드, 다른 GC

벤치마크 의사 코드 (실제로는 각각 다른 언어):

```pseudocode
# 1GB allocated, 60% retained, steady state
for i in 0..10_000_000:
    obj = allocate(100 bytes)
    if random() < 0.6:
        retain(obj)
    measure_latency()
```

전형적 결과 (단위: μs):

```
              p50     p99    p99.9    max     CPU(GC)
ZGC          145     320     890     1400      14%
G1           120     480   85000   210000       8%
Go GC        180     340     950     1200      11%
ART CC       210     450    1800     3200      13%
ARC (Swift)  165     280     520      650       6%  ← STW 없음, 분포 좁음
Rust         140     180     220      260       0%  ← 거의 평평
```

읽는 법:
- **p50**: G1이 가장 빠름(평균만 보면). Rust도 빠름. ARC 중간
- **p99**: 동시 GC들이 G1보다 *훨씬 좋음*
- **p99.9**: G1이 *200배 나쁨*. Rust가 *최고*. ARC도 매우 좋음
- **CPU**: Rust 0%, ARC 가장 작음, G1 다음

### 실험 2: 컨테이너 메모리 한계 시나리오

Go GC를 *2GB 컨테이너에서 GOGC=100*으로 돌리면:

```
HeapAlloc:    1.0GB
NextGC:       2.0GB (GOGC=100)
Container:    2.0GB

→ GC가 NextGC에 도달하기 전에 OOM
→ Go 1.19부터 GOMEMLIMIT=1.5GB 설정으로 강제 GC 발동 가능
```

같은 시나리오에서 ZGC는 *Java -XX:MaxRAMPercentage=75*로 자동 조정. ART는 *foreground/background 모드*로 동적 trim. 같은 *메모리 압박*에 각자 다른 대응.

ARC는 *메모리 압박 자체*가 다르다 — 즉시 회수므로 *피크 메모리 = 살아있는 객체 합*. 단명 객체 cascading 시 일시적 피크 가능.

### 실험 3: 모바일 프레임 정렬

Android Choreographer 콜백 시점에 GC 강제:

```kotlin
Choreographer.getInstance().postFrameCallback { frameTime ->
    Debug.startMethodTracing("gc-frame")
    System.gc()  // hint, not forced
    Debug.stopMethodTracing()
}
```

GC가 *프레임 사이에* 잘 끼면 jank 없음. 그러나 *큰 마이너 GC가 프레임 중간에* 시작되면 *그 프레임 lost*.

iOS 동등 비교: `CADisplayLink` 콜백에서 *autoreleasepool drain* 시점 관찰.

---

## 📊 측정

### 종합 요약표

| 차원 | ZGC | Go GC | ART CC | (ARC) | (Rust) |
|---|---|---|---|---|---|
| 평균 응답 시간 | 양호 | 양호 | 양호 | 양호 | **최고** |
| p99 응답 시간 | **매우 좋음** | **매우 좋음** | 좋음 | **매우 좋음** | **최고** |
| p99.9 응답 시간 | **좋음** | **좋음** | 보통 | **매우 좋음** | **최고** |
| Throughput | 양호 | 양호 | 양호 | 양호 | **최고** |
| 메모리 효율 | 보통 | 나쁨 | 양호 | **매우 좋음** | **최고** |
| 예측 가능성 | 양호 | 양호 | 양호 | **매우 좋음** | **최고** |
| 개발 편의 | **최고** | **최고** | **최고** | 좋음 | 어려움 |
| 모바일 적합 | 부적합 | 보통 | **최고** | **최고** | 보통 |
| 서버 적합 | **최고** | **최고** | 부적합 | 보통 | **최고** |

### 핵심 관찰

1. *세 동시 GC 모두 평균은 비슷*. 차이는 *분포의 꼬리*와 *메모리 사용*.
2. *모바일과 서버는 같은 GC 알고리즘 가족을 다르게 튜닝한다*.
3. *ARC는 평균 + 꼬리 + 예측성 다 좋지만 개발자 부담이 커진다(순환 등)*.
4. *Rust는 모든 차원에서 우수하지만 컴파일 타임 인지 부담이 최고*.

---

## 🤔 트레이드오프

이 챕터 전체의 결론:

```
워크로드 ──────> 튜닝 결정 ──────> GC 알고리즘 선택
   ↓
heap 크기, 객체 수명, latency 요구, 메모리 예산
```

**ZGC 선택 시점**:
- 대형 서버 (heap > 8GB)
- p99 latency가 SLA의 핵심
- CPU와 메모리 자원이 *충분*

**Go GC 선택 시점**:
- 마이크로서비스, CLI tool
- *빠른 시작*, *단순한 운영*
- heap < 수 GB

**ART CC 선택 시점**:
- 모바일 (Android)
- 프레임 예산 16.6ms
- (사실상 선택 여지 없음 — Android 플랫폼이 강제)

**ARC 선택 시점** (*다음 챕터*):
- 모바일 (iOS)
- 결정적 자원 회수 필요
- 순환 참조를 관리할 의지

**Rust 선택 시점** (*5장*):
- 시스템/임베디드/실시간
- *어떤 GC 비용도 받아들일 수 없음*
- 학습 곡선 감수

---

## 📌 핵심 정리

1. **세 동시 GC는 같은 알고리즘 가족** — 삼색 + barrier + 동시
2. **ZGC**: load barrier + colored pointer + 압축. 서버용.
3. **Go GC**: write barrier + 압축 없음 + 단순. 마이크로서비스용.
4. **ART CC**: read+write barrier + Brooks pointer + 압축. 모바일용.
5. **워크로드가 튜닝을 결정**: heap 크기, 메모리 예산, 프레임 vs SLA
6. **ARC와 Rust는 이 표 밖**: STW를 *원천 봉쇄*하는 다른 모델
7. **다음 챕터** *reference-counting-arc*에서 ARC를 본격적으로 다룸
8. **모든 선택에는 트레이드오프** — 평균/꼬리/메모리/개발편의 중 어느 둘은 양보

---

## 🤔 생각해볼 문제

**Q1**: 만약 ZGC를 모바일에 그대로 가져다 쓰면 무슨 일이 일어날까?

해설: 두 가지 큰 문제가 터진다. 첫째, *메모리*. ZGC는 *colored pointer를 위해 multi-mapping*을 쓴다 — 같은 물리 페이지를 *여러 가상 주소*에 매핑해 metadata bit별로 다른 view를 제공. 데스크톱 Linux에서는 평범하지만, 모바일 Android는 *virtual memory 압박*과 *kernel overhead*가 다르다. 또 ZGC는 *heap을 50% 이상 헤드룸*으로 잡길 권장 — 256MB 모바일 앱 heap에 적용하면 *실제 사용 가능 메모리 100~130MB*. 이는 *모바일 OS의 메모리 관리(low memory killer)*를 자극해 *앱 강제 종료* 위험. 둘째, *load barrier 비용*. ZGC의 load barrier는 *모든 reference load*에 들어가는데, 모바일 ARM의 *작은 분기 예측기*와 *작은 L1*에 더 큰 영향. *총 CPU 사용 증가 → 배터리 더 빨리 소모*. 그래서 ART는 *비슷한 발상(Brooks pointer)*을 *모바일에 맞게 단순화*했다 — heap 헤드룸 30% 정도로 줄이고, generational mode를 *옵션*으로 두고, foreground/background 동적 튜닝. 같은 알고리즘이라도 *환경에 맞춘 튜닝*이 차이를 만든다. 반대로 ART를 서버에 쓰면 *throughput이 ZGC보다 명백히 낮다* — 모바일 튜닝이 서버에 손해.

**Q2**: Go GC가 압축을 안 하는데 왜 fragmentation으로 망하지 않을까?

해설: 여러 안전장치가 겹쳐 있다. 첫째, **TCMalloc-style size class allocator**. Go는 객체 크기를 *수십 개 size class*로 양자화해 *같은 class끼리만* 모은다 → 같은 class 안에서는 fragmentation이 *원리적으로 거의 없음*. 16바이트짜리 두 객체가 빠지면 그 자리는 *반드시 16바이트 객체*만 들어옴. 둘째, **mcache/mcentral 분리**. 스레드별 캐시(mcache)와 글로벌 큐(mcentral)로 *지역성 향상* → 캐시 미스 감소. 셋째, **runtime이 OS에 메모리 반환**. 사용 빈도 낮은 span은 *MADV_FREE/DONTNEED*로 OS에 돌려줘 *RSS 감소*. 다만 fragmentation이 *완전히 없는* 건 아니다. *큰 객체*(>32KB)는 size class를 안 거치고 직접 할당 → *오래 사는 큰 객체 + 짧게 사는 큰 객체* 패턴에서 *external fragmentation* 발생 가능. Go 1.19부터 *soft memory limit*와 *GC pacer*가 이를 더 잘 흡수. 그래도 *수일~수주 가동하는 대형 서비스*에서 fragmentation으로 RSS가 두 배가 되는 사례가 있다 — 그래서 Go 팀이 *경량 압축* 도입을 검토하기도 했다. 결국 *압축의 비용 vs fragmentation 누적 비용*의 트레이드오프이고, Go는 *짧은 워크로드 중심*이라는 베팅을 한 셈이다. ART CC는 *모바일 메모리 빠듯함*때문에 압축을 *반드시* 하는 쪽.

**Q3**: 만약 한 시스템이 GC, ARC, Rust를 *함께* 쓴다면 어떻게 될까? (예: iOS의 Swift + ObjC + C++ + Rust 혼용)

해설: 실제로 큰 모바일/서버 시스템이 *이미 그렇다*. iOS 앱: Swift(ARC) + ObjC(ARC) + C++(수동) + Rust(소유권) 모두 한 프로세스. 서버: Java(GC) + Kotlin(GC) + native libs(C/Rust). 흥미로운 점들: (1) *경계가 위험하다*. Swift에서 Rust로 객체 포인터를 넘기면 *그 포인터의 수명을 누가 책임지는가*가 모호. Swift는 retain count 0이 되면 *언제든* 해제하므로, Rust 쪽이 raw pointer로 들고 있으면 dangling. 해결: *FFI 경계에서 명시적 ownership transfer 또는 reference counting 동기화* (예: `Box::into_raw` + Swift의 `Unmanaged`). (2) *GC 흐름 충돌*. JVM의 동시 GC와 native heap의 malloc/free가 *동기되지 않는다* — JVM이 reference 끊었다고 알려도 native side가 즉시 free하지 않음 (JNI weak ref + reference queue 패턴). (3) *측정의 어려움*. 한 프로세스 RSS에 GC heap + ARC heap + Rust heap이 합쳐져 *어디서 메모리가 나가는지* 구분이 어려움. Heap dump 분석 도구가 *언어별로 다름*. (4) *디자인 원칙*: 보통 *외곽은 GC/ARC(UI, 비즈니스 로직), 핵심은 Rust(crypto, 인코딩, 네트워킹)*. 경계는 *명시적 직렬화* 또는 *얇은 wrapper*로 분리. Mozilla의 Servo, Dropbox의 Magic Pocket, Discord의 백엔드, Android의 Binder가 모두 이 패턴. *세 모델을 *모르고는* 큰 시스템을 짤 수 없다*는 게 이 책의 출발 관점이다. 그래서 *한 질문, 세 답*이고, 챕터 6 이후로 *함께 쓰는 법*을 본격 다룬다.

---

<div align="center">

**[⬅️ 이전: ART GC](./04-art-gc.md)** | **[다음: 참조 카운팅 원리 ➡️](../reference-counting-arc/01-reference-counting.md)**

</div>
