# 쓰기 배리어 — 동시성 정확성을 지키는 코드

---

## 🎯 핵심 질문

> **"삼색 불변식을 *실제로 어떻게* 강제하는가?"**
>
> 불변식은 수학적 조건일 뿐이다. 실제 프로그램의 `obj.field = value` 한 줄을 *어떤 코드로 컴파일*해야 그 불변식이 깨지지 않을까?
>
> 컴파일러가 *모든 참조 쓰기*에 약간의 코드를 *자동으로 끼워 넣는다*.
> 그것이 **write barrier**다. 이 짧은 몇 줄이 동시 GC의 정확성을 떠받친다.
>
> ARC의 `retain/release` 삽입도 *본질적으로 같은 발상*이다 — 컴파일러가 메모리 안전을 위해 코드를 자동 삽입.

---

## 🔍 왜 이게 존재하는가

동시 마킹에서 뮤테이터가 `B.field = W`(BLACK → WHITE)를 쓰면 삼색 불변식이 깨진다.
이를 *원천 봉쇄*하려면 매 쓰기마다 검사 코드가 필요하다.

```c
// 사용자 코드
obj.field = value;

// 컴파일러가 실제로 만드는 코드
write_barrier(obj, &obj.field, value);   // 추가됨!
obj.field = value;
```

`write_barrier`가 *불변식을 회복*하는 역할을 한다. 어떻게 회복하는지에 따라 두 가지 큰 갈래가 있다:

1. **SATB(Snapshot-At-The-Beginning)**: *덮어쓰여지는 옛 값*을 보존
2. **Incremental Update**: *새로 쓰여지는 새 값*을 추적

각각의 의미는:
- SATB: "마킹 시작 시점에 살아 있던 모든 객체를 *살아 있다고 간주*하자"
- IU: "BLACK이 새로 가리키는 WHITE는 *GREY로 승격*시키자"

ARC도 비슷한 자리에 *retain/release*를 삽입한다. 본질적으로 *컴파일러가 메모리 안전을 위해 자동 삽입하는 코드*라는 *같은 발상*이다.

Rust는 한 단계 더 나아가 *런타임 코드 삽입 자체를 없앤다* — 컴파일러가 *수명을 정적으로 검증*한다.

---

## 😱 잘못된 이해

### Before: "Write barrier는 그냥 lock이다"

흔한 오해 1: "동시성 보장이니까 lock이겠지." 아니다.
write barrier는 **원자적 알림 메커니즘**이지 *상호 배제*가 아니다. 동시에 여러 뮤테이터가 같은 쓰기를 해도 *각자 알림을 보낼 뿐* 서로 기다리지 않는다.

흔한 오해 2: "Write barrier가 짧으니까 비용은 무시할 수 있다."
실제로 write barrier는 *5~20 사이클* 정도 걸린다. 짧지만, 참조 쓰기는 *매 함수 호출, 매 자료구조 갱신*에서 일어난다. Java에서 객체 필드 쓰기는 초당 수억 번이다. 합치면 throughput 5~15% 손해.

흔한 오해 3: "GC가 안 돌 때는 비용 0이다."
틀렸다. 컴파일러가 `inline`된 barrier 코드를 *항상* 삽입하므로, GC가 한가해도 *분기 검사*는 매번 일어난다. JIT가 이를 최적화하지만 비용은 0이 아니다.

```c
// 사용자가 보는 코드:
list.next = newNode;

// JIT가 만드는 어셈블리(간략화, x86-64):
mov  qword [rdi+0x18], rsi    ; store
test byte [rdi+0x10], 0x40    ; is GC marking active?
jz   .done                    ; if not, skip
call write_barrier_slow       ; alert GC
.done:
```

매 쓰기마다 *test + jz* 두 명령어가 *항상* 실행된다.

---

## ✨ 올바른 이해와 패턴

### After: "Write barrier는 컴파일러가 끼워 넣는 *GC 알림*"

올바른 멘탈 모델:

```
컴파일러가 모든 참조 쓰기 자리에 GC에게 알리는 코드를 자동 삽입한다.
이 코드는 짧고(수 사이클), 분기 예측에 친화적이고, JIT가 최적화한다.
하지만 0은 아니다 — throughput을 5~15% 양보하는 대가로 STW를 1ms 이하로 줄인다.
```

### SATB — 과거 보존 방식 (G1, Shenandoah)

```c
// SATB write barrier (pre-write)
void satb_write_barrier(Object* obj, Object** field, Object* new_val) {
    Object* old_val = *field;            // 옛 값을 읽음
    if (marking_active && old_val != NULL) {
        enqueue_satb(old_val);           // 옛 값을 GREY 큐로
    }
    *field = new_val;
}
```

핵심: *덮어쓰여지는 옛 참조*를 큐에 넣는다.
의미: "마킹 시작 시점에 살아 있던 모든 참조를 살아 있는 것으로 간주" — 스냅샷.

장점:
- 종료 조건이 깔끔: 큐가 비면 끝
- floating garbage가 더 많을 수 있음(좀 죽었어도 살린 것으로 처리)
- read 시 barrier 없음 → 읽기 성능 영향 없음

### Incremental Update — 새 참조 추적 (Go, ART CC의 마킹)

```c
// IU write barrier (post-write)
void iu_write_barrier(Object* obj, Object** field, Object* new_val) {
    *field = new_val;
    if (marking_active && color(obj) == BLACK && color(new_val) == WHITE) {
        color(new_val) = GREY;
        enqueue(new_val);
    }
}
```

또는 더 간단한 Dijkstra 변형(Go가 쓰는 형태):

```c
// Go-style (simplified): always grey the new pointer
void go_write_barrier(Object** field, Object* new_val) {
    if (marking_active && new_val != NULL) {
        shade(new_val);  // mark grey if white
    }
    *field = new_val;
}
```

장점:
- 정확한 종료 시점에 마킹 끝남(floating garbage 적음)
- 옛 값을 읽지 않아도 됨

단점:
- BLACK 노드를 *재방문*해야 할 수도 있음 → 종료 합의 더 복잡

### Read barrier — ZGC, Shenandoah, ART CC가 추가하는 칼

쓰기뿐 아니라 *읽기* 자리에도 코드를 삽입하면 *압축 동시화*까지 가능하다:

```c
// ZGC-style read barrier (simplified)
Object* load(Object** field) {
    Object* ref = *field;
    if (needs_remap(ref)) {           // pointer color says "moved"
        ref = remap(ref);             // follow to new location
        *field = ref;                  // self-heal
    }
    return ref;
}
```

읽기마다 검사라 비싸 보이지만, ZGC는 이걸 *colored pointer*로 *원자적*으로 한다. 압축이 *완전히 동시*가 됨.

### ARC의 평행 — retain/release 자동 삽입

Swift 컴파일러가 자동으로:

```swift
// user code:
var x = obj
self.field = obj

// compiler inserts:
retain(obj)               // ++rc
let old = self.field
self.field = obj
release(old)              // --rc, free if 0
```

GC의 write barrier와 *구조적으로 같은 자리*에 코드를 삽입한다. 차이는 *무엇을 알리느냐*:
- GC barrier: "GC에게 마킹 상태 변화를 알림"
- ARC: "참조 카운터 변화를 *그 자리에서* 처리"

Rust는 *컴파일러가 코드 삽입 없이* 처리한다 — 수명이 끝나는 곳에 *드롭(drop)* 호출만 정적으로 배치.

---

## 🔬 내부 동작 원리

### 1. SATB가 강한 불변식을 어떻게 지키는가

마킹 시작 시점의 그래프 *G0*를 스냅샷이라 하자. SATB의 약속:

> *G0에서 살아 있던 모든 객체는 이번 사이클에 BLACK이 된다.*

증명 스케치: 어떤 살아 있던 객체 *X*가 G0에서 어떤 참조 *p*로 도달 가능했다고 하자. 마킹 중에 *p*가 끊어진다면 SATB write barrier가 *p의 옛 대상(X)*을 GREY 큐에 넣는다. 따라서 *X*는 결국 BLACK이 된다.

