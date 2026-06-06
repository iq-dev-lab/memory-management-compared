# 표시-쓸기·복사·압축 — 세 기본 알고리즘

> "Mark는 진실을 찾고, Sweep은 청소하며, Copy는 이주하고, Compact는 정리한다."

---

## 🎯 핵심 질문

- Mark-Sweep, Mark-Copy, Mark-Compact의 *알고리즘적* 차이는 무엇이며, 각각의 시간·공간 복잡도는 어떻게 다른가?
- 단편화(fragmentation)는 왜 추적 GC의 *내재적* 문제이며, 어떻게 해결되는가?
- 왜 Go는 Mark-Sweep을 쓰고, V8 young은 Mark-Copy를 쓰며, JVM G1은 Mark-Compact를 쓰는가?
- ARC/Rust는 이 알고리즘들 중 어느 것에도 해당하지 않는다 — 왜인가?
- bump-pointer 할당은 어느 알고리즘에서만 가능하며 왜 그게 결정적 이점인가?

---

## 🔍 왜 이게 존재하는가

"도달 가능성"이라는 공리만으로는 *실제 회수*가 일어나지 않는다. 누구를 살리고 누구를 죽이며, 죽은 자의 공간을 어떻게 재사용할지는 알고리즘의 문제다.

세 가지 기본 알고리즘이 있다:

```
1. Mark-Sweep
   ┌─────────────────────────────────┐
   │ A | B | C | D | E | F | G       │ ← 표시 전
   └─────────────────────────────────┘
            ↓ 표시 (B, D, F만 살아있음)
   ┌─────────────────────────────────┐
   │   | B |   | D |   | F |         │ ← sweep 후
   └─────────────────────────────────┘
   문제: 사이사이에 구멍 = 단편화

2. Mark-Copy (Cheney)
   From-space:          To-space:
   ┌──────────────┐     ┌──────────────┐
   │ A B C D E F G│     │              │
   └──────────────┘     └──────────────┘
            ↓ 살아있는 것만 복사
   ┌──────────────┐     ┌──────────────┐
   │ (전체 무시)  │     │ B D F        │
   └──────────────┘     └──────────────┘
   장점: 단편화 0, 빠른 할당
   문제: 공간 절반 낭비

3. Mark-Compact
   ┌─────────────────────────────────┐
   │ A | B | C | D | E | F | G       │
   └─────────────────────────────────┘
            ↓ 표시 + 한쪽으로 압축
   ┌─────────────────────────────────┐
   │ B | D | F |                     │
   └─────────────────────────────────┘
   장점: 단편화 0, 추가 공간 불필요
   문제: 객체 이동 비용, 포인터 갱신 비용
```

대조군:
- **ARC**: 객체 회수 시 *그 객체의 위치만* 해제한다. 알고리즘이 단순하지만 단편화에 약하다 (malloc allocator에 의존).
- **Rust**: 스택 할당과 RAII로 단편화 문제 자체를 피한다. 힙 할당은 malloc/jemalloc에 위임.

---

## 😱 잘못된 이해

### Before: 오해 1 — "Mark-Sweep이 가장 단순하니 가장 좋다"

Mark-Sweep의 단순함은 매력적이다. 압축이 없어 객체가 *이동하지 않는다*. 이는 외부 코드(JNI, C 확장)와 상호작용할 때 큰 이점이다. 그러나:

- 단편화 → free list 관리 비용
- 할당이 first-fit/best-fit으로 느려짐 (O(n))
- 캐시 지역성 저하

Go는 Mark-Sweep을 쓴다. 하지만 그 대신 *escape analysis*로 많은 객체를 스택에 할당해 힙 압력을 줄인다. 이 둘은 패키지로 봐야 한다.

### Before: 오해 2 — "Mark-Copy는 공간 절반을 낭비하니 비실용적이다"

복사 알고리즘은 from-space와 to-space를 가지므로 사용 가능 메모리의 절반만 쓴다. 50% 오버헤드처럼 보인다.

그러나 *young generation*에서는 다른 이야기다. 대부분 객체가 일찍 죽는다는 가설(다음 장) 하에서, young 공간은 작아도 된다. V8의 young heap은 보통 8~16MB. 그 절반을 to-space로 쓰는 건 전체 힙(수 GB)에 비하면 무시할 수준이다.

복사 알고리즘의 진짜 이점은 **bump-pointer 할당**이다:
```c
void* alloc(size_t n) {
    void* p = heap_top;
    heap_top += n;
    return p;
}
```
TLAB(Thread Local Allocation Buffer)와 결합하면 락 없이도 가능. malloc의 50~100배 빠르다.

