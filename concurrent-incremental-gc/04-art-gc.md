# ART GC — 모바일 jank 0의 추구

---

## 🎯 핵심 질문

> **"한 프레임 16.6ms 안에 GC까지 끝낼 수 있을까?"**
>
> Android의 ART(Android Runtime)는 *모바일 GC라는 가장 잔인한 무대*에 서 있다.
> 배터리는 적고, 코어는 약하고, 메모리는 빠듯하고, 사용자는 60(또는 90, 120)fps를 기대한다.
> 게다가 *경쟁자는 iOS의 ARC* — 본질적으로 STW 0의 다른 답.
>
> ART CC(Concurrent Copying) GC가 *어떻게 이 무대를 견디는가*, 그리고 *iOS ARC와 어디서 갈라지는가*?

---

## 🔍 왜 이게 존재하는가

Android는 2008년 시작했을 때 Dalvik VM의 *mark-sweep STW* GC를 썼다. 한 번 멈추면 200~300ms — 게임이 끊기고 스크롤이 튀었다. 2014년 ART로 전환하면서 GC도 *동시·증분*으로 재설계, 2018년경 **Concurrent Copying(CC) GC**가 기본이 됐다.

CC GC의 *설계 제약*:
- **16.6ms 프레임 예산** (60fps 기준, 120fps는 8.3ms)
- **3~8 코어, 모바일 CPU** (대형 코어 vs 효율 코어 비대칭)
- **2~12GB 시스템 메모리** (heap은 보통 256MB~2GB)
- **배터리 민감** — 백그라운드 GC도 절전해야 함

세 가지 *경쟁 모델*과의 위치:
- **vs iOS ARC**: ARC는 *프레임 동기 + 결정적 분산*. ART는 *동시 GC + jank 최소화*. 둘 다 모바일이지만 *정반대 전략*.
- **vs ZGC**: 같은 동시 압축이지만 ART는 *모바일 CPU/메모리 절약* 튜닝. ZGC는 *서버 대규모 힙*.
- **vs Go GC**: 비슷한 STW 목표, 다른 알고리즘(Go는 mark-sweep, ART는 copying).

---

## 😱 잘못된 이해

### Before: "Android는 그냥 JVM과 비슷한 GC를 쓴다"

자주 보는 오해들:

**오해 1**: "ART = JVM 미니 버전."
실제로는 *완전히 다른 GC 아키텍처*다. JVM HotSpot의 G1/ZGC는 *대형 heap*과 *throughput 우선*. ART CC는 *작은 heap + jank 최소화* 우선. 알고리즘(copying vs region-based mark-sweep), 메모리 레이아웃, barrier 종류가 모두 다르다.

**오해 2**: "ART는 Dalvik과 같이 stop-the-world다."
2014년 ART 등장 초기엔 일부 맞았지만, *2018년 CC GC*부터는 동시 압축이 기본이다. STW는 *1~2ms*에 가깝다.

**오해 3**: "iOS가 GC 없으니까 무조건 더 빠르다."
ARC는 STW가 없지만 *retain/release 평균 비용*이 GC barrier보다 무겁다. 거대 객체 그래프 해제 시 *결정적이지만 길* 수 있는 cascading release가 발생한다(예: 큰 컬렉션 화면을 닫을 때). ART CC GC는 *그런 순간을 분산*시키는 게 유리할 수 있다.

**오해 4**: "GC가 그냥 백그라운드에서 돌면 jank 없다."
백그라운드 GC도 *L2/L3 캐시 워밍 손상*, *메모리 대역폭 경쟁*, *CPU 코어 점유*로 UI 스레드 성능에 간접 영향. 그래서 ART는 *foreground/background GC 모드*를 분리하고 *CPU governor와 협력*한다.

---

## ✨ 올바른 이해와 패턴

### After: "ART CC GC는 *16.6ms 프레임 예산 안에 모든 GC 작업이 들어가는* 설계"

핵심 아이디어:

```
1) STW를 1~2ms로 압축 (frame budget의 10% 미만)
2) 압축(copying)을 *동시*로 — read barrier (Brooks pointer)
3) Large objects는 따로 — Large Object Space (LOS)
4) 화면 비활성 시 더 적극적인 GC, 활성 시 보수적
```

### Concurrent Copying의 흐름

```
[Frame N]
  Mutator runs       . . . . . . . . . .
  GC initial mark    [ ] STW ~0.5ms
  GC concurrent mark             . . . . . . . . . . . (병렬)
  GC concurrent copy                         . . . . . . . (병렬)
  GC mark complete   [ ] STW ~1ms
[Frame N+1] (UI continues smoothly)
```

뮤테이터와 GC는 거의 항상 *병렬*로 실행된다. STW 단계는 *프레임 시작 직후* 또는 *프레임 종료 직전*에 끼워 넣어 *실제 렌더링과 충돌 최소화*.

### iOS ARC와의 대조

| 측면 | ART CC GC | iOS ARC |
|---|---|---|
| 핵심 메커니즘 | 동시 추적 + 압축 | 컴파일러 자동 retain/release |
| STW | 1~2ms | **없음** |
| 프레임 정렬 | GC가 프레임 사이에 끼움 | 자연스럽게 분산 |
| 거대 객체 해제 | LOS, 점진적 | cascading, 즉시 |
| 메모리 효율 | heap 1.3~1.5x 필요 | 거의 1:1 |
| 순환 처리 | 자동 | 수동 (weak) |
| 압축 | 가능 (copying) | 없음 (fragmentation 가능) |

iOS는 *모든 책임을 컴파일러와 프로그래머에게* 분산. ART는 *런타임이 jank를 흡수*한다. 같은 문제, 정반대 답.

> 자세한 ART 내부 구조는 **android-runtime-deep-dive** 챕터에 양보. 여기서는 *비교적 위치*에 집중한다.

---

## 🔬 내부 동작 원리

### 1. Brooks Pointer — Read Barrier로 동시 압축

ART CC GC의 *핵심 장치*는 모든 객체 헤더 첫 워드에 들어가는 **forwarding pointer**다:

```
class Object {
    HeapReference<Class> klass;    // type info
    uint32_t lock_word;            // lock + hash
    HeapReference<Object> forwarding_; // Brooks pointer  ← 핵심
    // ... fields
};
```

`forwarding_`는 평소 `this` 자기 자신을 가리킨다. GC가 객체를 *새 위치*로 복사하면 `forwarding_`를 *새 주소로 갱신*한다.

Read barrier:
```c
Object* load_with_read_barrier(Object** field) {
    Object* ref = *field;
    if (ref != nullptr) {
        ref = ref->forwarding_;   // self-heal to new location
    }
    return ref;
}
```

모든 객체 읽기가 *간접 점프*를 통과한다 — 동시 압축이 *완전히 동시*가 된다.

비용: 매 read에 *추가 메모리 접근 1회*. ARM에서 *3~5 사이클*. 다만 forwarding이 *자기 자신*이면 캐시에 같은 라인 → 거의 free.

ZGC는 *비슷한 발상*을 다르게 푼다 — colored pointer(64bit 포인터의 상위 비트). ART는 32bit 호환을 위해 *별도 필드*를 둠.

### 2. 메모리 레이아웃 — Bump Pointer Space + Large Object Space

```
Heap:
  [ Bump Pointer Space (BPS) ]
    - copying 대상
    - allocation = pointer bump (매우 빠름)
    - GC가 압축

  [ Large Object Space (LOS) ]
    - 12KB 이상 객체
    - mmap 기반, 압축 안 함
    - mark-sweep으로 별도 회수

  [ Image Space ]
    - boot.art, AOT 컴파일된 클래스
    - 절대 회수 안 함
```

큰 객체를 따로 두는 이유: *복사 비용이 큼*. 4MB Bitmap을 매 GC마다 복사하면 jank 발생. LOS는 *원래 자리에* 두고 마킹·회수만.