부수 효과: *G0에서 죽었던 객체*는 그대로 죽었고(*floating garbage*), G0에서 살았지만 *마킹 중에 죽은* 객체는 *살아 있는 것으로 표시*된다 → 다음 사이클까지 floating garbage로 남음.

### 2. Incremental Update가 강한 불변식을 어떻게 지키는가

Go GC의 Dijkstra-style barrier (`runtime/mwbbuf.go`):

```go
// 단순화한 Go의 write barrier
func wbBufFlush(dst *uintptr, src uintptr) {
    // shade dst's old value AND src
    obj1 := *dst
    if obj1 != 0 { shade(obj1) }    // SATB 부분
    if src != 0  { shade(src)  }    // IU 부분
}
```

Go는 사실 *하이브리드*다: 양쪽 모두 GREY로 만들어서 두 정확성을 동시에 보장한다. 대신 *write barrier가 *모든 쓰기*에 적용*되는 비용이 있다. Go 1.8부터 도입.

증명 스케치: 어떤 살아 있는 객체 X에 어떤 시점이든 *BLACK이 가리키게 되면*, 그 BLACK이 *X로 새 참조를 받은 순간*에 X가 GREY로 승격된다. 따라서 X는 결국 BLACK.

### 3. Card marking과 generational write barrier

세대형 GC에서 또 다른 write barrier가 등장한다:

```
Old generation 객체 O가 Young generation 객체 Y를 가리키게 되면,
다음 Young GC가 Old generation 전체를 스캔하지 않으려면
"O가 Y를 가리킨다"는 정보를 따로 기록해야 함.
```

이게 **card table**이다:

```c
// Generational write barrier (HotSpot, simplified)
void gen_write_barrier(Object* obj, Object* val) {
    if (is_old(obj) && is_young(val)) {
        card_table[address(obj) >> 9] = DIRTY;
    }
}
```

Young GC는 *DIRTY 카드*만 스캔하면 된다 — *Old 전체*를 안 봐도 된다.

JVM의 G1은 *region 단위 remembered set*으로 이를 확장한다. ART CC도 비슷한 *mod-union table*을 둔다.

ARC에는 세대 개념이 없으니 이런 barrier도 없다. 다만 *parent-child 관계*는 retain/release로 모두 추적된다 — 다른 자리에서 같은 일을 한다.

---

## 💻 실험으로 확인하기

### 실험 1: Write barrier 비용 직접 측정 (Go)

```go
package main

import (
    "runtime"
    "testing"
)

type Node struct {
    next *Node
    data int64
}

// Heavy pointer writes — exercises write barrier
func BenchmarkPointerWrite(b *testing.B) {
    n := &Node{}
    m := &Node{}
    for i := 0; i < b.N; i++ {
        n.next = m    // triggers write barrier when GC marking
    }
}

// Compare: no pointer, just int write — no barrier
func BenchmarkIntWrite(b *testing.B) {
    n := &Node{}
    for i := 0; i < b.N; i++ {
        n.data = int64(i)
    }
}
```

전형적 결과:
```
BenchmarkPointerWrite-8    1.8 ns/op    (during GC: 3.2 ns/op)
BenchmarkIntWrite-8        0.6 ns/op
```

차이는 작아 보여도, *모든 자료구조 갱신*이 매 사이클 비용을 낸다. Go GC가 throughput 5~10%를 *항상* 가져가는 핵심 이유.

### 실험 2: HotSpot의 barrier 어셈블리 보기

```bash
java -XX:+UnlockDiagnosticVMOptions -XX:+PrintAssembly \
     -XX:CompileCommand="print,*.MyClass::setField" MyApp
```

전형적 G1 SATB barrier 출력(요약):

```asm
; void setField(Object o)
mov  rax, [rdi + 0x18]      ; load old value
mov  [rdi + 0x18], rsi      ; store new value
test byte [r15 + 0x70], 0x1 ; is marking active? (per-thread flag)
je   .done
cmp  rax, 0
je   .done
call SATB_enqueue
.done:
ret
```