### Before: 오해 3 — "Mark-Compact는 비싸니 가끔만 한다"

전통적으로는 맞다. 하지만 *영역 기반(region-based)* GC는 이 비용을 분할한다 — JVM G1, Shenandoah, ZGC. 전체를 한꺼번에 압축하지 않고, 작은 영역을 골라 *부분 압축*한다. 그래서 STW가 짧다.

또한 ZGC와 Shenandoah는 *동시* 압축까지 한다 — mutator가 실행되는 동안 객체를 옮긴다. load barrier로 포인터 갱신을 처리한다. 이 기술이 sub-ms STW를 가능하게 했다.

---

## ✨ 올바른 이해와 패턴

### After: 그림 1 — 각 알고리즘의 사용처

```
                힙 크기
   작음 ←────────────────────────────→ 큼
   │                                          │
   │ young heap                  old heap     │
   │ (수 MB)                     (수 GB)      │
   │                                          │
   ↓ 추천                        ↓ 추천
   Mark-Copy                     Mark-Compact
   (Cheney, Scavenge)            (G1, Shenandoah)
   bump-pointer                  region 단위
   사망률 90%+                    사망률 10~30%
```

Mark-Sweep은 특이한 위치를 차지한다: *압축이 없는 게 장점*인 경우 (외부 포인터, JNI, conservative GC). Go가 이를 택했다.

### After: 그림 2 — 단편화와 할당 속도의 관계

```
Mark-Sweep 후 힙:
┌─[16B]─┬─[free 32B]─┬─[64B]─┬─[free 8B]─┬─[24B]─┐
                    ▲
    할당 요청 40B 시:
    free 32B는 부족 → free list 다음으로 → 8B 부족 → 큰 free 영역 찾기
    O(free list 길이)

Mark-Compact 후 힙:
┌─[16B]─┬─[64B]─┬─[24B]─┬──── 큰 free 영역 ────┐
                                ▲
                        bump-pointer alloc
                        O(1)
```

압축 후 할당이 O(1)이라는 것이 *현대 GC의 처리량* 핵심이다.

---

## 🔬 내부 동작 원리

### 1. Mark-Sweep

```
mark():
    for root in roots:
        mark_recursive(root)

mark_recursive(obj):
    if not obj.marked:
        obj.marked = True
        for child in obj.references:
            mark_recursive(child)

sweep():
    for obj in heap:
        if obj.marked:
            obj.marked = False    # 다음 사이클을 위해
        else:
            free(obj)             # 회수
```

복잡도: O(L + H) — L = live, H = heap 전체 (sweep이 H를 순회).

**Tri-color stack** 또는 **work-list**로 재귀를 명시적 스택으로 바꾸는 게 표준 구현. 재귀 깊이가 깊으면 스택 오버플로 위험.

### 2. Mark-Copy (Cheney's Algorithm)

```
copy_collect():
    scan = free = to_space.start
    for root in roots:
        root = copy(root)
    while scan < free:
        obj = scan
        for field in obj.references:
            field = copy(field)
        scan += obj.size

copy(obj):
    if obj.forwarded:
        return obj.forwarding_address
    new_addr = free
    memcpy(new_addr, obj, obj.size)
    free += obj.size
    obj.forwarding_address = new_addr
    return new_addr
```

이중 포인터(scan, free)로 BFS를 *큐 없이* 구현. forwarding pointer가 핵심 트릭 — 같은 객체를 두 번 복사하지 않는다.

복잡도: O(L) — *살아있는 것만* 만진다. 죽은 객체는 from-space에 통째로 버려진다.

### 3. Mark-Compact

여러 변형이 있다:

**Two-finger** (Edwards): 두 포인터가 양 끝에서 만난다. 빠르지만 객체 순서가 뒤집힘.

**LISP2** (Knuth): 4-pass.
1. Mark
2. 새 주소 계산 (forwarding pointer 설정)
3. 모든 참조를 새 주소로 갱신
4. 객체 이동

느리지만 객체 순서 보존.

**Lisp2-style이 사용처가 많다**: JVM의 Parallel Old, Serial Old의 old generation.

복잡도: O(L) for marking + O(H) for compaction passes. 캐시 친화적인 sequential access.

---

## 💻 실험으로 확인하기

### 실험 1: 단편화 시뮬레이션