ARC는 모든 객체가 *malloc/free* 위에 있어 자동 분리가 없다. 큰 배열은 그냥 큰 malloc이고, 해제도 그냥 free.

### 3. Foreground vs Background GC

```
사용자 화면 켜짐 (foreground):
  - GC 보수적: 가능하면 마이너만
  - STW 최소화 우선
  - heap 더 사용해도 됨

화면 꺼짐 (background):
  - 적극적 압축
  - heap 크기 축소 (trimNative)
  - 메모리 반환 → OS가 다른 앱에 줌
```

`ActivityManager`가 *앱 상태*를 ART에 알려준다. ART가 *튜닝 자체를 동적으로* 바꾼다.

iOS ARC는 *이런 단계 구분이 없다* — 항상 똑같이 동작. 대신 iOS는 *메모리 부족 시 OS가 앱 강제 종료*하는 모델로 대응.

---

## 💻 실험으로 확인하기

### 실험 1: ART GC 로그 추적

```bash
# Enable verbose GC logging
adb shell setprop dalvik.vm.gctype "concurrent_copying"
adb logcat -s art:V

# Typical output during normal app use:
art : Background concurrent copying GC freed 12345(789KB) AllocSpace objects,
       0(0B) LOS objects, 50% free, 12MB/24MB, paused 1.2ms total 145ms
```

읽는 법:
- `concurrent copying` = CC GC 알고리즘
- `paused 1.2ms` = 총 STW 시간 (목표: 16.6ms 미만, 실제 1~2ms)
- `total 145ms` = 동시 작업까지 포함 wall time (괜찮음 — 백그라운드)
- `12MB/24MB` = 사용량/heap 크기

### 실험 2: Systrace로 GC와 프레임 관계 보기

```bash
adb shell perfetto -c trace_config.txt -o trace.pftrace
# Or use Android Studio Profiler

# Look for:
# - GC events on RenderThread
# - Frame deadlines (16.6ms vertical bars)
# - Whether GC STW overlaps a frame
```

전형적 관찰:
```
Frame 1: [render: 8ms ]  [free: 8.6ms]
Frame 2: [render: 7ms ][GC STW: 1.2ms][free: 8.4ms]   ← 정상
Frame 3: [render: 10ms][GC STW: 8ms ]                  ← jank! 18ms
```

Frame 3 같은 일이 자주 일어나면 사용자가 *툭* 끊김을 본다. ART가 *피하려고* GC 스케줄을 *프레임 사이*에 맞춘다.

### 실험 3: ARC와 비교 — iOS 동등 워크로드

iOS Instruments → Allocations + Time Profiler:

```
Heavy allocation workload:
  iOS ARC:
    - No STW
    - retain/release overhead: ~8% CPU
    - cascading release on view dismiss: 12ms one-shot
  Android ART CC:
    - STW: 1.2ms (per cycle)
    - Total GC CPU: ~12%
    - No cascading — work spread across multiple cycles
```

같은 워크로드에서 iOS는 *집중된 짧은 멈춤*, Android는 *분산된 잦은 멈춤*을 본다. 어느 쪽이 좋은지는 *프레임 정렬 여부*에 달려 있다.

---

## 📊 측정

| 항목 | ART CC GC | ZGC | Go GC | iOS ARC |
|---|---|---|---|---|
| 평균 STW | 1~2ms | <1ms | <0.5ms | **0** |
| 최대 STW | 3~5ms | <2ms | <1ms | **0** |
| 압축 | Yes (copying) | Yes (relocate) | No | **N/A** |
| 세대 | Yes (가끔) | Optional (gen ZGC) | No | **N/A** |
| Read barrier | Yes (Brooks) | Yes (colored) | No | **N/A** |
| Write barrier | Yes (CMS-style) | No (load only) | Yes (hybrid) | **retain/release** |
| Heap 헤드룸 | 30~50% | 50%+ | 100% (GOGC=100) | 0% |
| 모바일 적합 | **매우 적합** | 부적합 (메모리 큼) | 보통 | **매우 적합** |
| 서버 적합 | 부적합 | **매우 적합** | **매우 적합** | 부적합 |