세 줄(test, je, jmp)이 *마킹 비활성 시*에도 *항상* 실행된다. JIT가 부지런히 최적화하지만 사라지지는 않는다.

---

## 📊 측정

| 기법 | barrier 자리 | 비용/쓰기 | 강한 불변식? | 대표 GC |
|---|---|---|---|---|
| SATB | pre-write | 5~8 cycles | Yes | G1, Shenandoah |
| Dijkstra IU | post-write | 4~7 cycles | Yes | Go (hybrid), ART 마킹 |
| Card marking | post-write | 2~3 cycles | (generational용) | ParallelGC, G1, CMS |
| Read barrier | load | 3~6 cycles | (압축 동시화) | ZGC, Shenandoah, ART CC |
| **ARC retain/release** | write | 10~25 cycles (atomic!) | (참조 카운팅) | Swift, Obj-C |
| **Rust drop** | 정적 삽입 | 0 (compile-time) | (정적 수명) | Rust |

ARC의 비용이 더 큰 이유: 카운터 갱신이 *원자적 RMW*(read-modify-write)라 캐시 라인 경쟁. GC의 write barrier는 *지역 스레드 버퍼*에 쓰는 경우가 많아 atomic이 필요 없다.

---

## 🤔 트레이드오프

**Write barrier가 얻는 것**:
- 동시 마킹의 정확성
- STW 1ms 미만 달성 가능
- 모든 동시 GC가 같은 패턴으로 추론 가능

**Write barrier가 잃는 것**:
- *모든 참조 쓰기*에 코드 삽입 → 5~15% throughput 손해
- JIT/AOT가 인라인해야 효율적 → 컴파일러 복잡도
- 분기 예측 실패 시 비용 증가

**SATB vs IU**:
- SATB: 종료 합의 단순, floating garbage 더 많음
- IU: 종료 합의 복잡, floating garbage 적음
- 하이브리드(Go): 양쪽 모두 GREY → 안전하지만 비용 큼

**ARC와의 비교**:
- ARC retain/release는 *항상* 비용 (마킹 중 아닐 때도)
- GC barrier는 마킹 중에만 진짜 일을 함 (다만 분기는 항상)
- ARC는 *원자적 RMW*가 캐시 라인 경쟁 유발

**Rust와의 비교**:
- Rust는 *컴파일러가 정적으로* drop을 배치 → 런타임 비용 0
- 단, 표현력 제한: 그래프형 자료구조는 `Rc<RefCell<T>>`로 별도 처리

> **선택 가이드**:
> - 동시 GC + 단순함 → SATB (G1)
> - 동시 GC + 압축 → Read barrier (ZGC)
> - 단일 스레드 모바일 → ARC (retain/release)
> - 시스템/실시간 → Rust (drop)

---

## 📌 핵심 정리

1. **Write barrier는 컴파일러가 자동 삽입하는 GC 알림 코드**
2. **SATB**: 옛 값 보존, 마킹 시작 시점 스냅샷 기준 (G1, Shenandoah)
3. **Incremental Update**: 새 값 추적, BLACK→WHITE 참조 시 GREY 승격 (Go의 하이브리드)
4. **Read barrier**: 읽기 자리에도 코드 삽입, 압축 동시화 가능 (ZGC)
5. **Card marking**: 세대형 GC에서 old→young 참조 추적, generational 전용 barrier
6. **ARC retain/release는 본질적으로 같은 발상**: 컴파일러가 메모리 안전 위해 자동 삽입
7. **Rust drop은 한 단계 더**: 컴파일 타임에 정적 배치, 런타임 비용 0
8. **비용은 무시할 수 없다**: throughput 5~15% 양보의 대가로 STW 1ms 미만

---

## 🤔 생각해볼 문제

**Q1**: SATB가 floating garbage를 더 만든다는데, 이게 실제로 얼마나 문제될까?