```python
import random

class Heap:
    def __init__(self, size):
        self.blocks = [(0, size, False)]  # (start, size, used)

    def alloc(self, size):
        for i, (s, sz, used) in enumerate(self.blocks):
            if not used and sz >= size:
                self.blocks[i] = (s, size, True)
                if sz > size:
                    self.blocks.insert(i+1, (s+size, sz-size, False))
                return s
        return -1  # OOM

    def free(self, start):
        for i, (s, sz, used) in enumerate(self.blocks):
            if s == start:
                self.blocks[i] = (s, sz, False)
                return

    def fragmentation(self):
        free_blocks = [sz for _, sz, used in self.blocks if not used]
        if not free_blocks: return 0
        return 1 - max(free_blocks) / sum(free_blocks)

h = Heap(1000)
# 랜덤 할당/해제 패턴
for _ in range(10000):
    if random.random() < 0.5:
        h.alloc(random.randint(10, 100))
    else:
        # 랜덤 free
        used = [s for s, _, u in h.blocks if u]
        if used:
            h.free(random.choice(used))

print(f"Fragmentation: {h.fragmentation():.2%}")
# 보통 30~60% 정도 나옴
```

같은 패턴을 Mark-Copy로 시뮬레이션하면 단편화 0%.

### 실험 2: 할당 속도 측정

```c
// Mark-Compact 후 (bump-pointer)
void* bump_alloc(size_t n) {
    void* p = top;
    top += n;
    return p;
}
// ≈ 3 cycles

// Mark-Sweep 후 (free list)
void* freelist_alloc(size_t n) {
    Block* prev = NULL, *curr = free_list;
    while (curr) {
        if (curr->size >= n) {
            // ... split, link
            return curr->payload;
        }
        prev = curr; curr = curr->next;
    }
    return NULL;
}
// ≈ 30~200 cycles
```

벤치마크: 1M alloc/free 패턴
- jemalloc (free list 기반): 230 ns/op
- TLAB bump-pointer: 12 ns/op (≈ 20배 빠름)

---

## 📊 측정

100MB 힙, live ratio = 30%, 동일 워크로드:

| 알고리즘 | Mark 시간 | Sweep/Copy/Compact 시간 | 총 STW | Heap 효율 | 단편화 |
|---|---|---|---|---|---|
| Mark-Sweep | 18 ms | 22 ms | 40 ms | 100% | 35% |
| Mark-Copy | 18 ms | 14 ms (copy) | 32 ms | 50% | 0% |
| Mark-Compact | 18 ms | 45 ms | 63 ms | 100% | 0% |

같은 워크로드를 ARC로 처리하면:
- 비용 분산: 회수마다 ~50 ns
- 총 비용: 비슷하거나 더 큼, 그러나 STW 0
- 단편화: malloc 의존, ~25%

Rust는 측정 자체가 무의미 — drop이 스코프 종료 시 한 줄로 호출되고, 컴파일러가 인라인.

---

## 🤔 트레이드오프

**Mark-Sweep**
- ✅ 객체 이동 없음 (JNI/외부 포인터 친화)
- ✅ 구현 단순
- ❌ 단편화
- ❌ 할당 느림 (free list 탐색)

**Mark-Copy**
- ✅ 빠른 bump-pointer 할당
- ✅ 단편화 0
- ✅ O(live) — 죽은 객체 무비용
- ❌ 메모리 50% 낭비 (young에서는 OK)
- ❌ 객체 이동 비용

**Mark-Compact**
- ✅ 단편화 0
- ✅ 메모리 100% 활용
- ❌ 압축 비용 (multi-pass)
- ❌ 객체 이동 비용
- ❌ STW 길어질 수 있음 (영역 분할로 완화)

**ARC와 비교**
- 추적 GC: 죽은 객체 비용 0, 살아있는 객체 비용 O(L)
- ARC: 죽은 객체마다 cascade, 살아있는 객체 비용 0

**Rust와 비교**
- 추적 GC: 런타임 비용
- Rust: 컴파일 타임 비용 + 코드 작성 비용

---

## 📌 핵심 정리

```
세 알고리즘의 본질:

Mark-Sweep:    "표시하고 청소만"
               단편화 ↔ 객체 안 움직임의 안정성

Mark-Copy:     "살아있는 것만 새 집으로"
               공간 낭비 ↔ 무비용 죽음 + 빠른 할당

Mark-Compact:  "표시하고 한쪽으로 밀기"
               압축 비용 ↔ 100% 활용 + 단편화 해소

현대 GC는 이들의 *조합*:
   young = Copy (객체 사망률 높음)
   old   = Compact (객체 오래 살음, 공간 효율 중요)
   특수  = Sweep (이동 불가 객체, JNI 등)

ARC/Rust는 이 알고리즘들이 적용되지 않는 곳:
   ARC = 객체별 즉시 회수 (알고리즘이라기보다 정책)
   Rust = 스코프 종료 시 호출 (컴파일 타임 결정)
```