핵심 관찰: ART는 *모바일 제약*에 맞춰 ZGC와 유사한 알고리즘을 *축소·튜닝*했다. *같은 가족, 다른 옷*.

---

## 🤔 트레이드오프

**ART CC GC가 얻는 것**:
- *jank 최소화*: 16.6ms 안에 GC 끝
- *압축*: fragmentation 없음, 메모리 효율 좋음
- *대용량 객체 보호*: LOS로 분리
- *상태 인지*: foreground/background 튜닝

**ART CC GC가 잃는 것**:
- Read barrier 비용 → *매 read*가 5~10% 느려짐
- Heap 헤드룸 30~50% 필요 → 모바일 메모리 압박
- 알고리즘 복잡도 → 디버깅 어려움

**iOS ARC와의 핵심 트레이드오프**:

| 시나리오 | ART 유리 | ARC 유리 |
|---|---|---|
| 큰 컬렉션 갑자기 해제 | 분산 처리 | cascading 길 수 있음 |
| 끊임없는 작은 할당 | barrier 비용 | retain/release 비용 작음 |
| 순환 그래프 | 자동 처리 | weak 직접 관리 |
| 메모리 빠듯 | heap 헤드룸 부담 | 거의 1:1, 더 효율적 |
| 배터리 | GC 스레드 추가 | retain/release 같이 |
| 예측 가능성 | 분산되지만 STW 존재 | 결정적이지만 한꺼번 |

**Rust와의 비교**:
- Rust는 모바일에서도 *런타임 GC 비용 0*
- 하지만 UI 프레임워크가 *그래프형 자료구조 의존*이라 `Rc<RefCell<T>>`로 다시 복잡
- 실제 모바일 앱에서 Rust는 *코어 로직*용, UI는 ARC/GC 영역

> **선택 가이드**:
> - Android 앱 → ART CC GC (선택 여지 없음)
> - iOS 앱 → ARC
> - 모바일 코어 라이브러리(크로스 플랫폼) → Rust
> - 모바일에 절대 GC 부담 못 견딤 → 게임 엔진(C++/Rust + 수동 메모리)

---

## 📌 핵심 정리

1. **ART CC GC = 모바일에 맞춰진 동시 압축 GC**
2. **16.6ms 프레임 예산**이 모든 설계 결정의 출발점
3. **Brooks pointer + read barrier**로 동시 복사 가능
4. **LOS (Large Object Space)** 분리로 큰 객체 복사 비용 회피
5. **Foreground/background 모드 분리**로 상태 인지 튜닝
6. **iOS ARC는 같은 모바일 문제에 정반대 답**: 컴파일러 시점 결정적 분산 vs 런타임 동시 처리
7. **ZGC와 알고리즘 가족이 같지만 모바일/서버로 튜닝이 갈림**
8. *세부는 android-runtime-deep-dive 챕터에 위임*

---

## 🤔 생각해볼 문제

**Q1**: ART CC GC와 iOS ARC, 같은 사용자 시나리오(예: 사진 그리드에서 뒤로 가기)에서 사용자 경험이 어떻게 다른가?

