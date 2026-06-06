# 세대 가설 — 대부분 객체는 일찍 죽는다

> "Most objects die young." — 1984년 David Ungar의 관찰이 40년 동안 GC를 지배했다.

---

## 🎯 핵심 질문

- "세대 가설(generational hypothesis)"은 *경험적 관찰*인가 *수학적 정리*인가? 언제 깨지는가?
- 세대를 분리하면 어떤 *공학적* 이득이 있는가? 그저 "효율"이 아니라 정확히 무엇이?
- Old → Young 참조를 *어떻게* 추적하는가? Card table과 Remembered set의 차이는?
- 왜 JVM·V8·ART는 세대형이고 Go는 *아닌가*?
- ARC와 Rust에는 이 개념이 없는데, *그럼에도* 비슷한 효과를 어떻게 얻는가?

---

## 🔍 왜 이게 존재하는가

세대 가설은 1984년 David Ungar(Berkeley SOAR project)와 1991년 Henry Lieberman & Carl Hewitt이 정형화했다. 핵심 관찰:

```
객체 수명 분포 (대부분 프로그램):

      많음 │ ▓▓
   객체 수 │ ▓▓▓
           │ ▓▓▓▓
           │ ▓▓▓▓▓▓
           │ ▓▓▓▓▓▓▓▓▓▓
           │ ▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓
       적음 └────────────────────────────────►
            짧음                          김
                       객체 수명
```

지수 분포(또는 그에 가까운) 형태. 즉 "어린" 객체는 죽기 직전이고, "오래된" 객체는 더 오래 살 가능성이 높다.

이 관찰을 GC에 적용하면:
- young 영역만 자주 청소 → 대부분 회수 가능 → 짧은 STW에 큰 메모리 회수
- old 영역은 가끔만 청소 → 비용 분산

```
세대형 GC 힙 구조:
┌────────────┐ ┌──────────────────────────────────┐
│   Young    │ │           Old (Tenured)          │
│ (Eden+Surv)│ │                                  │
└────────────┘ └──────────────────────────────────┘
  몇 MB           수 GB
  자주 GC         가끔 GC
  객체 사망률 90%+ 객체 사망률 10~20%
```

대조군:
- **ARC/RC**: 세대 가설을 *활용할 수 없다*. 모든 참조 변경이 같은 비용. 객체의 "나이"라는 개념 없음.
- **Rust**: 비슷하다. 그러나 *대부분의 짧은 수명 객체는 스택*에 가므로 힙 자체가 적다 — 다른 방식으로 같은 이점.
- **Go**: 세대 가설을 *기각*. 이유는 뒤에서 다룬다.

---

## 😱 잘못된 이해

### Before: 오해 1 — "세대 가설은 보편적 진리다"

가설은 *경험적*이지 보편적이지 않다. 다음 워크로드에서는 깨진다:

- **장수명 캐시 워크로드**: 객체가 만들어지면 거의 영원히 산다. 세대 GC는 부적합 — promotion 비용만 든다.
- **순차적 데이터 처리**: 모든 객체가 한 batch만 살고 다 죽는다. 균일 분포. young만 무한 청소가 더 효율적.
- **Go의 워크로드**: 짧은 수명 객체가 *스택으로* 가서 힙에는 중간/장수명만 남음 — 세대 효과가 약함.

가설의 *조건*: 객체 수명이 *대략 지수 분포*를 따를 때. 분포가 균일하거나 bimodal이면 효과가 줄어든다.

### Before: 오해 2 — "Young GC는 항상 빠르다"

Young GC(minor GC)는 *대부분* 빠르지만, 항상 그렇지는 않다. Young에서 살아남는 객체가 많으면 다음 문제가 발생:

- Survivor 공간 overflow → premature promotion
- 그 객체들이 사실 곧 죽었다면, old에서 다시 죽어야 함 → old GC 압박
- 결과적으로 young+old 둘 다 비용 증가

이게 *promotion overhead*다. 그래서 JVM `-XX:MaxTenuringThreshold` 같은 튜닝 노브가 존재한다.

### Before: 오해 3 — "Old → Young 참조는 드물어서 무시 가능"

직관적으로 old 객체가 새로 만든 young 객체를 가리키는 경우는 적어 보인다. 하지만 무시할 수 없다 — 단 *한 개*의 old→young 참조라도 놓치면 살아있는 young 객체를 죽었다고 판정해 *메모리 부패*가 일어난다.

그래서 모든 세대 GC는 *write barrier*를 사용해 cross-generational 참조를 추적한다. 이게 mutator hot path에 비용을 추가한다(보통 1~3% 처리량). 공짜가 아니다.