해설: 워크로드에 따라 다르다. Floating garbage란 *마킹 중에 죽은 객체가 BLACK으로 표시되어 다음 사이클까지 살아남는 것*이다. 단명 객체가 많은 워크로드(웹 서버의 요청별 객체)에서는 floating garbage가 *원래 살아남았을 객체의 5~20%* 정도 발생한다. 즉 마킹이 100ms 걸리고 그 사이에 100MB 객체가 생겼다 죽었다면, 그 100MB가 *다음 GC까지 메모리에 머문다*. 이게 G1이 IU 변형이 아닌 SATB를 택했음에도 *heap headroom*을 30~40% 요구하는 이유. 반면 IU는 *마킹 중 새로 생긴 객체만 BLACK*이므로 floating이 더 적지만, BLACK 재방문 비용이 든다. Go의 하이브리드는 양쪽 보장을 다 하는 대신 *write barrier 비용 증가*를 받아들였다. ARC는 floating garbage가 *원리적으로 없다* — 죽는 즉시 회수. 다만 *순환*은 영구히 살아남으니, 어떤 의미로는 "영구 floating garbage". 트레이드오프의 형태가 다를 뿐 무료 점심은 없다.

**Q2**: Write barrier가 항상 비용을 낸다면, GC가 OFF인 단계에서도 비용이 있는 건가?

해설: 정확히 그렇다. 일반적 구현에서 write barrier는 *컴파일 타임에 인라인*된다. GC가 마킹 중이 아니어도 *플래그 검사*는 매 쓰기마다 일어난다. HotSpot의 G1을 보면 매 reference store에 `test byte [thread_local_flag], 0x1; je skip` 두 줄이 *항상* 들어간다. JIT는 이를 최대한 swap, hoist, branch-predict-friendly하게 만들지만 사라지지 않는다. *전체* throughput에 대한 영향은 보통 1~3% — 마킹 중일 때의 추가 5~10%와 별개의 *기저 비용*이다. 일부 연구 GC는 *덜 적극적인 컴파일*(예: code patching)로 GC OFF 시 비용을 0으로 만들지만, code patching은 *동시 마킹 시작 시점*에 모든 코드의 barrier를 한꺼번에 활성화해야 해서 *그 자체가 STW*가 된다. 그래서 산업 GC는 *항상 활성, 분기 예측 의존*을 택한다. ARC는 *retain/release 자체*가 항상 비용 → GC OFF/ON 구분이 없다. Rust는 *컴파일 타임에 다 처리* → 런타임 0.

**Q3**: 만약 모든 참조 쓰기가 *함수 호출을 통과*해야 한다면, write barrier를 더 똑똑하게 만들 수 있을까?

해설: 흥미로운 방향이다. 일부 연구는 *call-site analysis*로 *호출자가 가리키는 객체가 어떤 색일지*를 추론해 barrier를 *omit*하기도 한다. 예: "이 함수는 항상 새로 할당한 객체를 반환한다 → 그 객체는 항상 WHITE → barrier 불필요". 또 *escape analysis*는 "이 객체는 함수를 벗어나지 않는다 → 힙이 아닌 스택 할당 → barrier 자체 없음"이라 판단한다. JVM C2/Graal, V8 Turbofan 모두 이런 최적화를 한다. 더 적극적인 접근으로 **region-based memory**(Cyclone, ML/Ocaml 지역 변형)는 객체를 *수명 영역*에 묶어 GC 자체를 줄인다. 그러나 *함수 호출 통과 자체*가 비용이라, "모든 쓰기를 함수로 만들자"는 표면적으로는 손해. 다만 *Rust는 다른 답*을 한다: 모든 쓰기가 *컴파일 시점*에 수명 분석되므로 함수 호출 통과의 *추상적 의미*만 빌려서 *런타임 비용 0*에 도달. ARC도 *compiler-driven retain/release optimization*으로 연속된 retain/release를 *상쇄*해 비용을 줄인다(Swift에서 "ARC optimization" 패스). 즉 정답은 *언어 설계*에서 시작되는 셈이다.

---

<div align="center">

**[⬅️ 이전: 삼색 표시](./02-tricolor-marking.md)** | **[다음: ART GC ➡️](./04-art-gc.md)**

</div>