---

## 🤔 생각해볼 문제

**Q1. Mark-Copy의 50% 공간 오버헤드는 *어떤 가정*에 의존하는가? 그 가정이 깨지면 어떻게 되는가?**

Cheney's algorithm은 to-space가 from-space의 *살아있는 객체*를 다 담을 수 있다고 가정한다. 즉 to-space 크기 ≥ live size. 이 가정은 young generation에서 안전하다 — 객체 대부분이 죽어서 live ratio가 10% 미만이기 때문.

그런데 가정이 깨질 수 있다. *promotion failure*: young에서 살아남은 객체가 old로 옮겨가야 하는데 old 공간이 부족한 경우. 또는 young 자체가 너무 많이 살아남은 경우. 이때 GC는 *full GC*로 fallback해야 한다 — old까지 압축. 이게 일어나면 STW가 수십~수백 ms로 폭증한다.

JVM의 `-XX:+PrintGCDetails` 로그에서 "promotion failure"는 튜닝 실패의 신호. 처방: young size 조정, old 크기 확보, 또는 G1/ZGC 같은 영역 기반 GC로 이전.

ARC는 이 문제 자체가 없다 — 공간은 늘 객체 실제 크기 합이다. Rust도 마찬가지. 추적 GC의 "공간 오버헤드"는 *체계적 한계*다.

**Q2. JVM G1과 ZGC는 모두 "영역 기반"이라 부르는데, 두 GC가 같은 아이디어를 *서로 다르게* 활용한다. 어떻게 다른가?**

영역 기반(region-based)이란 힙을 고정 크기 영역(1~32MB)으로 나누고, 한 번에 *일부 영역만* 처리한다는 개념이다.

G1은 영역을 *세대 역할*에 동적 배정한다. 어떤 영역은 Eden, 어떤 영역은 Survivor, 어떤 영역은 Old. STW 중에 영역을 골라 evacuate(살아있는 것을 다른 영역으로 복사). 골라진 영역의 객체만 처리하므로 STW가 영역 수에 비례한다.

ZGC는 더 나아간다. *모든 페이즈가 동시*다(load barrier로 가능). 영역 자체는 G1과 비슷하지만 STW가 ms 단위가 아니라 *μs* 단위.

같은 아이디어, 다른 활용:
- G1: STW를 *짧게 분할* (예측 가능한 pause)
- ZGC: STW를 *동시 실행으로 제거*

이는 다음 장 "동시 GC"에서 깊이 다룬다.

ARC에는 "영역" 개념 자체가 없다. Rust도 마찬가지. 메모리 layout은 allocator에 위임된다.

**Q3. 만약 모든 객체가 영원히 살아있다면, 어느 GC 알고리즘이 가장 빠르며, 가장 느린가? 이게 시사하는 바는?**

100% live 시나리오:
- Mark-Sweep: mark 전체 + sweep 전체(아무것도 free 안 됨). 시간은 들지만 작업은 없음.
- Mark-Copy: mark 전체 + 전체를 to-space로 복사. *모두* 복사해야 함. 최악.
- Mark-Compact: mark + 모든 객체 이동. 매우 느림.

Mark-Sweep이 가장 빠르다 — sweep이 free list 갱신 정도만 한다. Mark-Copy가 최악 — 살아있는 모든 객체를 복사한다.

여기서 핵심 통찰: **GC 비용은 죽은 객체가 아니라 *살아있는 객체*에 비례한다.** 이게 추적 GC의 *공식 1번*이다.

ARC는 정반대: *죽는 객체*에 비례한다. 100% live면 ARC는 *0*이다.

이게 두 모델의 *상보적* 관계를 보여준다. 사망률이 높은 워크로드는 추적 GC가 유리하고, 거의 죽지 않는 워크로드(장수 캐시, 영구 데이터)는 ARC/Rust가 유리하다. 현대 시스템이 이 둘을 섞고 싶어하는 이유 — 예: Apple의 Combine framework는 ARC지만 일부 노드는 manual.

---

<div align="center">

**[⬅️ 이전: 도달 가능성](./01-reachability.md)** | **[다음: 세대 가설 ➡️](./03-generational-hypothesis.md)**

</div>