---

## ✨ 올바른 이해와 패턴

### After: 그림 1 — Write Barrier가 추적하는 것

```
mutator 코드:
  oldObj.field = youngObj   ← old → young 참조 생성

write barrier가 개입:
  // 컴파일러가 삽입한 코드
  write_field(oldObj, "field", youngObj):
      *(&oldObj.field) = youngObj
      // ▼ 추가 코드
      if region(oldObj) == OLD and region(youngObj) == YOUNG:
          mark_card(oldObj)        // card table 갱신
      // 또는 remembered set에 추가
```

다음 young GC 때, 카드가 표시된 old 영역만 스캔해 young 참조를 찾는다. 전체 old를 스캔하지 않는다.

### After: 그림 2 — Card Table vs Remembered Set

```
Card Table (V8, ART, JVM Parallel/CMS):
   old heap을 512B 단위 카드로 분할
   ┌─[card 0]─┬─[card 1]─┬─[card 2]─┬─[card 3]─┐
   │   .....  │   ...x.. │   ...... │   ..x... │   ← x = young 참조
   └──────────┴──────────┴──────────┴──────────┘
   card_table = [0, 1, 0, 1]    ← byte 배열

   young GC 시: card_table에서 1인 카드만 스캔 → 그 안의 young 참조 찾기
   장점: 메모리 작음(heap의 1/512)
   단점: false positive (카드에는 표시되지만 실제 참조는 없는 경우)

Remembered Set (JVM G1):
   각 old region마다 "나를 가리키는 다른 region의 정확한 위치" 집합
   region 1 RSet = {(region 5, offset 100), (region 7, offset 200), ...}

   장점: 정확
   단점: 메모리 많이 씀, 갱신 비용
```

G1은 RSet을 동시 스레드로 갱신해 mutator 비용을 줄인다.

---

## 🔬 내부 동작 원리

### 1. 세대 분할 정책

```
JVM HotSpot:
┌─[Eden]─┬─[S0]─┬─[S1]─┐  ┌──── Old ────┐
                              
새 객체 → Eden
Minor GC: Eden + S0 → S1로 copy (Cheney)
         age++, age > threshold → Old로 promote
Major GC: Old를 mark-compact

V8:
┌─[New Space]─┐  ┌──── Old Space ────┐
   semispace
새 객체 → New
Scavenge: from → to (Cheney)
        2회 생존 → Old로 promote
Mark-Compact: Old (동시 + 증분)

ART (Android):
세대형이지만 모드가 여러 가지
- 기본: Concurrent Mark Compact
- Foreground: low-pause
- Background: throughput
```

### 2. Promotion 정책

객체가 *언제* old로 옮겨질까?

- **Tenuring threshold**: 객체에 age 필드를 두고, minor GC를 N번 생존하면 promote
- **Adaptive**: V8과 G1은 survivor 공간 사용량 보고 동적 조정
- **Pretenuring**: 큰 객체(예: 32KB+)는 바로 old로 (young 공간 절약)

이 정책의 *균형*이 처리량을 결정한다. premature promotion(너무 빨리 옮김)은 old GC 압박, late promotion(너무 늦게)은 young GC 비용 증가.

### 3. Cross-generation 참조 추적의 비용

mutator hot path에 들어가는 write barrier 비용:

```c
// Dijkstra-style insertion barrier (단순화)
void write_field(Object* obj, int field, Object* val) {
    obj->fields[field] = val;
    if (in_old(obj) && in_young(val)) {
        card_table[((uintptr_t)obj) >> 9] = 1;  // 512B = 2^9
    }
}
```

- 추가 비용: ~2 ns per write
- 처리량 영향: 1~3%
- ARC와 비교: ARC는 *모든 참조 변경*에 retain/release(~5~10 ns). Barrier가 더 싸다.
- Rust: 컴파일러가 *드롭 시점*에 호출, 런타임 barrier 없음.

---

## 💻 실험으로 확인하기

### 실험 1: 객체 수명 분포 측정

```java
// 간단 측정
import java.lang.management.*;
public class LifetimeMeasure {
    static class Node { byte[] data = new byte[1024]; }

    public static void main(String[] args) {
        // -verbose:gc로 실행
        for (int i = 0; i < 1_000_000; i++) {
            Node n = new Node();
            // n은 스코프 종료 시 unreachable
        }
        // young GC만 발생, old로 거의 promote 안 됨
    }
}
```

`-Xlog:gc*`로 보면 young GC가 매우 효율적 — 거의 모든 객체가 회수됨. 이게 세대 가설이 *작동하는* 사례.