해설: 시나리오를 구체화해보자. 사진 그리드 200장이 화면에 *Bitmap 객체로 메모리에 올라가 있고*, 사용자가 뒤로 가기를 눌러 ViewController/Activity가 dismiss된다. *iOS ARC*: dismiss되는 순간 ViewController의 retain count가 0이 됨 → release → 자식 view들 release → 200개 UIImage release → cascading. *전체가 동기적*으로 한 프레임 안에 일어난다. 큰 Bitmap이라면 dealloc + free 비용이 *15~50ms*에 달할 수 있다. *그 프레임 한 번 jank*. *Android ART*: Activity dismiss는 단지 참조 끊기. 200개 Bitmap은 *next GC cycle*까지 살아 있다가 다음 동시 GC에서 *분산 처리*된다. 사용자는 *짧은 GC STW(1~2ms) 몇 사이클*을 보지만 *각각이 프레임 예산 안*. 결과: iOS는 *전환 직후 한 번 무거운 멈춤*, Android는 *몇 초 동안 약간 떨림*. iOS UIKit 가이드라인이 "*무거운 dealloc은 background queue로*"를 강조하는 이유이고, Android가 *프레임 정렬 GC 스케줄링*에 공들이는 이유다. 두 시스템 모두 *어디서 비용이 나오는지를 인지하고 분산시키는* 방향으로 진화 중.

**Q2**: ART CC GC가 read barrier로 모든 read가 느려진다는데, 이게 실제로 앱 성능에 얼마나 영향을 주는가?

해설: 정량적으로 보면 *측정 가능하지만 보통 작다*. Brooks pointer dereference는 *L1 캐시 안에 들어 있으면 1~2 사이클*, 캐시 미스 시 *50~200 사이클*. 대부분 객체 헤더는 객체 본문과 같은 캐시 라인에 있어 *대부분 hit*. 평균 비용은 *읽기당 2~4% throughput 손해*. 그런데 read는 write보다 *훨씬 자주* 일어나므로 *전체 효과*는 5~10%. 그래서 ART는 *JIT/AOT가 read barrier를 인라인*하고, 가능한 곳에서는 *elision*(생략)한다. 예: 방금 할당한 객체에 대한 첫 읽기는 forwarding이 자기 자신임이 보장 → barrier 생략. 또 *반복적 읽기*는 첫 번째만 검사하고 캐시 → loop hoisting. 실측에서 일반 Android 앱은 *그래픽/레이아웃이 병목*이지 GC barrier가 아닌 경우가 대부분이다. *게임이나 계산 집약 워크로드*에서는 NDK(C++)나 Vulkan으로 *Java 객체를 우회*하는 게 답. iOS ARC는 read barrier가 *없는 대신* retain/release 비용을 *write 자리*에서 낸다 — 트레이드오프의 자리가 다를 뿐.

**Q3**: 만약 Android가 ART GC 대신 ARC를 채택했다면 어떻게 됐을까?

해설: 매혹적인 가상이다. 장점부터: (1) STW 0, jank 0의 가능성. (2) heap 헤드룸 절약 → 저사양 기기에 유리. (3) 결정적 자원 회수 — 파일 핸들, GPU 텍스처 등 *finalizer 문제* 해결. 단점: (1) *Java/Kotlin 언어 모델과의 충돌*. Java는 *garbage collected*가 기본 가정이라 *수십 년치 API*가 reference cycle을 자유롭게 만든다(`Observer.add(this)` 같은 패턴). ARC로 가면 *기존 모든 라이브러리가 weak 참조 검토 필요*. (2) *Kotlin coroutine*과 *람다 캡처*가 *순환 참조 지옥*을 만들 수 있다. (3) *원자적 retain/release*는 ARM 멀티코어에서 비싸다 → 평균 throughput이 GC보다 *오히려 나쁠* 수 있다. (4) *큰 객체 그래프 해제 시 cascading*은 iOS에서도 골칫거리. Android의 *고도로 동적인 fragment/view 계층*에서는 더 큰 문제. 종합하면 Android가 ARC로 갔다면 *언어/API/멘탈 모델 전체 재설계*가 필요했을 것이고, 그 비용은 *jank 1% 감소*보다 훨씬 컸을 것이다. Google이 *Kotlin/Java + 동시 GC*로 간 것은 *현실적 최적해*에 가깝다. 다만 *Rust for system services*(crosvm, Binder의 일부)로는 침투 중이다.

---

<div align="center">

**[⬅️ 이전: 쓰기 배리어](./03-write-barrier.md)** | **[다음: 동시 GC 비교 ➡️](./05-concurrent-gc-compared.md)**

</div>