대조 실험:
```java
List<Node> cache = new ArrayList<>();
for (int i = 0; i < 1_000_000; i++) {
    cache.add(new Node());  // 살려둠
}
```
이건 가설을 위반 — 모두 promote, old GC 압박. 처리량 떨어지고 STW 길어짐.

### 실험 2: Write Barrier 비용 측정

```c
// 측정용 마이크로벤치
volatile long sum = 0;
void no_barrier() {
    for (long i = 0; i < 1_000_000_000; i++) sum += i;
}
void with_barrier() {
    for (long i = 0; i < 1_000_000_000; i++) {
        sum += i;
        if (i & 0x1FF == 0) asm volatile("" : : : "memory");  // 가상 barrier
    }
}
```

GC barrier가 있는 언어(Java, Go)와 없는 언어(C, Rust)의 마이크로벤치를 비교하면 보통 1~5% 차이.

---

## 📊 측정

| 워크로드 | 모델 | Young GC pause | Major GC pause | 처리량 |
|---|---|---|---|---|
| 웹서버(짧은 요청) | JVM G1 (세대형) | 2 ms | 50 ms | 95% |
| 웹서버(짧은 요청) | Go GC (비세대형) | - | 0.5 ms | 92% |
| 캐시 워크로드(긴 수명) | JVM G1 | 10 ms | 200 ms | 80% |
| 캐시 워크로드(긴 수명) | Swift ARC | - | - | 90% (cascade 비용) |
| 캐시 워크로드(긴 수명) | Rust | - | - | 99% |

요지: 세대 가설이 *작동하는 워크로드*에서는 세대형 GC가 우수. 가설이 깨지면 비세대형이나 ARC가 더 적합.

GC 빈도 비교 (1시간 부하):
- JVM G1: minor GC 1200회, major GC 5회
- Go GC: GC 사이클 80회 (균일)
- ART: minor 500회, major 8회

---

## 🤔 트레이드오프

✅ **세대형의 이점**
- 짧은 STW (young만 청소)
- 처리량 (대부분의 회수가 빠른 young GC에서)
- 세대 가설이 맞는 워크로드(웹, 일반 앱)에서 최적

❌ **세대형의 비용**
- write barrier (mutator hot path)
- promotion 정책 튜닝 복잡
- 가설이 깨지면 *오히려 손해*

✅ **비세대형(Go)의 이점**
- 구현 단순
- 가설 무관한 일관된 성능
- Escape analysis로 짧은 수명 객체를 스택으로 → 같은 효과

❌ **비세대형의 비용**
- 매 GC에서 전체 힙 스캔 (Go는 동시 실행으로 완화)
- write barrier는 여전히 필요 (다른 이유 — 동시 GC)

✅ **ARC의 위치**
- 세대 개념 자체 없음
- 즉시 회수로 다른 종류의 일관성

✅ **Rust의 위치**
- 스택 우선 → 세대 가설의 이점을 *컴파일 타임*에 얻음
- 힙 객체는 모두 명시적 — 세대화 의미 없음

---

## 📌 핵심 정리

```
세대 가설:
  "대부분 객체는 일찍 죽는다."

채택자 (세대형 GC):
  JVM, V8, ART, .NET CLR

비채택자:
  Go (escape analysis로 우회)
  ARC/RC (즉시 회수, 세대 무관)
  Rust (스택 우선, 컴파일 타임 처리)

가설이 작동하는 조건:
  객체 수명이 지수 분포에 가까울 때
  
가설이 깨지는 조건:
  장수명 캐시
  순차 batch 처리
  메모리 집약적이지만 일관된 수명

기술 부산물:
  Write barrier (~1-3% throughput cost)
  Card table / Remembered set
  Promotion tuning
```

---

## 🤔 생각해볼 문제

**Q1. Go는 왜 세대 가설을 *기각*했는가? 이게 정당화되는가?**

Go 팀의 공식 이유는 세 가지다.

첫째, **escape analysis가 짧은 수명 객체의 대부분을 스택에 할당**한다. Java나 V8보다 훨씬 적극적이다. 즉 Go의 힙에는 짧은 수명 객체가 *상대적으로 적다* — 세대 가설의 전제가 약하다.

둘째, **세대 가설 적용은 write barrier를 강화한다**. Go는 이미 동시 GC를 위한 write barrier가 있는데, 세대화하면 그 위에 generational barrier를 더 얹어야 한다. mutator 부담 증가.

셋째, **목표가 다르다**. JVM은 처리량을, Go는 짧은 STW(<1ms)를 우선시한다. 세대형 + 압축 + 처리량을 추구하면 G1이 답이지만, Go는 처리량을 일부 포기하고 sub-ms pause를 택했다. 동시 mark-sweep이 이 목표에 더 맞다.

이게 정당화되는가? Go 워크로드에서는 그렇다. 그러나 *Go가 캐시 서버나 인메모리 DB*로 쓰일 때(예: dragonfly, freecache)는 비세대형이 불리하다는 보고가 있다. 트레이드오프는 워크로드 의존적이다.

Rust 관점에서는 더 흥미롭다 — Rust도 short-lived 객체를 스택에 두는 게 *기본*이다. Go의 escape analysis가 일부 따라간 것이고, Rust는 *문법으로* 강제한다.

**Q2. 세대 가설을 *비결정적으로* 확장한 "pretenuring"이란 무엇이며, 왜 정확한 분석이 어려운가?**

Pretenuring은 "이 할당지점에서 만들어진 객체는 항상 오래 산다"고 *예측*해 처음부터 old에 할당하는 기법이다.

이상적 실현: 컴파일러나 런타임이 각 allocation site의 객체가 어디까지 살지 *프로파일*한다. JIT이 핫한 site의 객체를 추적해, "여기 객체는 92% 확률로 N초 이상 산다 → old로"라고 판정.

문제:
- *정확한 분석이 어렵다*. 같은 코드라도 호출 컨텍스트마다 다르다. 정밀하려면 callsite별로 추적해야 하고 비용이 든다.
- *over-pretenuring*은 young GC가 회수했을 객체를 old에 넣어 old GC 압력을 키운다.
- *under-pretenuring*은 효과 없음.

V8은 보수적인 pretenuring을 한다 — `Array.from`의 결과 같은 명백히 오래 살 객체에 한해. JVM HotSpot도 large object를 directly to old에 둔다(8KB+ 정도).

ARC에는 이 개념 자체가 없다 — *생성 비용*은 동일하고 *회수 비용*도 동일하다. 그러나 ARC도 *retain/release elision* 등 다른 형태의 정적 최적화가 있다 (Swift 컴파일러).

**Q3. "세대 가설은 *프로그래밍 언어 의미론*의 산물이다"는 주장이 있다. 즉 OO 언어가 세대형 GC를 *유발*했다는 것. 이 주장은 어떻게 평가할 수 있는가?**

이 주장은 부분적으로 맞다. 분석해보면:

OO 언어(Java, Smalltalk, Self)의 패턴:
- 작은 immutable 객체를 빠르게 만들고 버린다 (`new Point(x, y)`, `new String("hello")`).
- 메서드 호출마다 임시 객체 다수 생성 (boxing, varargs).
- 컬렉션 순회마다 Iterator 객체 등.

이 패턴이 *짧은 수명 객체의 다수*를 만든다. 세대 가설은 사실 OO 패턴에 대한 관찰이었다 (Ungar의 SOAR는 Smalltalk-80 머신).

함수형 언어(OCaml, Haskell)도 비슷한 패턴 — 불변 자료구조를 자주 만든다. OCaml의 minor GC는 매우 효율적이고, Haskell의 GHC도 세대형이다.

반면 시스템 언어(C++, Rust)의 패턴:
- 스택 객체 우선
- in-place mutation
- 명시적 할당

이 패턴은 세대 가설을 *유발하지 않는다*. 객체가 적게 만들어지고, 만들어진 것은 명시적 수명을 가진다.

Go는 흥미로운 중간 지대 — OO 스타일이지만 escape analysis로 스택 우선. 결과적으로 *세대 가설이 약화*되었고, GC 설계가 그에 맞춰졌다.

즉 GC 알고리즘 선택은 *언어 패턴*과 분리할 수 없다. ARC가 Swift/Objective-C에 어울리는 이유도 같은 맥락 — Apple 생태계의 객체 모델이 OO 패턴이긴 하지만 *수명이 명확*하고 *임시 객체 사용이 비교적 적은* 스타일이다. Rust는 이를 더 극단화해 "임시 객체가 거의 없는" 코드를 강제한다.

요컨대 메모리 관리 모델은 *언어 의미론의 함수*다. "어떤 GC가 최고냐"는 잘못된 질문이고, "어떤 언어 패턴에 어떤 모델이 맞느냐"가 옳은 질문이다.

---

<div align="center">

**[⬅️ 이전: 표시-쓸기·복사·압축](./02-mark-sweep-copy-compact.md)** | **[다음: JVM GC — G1과 ZGC ➡️](./04-jvm-g1-zgc.md)**

</div>
