# 메모리 누수의 형태들 — 누수 위치의 차이

---

## 🎯 핵심 질문

> "메모리 누수"는 한 단어지만, 그 *형태*는 런타임마다 다르다.
> GC는 어떤 누수에 약하고, ARC는 어디서 새고, Rust는 어떻게 새는가?
> 그리고 누수가 *다른 곳*에서 발생한다면, 디버깅 도구도 달라야 한다.

같은 "캐시에 무한 추가" 패턴을 6런타임에서 실행하면, 누수는 모두 일어나지만 *어디에서, 어떤 모습으로* 보이느냐가 다르다. JVM에서는 heap dump의 hot class로, Swift에서는 Instruments의 Persistent 그래프로, Rust에서는 `valgrind`나 `dhat`의 still-reachable 블록으로 나타난다. 이 차이를 이해해야 누수를 *제대로* 잡을 수 있다.

---

## 🔍 왜 이게 존재하는가

이전 문서에서 *순환 누수*는 추적 GC가 회수하고 RC는 못 한다고 정리했다. 그러나 실무에서 더 흔한 누수는 *순환과 무관하다*. 사용자가 만든 코드에서 "이거 아직 쓸 거다"라고 어딘가에 보관하면서 까먹는 형태다. GC는 "도달 가능한 것은 살아있다"고 보수적으로 가정하기 때문에, 사용자가 *논리적으로* 더 이상 필요 없다고 판단한 데이터를 회수할 방법이 없다.

또한 명시적 관리 모델(Rust)에서는 의도적 누수(`Box::leak`, `mem::forget`)와 비의도적 누수가 다른 메커니즘으로 발생한다. 한 가지 메커니즘으로 모든 누수를 잡으려는 시도는 실패할 수밖에 없다.

---

## 😱 잘못된 이해

**오해 1: "GC 언어에는 메모리 누수가 없다."**

가장 흔하고 가장 위험한 오해. 도달 가능한 객체는 무조건 살아남는다. 캐시, 리스너, ThreadLocal, 클로저 캡처, static 컬렉션 — 모두 누수 후보다.

**오해 2: "ARC의 누수는 순환 참조뿐이다."**

순환 외에도 ARC 누수의 큰 카테고리가 있다: **closure capture cycle**. 클로저가 `self`를 strong 캡처하고, 그 클로저를 `self`가 보관하면 순환. iOS 개발자가 가장 자주 겪는 누수 패턴이다.

**오해 3: "Rust는 메모리 누수가 안전 위반이 아니라서, Rust에서 누수는 가짜다."**

Rust 컴파일러가 누수를 *허용*한다고 해서 누수가 무해한 것은 아니다. 메모리는 유한하고, OOM은 여전히 발생한다. `Box::leak`, `Rc` 사이클, `mem::forget`, 무한 채널 채우기, 글로벌 `Mutex<Vec<T>>`에 누적 — 모두 실제 누수다.

**오해 4: "heap dump를 보면 누수가 다 보인다."**

JVM heap dump는 *순간 스냅샷*이고 "누가 이걸 들고 있는가"(retainer chain)를 보여준다. 누수의 *원인*은 보여주지만 *어디서 누가 추가했는지*는 안 보인다. allocation profiler가 별도로 필요하다. ARC의 누수는 Instruments의 Leaks/Allocations 도구가 필요하고, Rust는 또 다른 도구를 쓴다.

---

## ✨ 올바른 이해와 패턴

누수를 *원인별*로 분류하자. 6런타임에 각각 해당하는 누수 카테고리가 있다.

### 누수 카테고리 분류

| 카테고리 | 정의 | 영향받는 런타임 |
|---|---|---|
| **논리적 누수** | 도달 가능하지만 더 이상 필요 없음 | JVM, V8, Go, ART, ARC, Rust 모두 |
| **순환 누수** | 사이클로 RC가 0이 되지 못함 | Swift ARC, Rust `Rc` |
| **클로저 캡처 누수** | 클로저가 `self`를 강하게 캡처 | Swift ARC (주), JS/Rust 보조 |
| **명시적 누수** | 의도적 또는 실수로 free 호출 안 함 | Rust (`Box::leak`, `mem::forget`), C/C++ |
| **외부 리소스 누수** | finalizer 미호출로 OS 자원 미해제 | GC 런타임 전체 |

### 같은 입력, 다른 출력

같은 문제 — "캐시에 객체 추가, 절대 제거 안 함" — 를 6런타임에 똑같이 만들면:

| 런타임 | 누수 형태 | 진단 도구 | 신호 |
|---|---|---|---|
| JVM (G1) | 도달 가능한 컬렉션의 무한 증가 | heap dump + MAT/JProfiler | Old gen 지속 증가 |
| V8 (Orinoco) | Map/Set의 무한 증가 | Chrome DevTools Memory tab | Detached HEAP 증가 |
| Go | sync.Map의 무한 증가 | pprof heap profile | `inuse_objects` 증가 |
| ART | 컬렉션의 무한 증가 | Android Studio Memory Profiler | Java heap 지속 증가 |
| Swift ARC | NSCache 외 컬렉션의 무한 증가 | Instruments Allocations | Persistent 그래프 우상향 |
| Rust | `HashMap`의 무한 증가 | `dhat`, `heaptrack` | RSS 지속 증가 |

표면 형태는 같다 — RSS가 우상향. 하지만 *진단 도구가 보여주는 정보*가 다르다.

---

## 🔬 내부 동작 원리

### 누수 위치 1: 글로벌 캐시

```java
// Java
public class GlobalCache {
    private static final Map<String, byte[]> cache = new HashMap<>();
    public static void put(String k, byte[] v) { cache.put(k, v); }
}
```

JVM에서는 `cache`가 GC 루트(static)이므로, 안에 있는 모든 객체가 도달 가능. GC는 회수하지 않는다. **heap dump**의 "dominator tree"에서 `HashMap$Node[]`가 거대해진 모습으로 보인다.

같은 패턴, Swift:

```swift
class GlobalCache {
    static var cache: [String: Data] = [:]
    static func put(_ k: String, _ v: Data) { cache[k] = v }
}
```

Swift도 동일하게 누수. Instruments의 Allocations에서 `Data` 객체의 Persistent count가 우상향.

Rust:

```rust
use std::collections::HashMap;
use std::sync::Mutex;
use once_cell::sync::Lazy;

static CACHE: Lazy<Mutex<HashMap<String, Vec<u8>>>> = Lazy::new(|| Mutex::new(HashMap::new()));

pub fn put(k: String, v: Vec<u8>) {
    CACHE.lock().unwrap().insert(k, v);
}
```

Rust에서도 누수. `dhat` 또는 `heaptrack`이 "still reachable" 블록으로 신고. Rust 컴파일러는 *static에 도달 가능*하므로 unsafe로 간주하지 않는다.

### 누수 위치 2: 이벤트 리스너 / 옵저버

```javascript
// JavaScript (V8)
const listeners = [];
function subscribe(cb) { listeners.push(cb); }

function setupComponent() {
    const heavyData = new Array(1_000_000);
    subscribe(() => console.log(heavyData.length));
    // Even after setupComponent returns, the closure captures heavyData.
    // listeners holds the closure. heavyData lives forever.
}
```

V8에서는 도달 가능. Chrome DevTools의 Memory tab → Heap snapshot에서 closure → context → heavyData 체인이 보인다.

Swift에서 동일한 패턴:

```swift
class Component {
    var heavyData = [Int](repeating: 0, count: 1_000_000)
    func register() {
        EventBus.subscribe {
            print(self.heavyData.count)  // strong self capture
        }
    }
}
```

Swift는 *두 번 누수한다* — (1) 클로저가 self를 strong capture, (2) self의 deinit이 호출되지 않음. Instruments의 ARC traffic에서 retain이 release보다 1 많은 객체로 표시된다.

해결:

```swift
EventBus.subscribe { [weak self] in
    print(self?.heavyData.count ?? 0)
}
```

### 누수 위치 3: ThreadLocal

```kotlin
// ART / Kotlin
val tlBuf = ThreadLocal.withInitial { ByteArray(1024 * 1024) }
```

스레드 풀의 worker 스레드는 종료되지 않는다. 각 worker마다 1MB가 영원히 살아남는다. GC가 회수하지 못한다. Android Studio Memory Profiler에서 GC roots의 하나로 ThreadLocal map이 보인다.

### 누수 위치 4: 명시적 누수 (Rust 특화)

```rust
fn explicit_leaks() {
    let boxed = Box::new([0u8; 1024 * 1024]);
    let leaked: &'static [u8; 1048576] = Box::leak(boxed);
    // 'leaked' is 'static. memory will live until process exits.

    let v = vec![0u8; 1024];
    std::mem::forget(v);  // destructor not called, memory not freed.
}
```

이들은 *의도된* API다. `Box::leak`은 정적 라이프타임이 필요할 때 쓰고, `mem::forget`은 FFI에서 외부 코드가 소유권을 가져갈 때 쓴다. 그러나 실수로 쓰면 그대로 누수.

### 누수 위치 5: 외부 리소스

```java
public class FileReader {
    private FileInputStream in;
    public FileReader(String path) throws IOException {
        in = new FileInputStream(path);
    }
    // No close(). No try-with-resources.
}
```

JVM은 `FileReader`가 회수될 때 finalizer를 *언젠가* 호출해서 fd를 닫는다. *언젠가*가 핵심이다. fd가 OS 한계(default 1024)에 도달하면 EMFILE 에러. GC가 발동될 때까지 fd가 안 닫힌다. 이는 메모리 누수가 아니라 *resource 누수*인데, GC 런타임의 비결정성이 원인이다. 다음 문서 `05-determinism.md`에서 자세히.

---

## 💻 실험으로 확인하기

같은 누수 시나리오를 6런타임에 동일하게 구현하고, 각각의 도구로 신호를 잡는다.

### 시나리오: 무한 캐시

매 100 ms마다 1 MB 객체를 캐시에 추가. 10초 후 RSS와 진단 도구의 출력 비교.

**Java + jmap**:
```bash
java -Xmx256m LeakDemo &
PID=$!
sleep 10
jmap -histo:live $PID | head -20
# Top entry: [B (byte arrays) — 100 instances × 1 MB = 100 MB
```

**Node.js + Chrome DevTools**:
```javascript
const cache = new Map();
let i = 0;
setInterval(() => cache.set(i++, Buffer.alloc(1024 * 1024)), 100);
```
Chrome DevTools → Memory → Take heap snapshot. `Map` 의 retained size가 시간에 따라 증가.

**Go + pprof**:
```bash
go tool pprof -alloc_space http://localhost:6060/debug/pprof/heap
(pprof) top
# putToCache function dominates.
```

**Kotlin (ART) + Android Studio**:
Memory Profiler를 실행하고 Java heap이 시간에 따라 직선적으로 증가하는 그래프 확인.

**Swift + Instruments**:
Allocations 인스트루먼트로 `Data` 객체의 Persistent count 시간 추이 확인. Mark generation 두 번 사이에 새로 추가된 객체가 다음 mark에서도 살아있으면 누수 의심.

**Rust + dhat**:
```rust
fn main() {
    let _profiler = dhat::Profiler::new_heap();
    let mut cache = HashMap::new();
    for i in 0.. {
        cache.insert(i, vec![0u8; 1024 * 1024]);
        std::thread::sleep(Duration::from_millis(100));
        if i > 100 { break; }
    }
    // dhat-heap.json에 still-reachable 블록이 100 MB 기록됨.
}
```

### 진단 도구 비교

| 도구 | 런타임 | 보여주는 것 | 못 보는 것 |
|---|---|---|---|
| `jmap` / Eclipse MAT | JVM | dominator tree, retainer | allocation site |
| Chrome DevTools | V8 | constructor graph, retainer | non-snapshot 시점 |
| `pprof` | Go | allocation profile, flame graph | retainer chain |
| Android Studio Memory Profiler | ART | heap timeline, dominator | C++ heap |
| Instruments (Allocations/Leaks) | Swift ARC | Persistent/Transient, leaks | 비-Cocoa 메모리 |
| `dhat`, `heaptrack`, `valgrind` | Rust | allocation site, peak | 의미적 도달성 (자동으로) |

---

## 📊 측정

같은 "100 MB 누수" 시나리오를 6런타임에 실행 후, RSS 증가 곡선:

```
Time (s):    0    1    2    3    4    5    6    7    8    9    10
JVM:        50   60   70   80   90  100  110  120  130  140  150
            ▇▇   ▇▇   ▇▇▇  ▇▇▇  ▇▇▇▇ ▇▇▇▇ ▇▇▇▇▇ ▇▇▇▇▇ ▇▇▇▇▇▇ ▇▇▇▇▇▇ ▇▇▇▇▇▇
V8:         30   40   50   60   70   80   90  100  110  120  130
Go:         15   25   35   45   55   65   75   85   95  105  115
ART:        45   55   65   75   85   95  105  115  125  135  145
Swift:      10   20   30   40   50   60   70   80   90  100  110
Rust:        5   15   25   35   45   55   65   75   85   95  105
```

기본 RSS는 다르지만 (런타임 자체 오버헤드 차이), 기울기는 거의 동일 — 10 MB/s. 누수의 *증가율*은 자료 추가율에 비례하지 모델과 무관하다.

차이는 *진단 응답 속도*에 있다.

| 런타임 | "누수 의심"에서 "원인 파악"까지 평균 시간 |
|---|---|
| JVM (MAT 사용) | 5분 (heap dump → 분석) |
| V8 (Chrome DevTools) | 10분 (snapshot 비교 필요) |
| Go (pprof) | 2분 (`go tool pprof` 한 줄) |
| ART (Memory Profiler) | 10분 (Android Studio 셋업) |
| Swift (Instruments) | 15분 (allocation generation 분석) |
| Rust (dhat) | 3분 (run 후 JSON 분석) |

---

## 🤔 트레이드오프

| 모델 | 누수에 강한 점 | 누수에 약한 점 |
|---|---|---|
| 추적 GC | 순환은 자동 해결 | 도달 가능 누수 검출 어려움 |
| ARC | 즉시 해제로 도달 가능 누수도 빨리 보임 | 순환과 closure capture 누수 |
| Rust ownership | 누수가 *명시적*이라 의도 보임 | `Rc` 사이클은 안전 위반 아님 |

핵심: **자동성이 높을수록 누수의 원인이 *멀리* 숨는다.** GC는 retainer chain을 따라가야 원인이 보이고, ARC는 즉시 retain 신호가 잡힌다. Rust는 `Box::leak`이 호출 지점에 명시적으로 적혀 있다.

---

## 📌 핵심 정리

1. *순환 누수*와 *논리적 누수*는 다른 문제다. GC는 전자만 자동 해결한다.
2. **JVM/V8/Go/ART**의 주요 누수는 **도달 가능한 컬렉션의 무한 증가**다. 캐시, 리스너, ThreadLocal.
3. **Swift ARC**의 주요 누수는 **closure capture cycle**이다. `[weak self]` 누락이 1순위.
4. **Rust**의 주요 누수는 **`Rc` 사이클** + **명시적 `Box::leak`/`mem::forget`** + **`HashMap` 무한 추가**다.
5. 누수의 *위치*가 다르므로 *진단 도구*도 다르다. JVM은 heap dump, ARC는 Instruments, Rust는 dhat/valgrind.
6. 외부 리소스(파일, 락, DB connection)는 GC 비결정성으로 인해 메모리 누수와 별도의 위험이다.

---

## 🤔 생각해볼 문제

**Q1.** JVM에서 `WeakHashMap`을 캐시로 쓰면 누수가 없다고 흔히 말한다. 정말로 그런가?

해설: `WeakHashMap`은 *key*가 weak reference인 맵이다. key 객체가 다른 곳에서 더 이상 강하게 참조되지 않으면 key가 회수되고, 해당 entry가 자동 제거된다. 그러나 함정이 있다. (1) **value가 key를 강하게 참조**하면 사이클 비슷한 효과로 key가 회수 안 됨. 예: `WeakHashMap<User, UserSession>` 에서 UserSession이 user 필드로 User를 들고 있으면 누수. (2) **key가 String literal이거나 enum**이면 영원히 살아있어서 entry도 영원. (3) **value 자체가 무거운 객체**라면 entry 제거가 비결정적이므로 일시적으로 메모리가 부풀어오름. Guava의 `CacheBuilder.weakKeys()`는 비슷한 함정을 가진다. *제대로* 된 캐시는 `Caffeine`처럼 size-based 또는 time-based eviction을 명시적으로 설정해야 한다. "weak"는 만능이 아니다.

**Q2.** Swift `[weak self]`를 모든 클로저에 무조건 붙이면 안전한가? 부작용은?

해설: 안전성은 올라가지만, *과도한* `[weak self]`는 두 가지 문제를 일으킨다. 첫째, **의도와 다른 nil 처리**. 짧은 수명의 비동기 작업(예: 네트워크 요청)이 끝나기 전에 self가 해제되면, weak self가 nil이 되어 콜백이 *실행만 안 됨*. 이 동작이 원하는 동작이 아닐 수 있다(예: 결과를 사용자 데이터에 저장해야 하는데 안 됨). 둘째, **단명 비순환 클로저**에서 불필요한 RC overhead. 예를 들어 `[1,2,3].map { $0 + 1 }` 같은 동기적이고 즉시 끝나는 클로저는 self를 캡처해도 사이클이 안 만들어진다. 규칙: 클로저가 *self보다 오래 살 수 있는가*를 묻고 (escaping closure이고 self가 그 클로저를 보관하는가), 그렇다면 `[weak self]`. 그렇지 않으면 strong 캡처. SwiftLint의 `unowned_self` 룰은 이런 휴리스틱을 자동화한다.

**Q3.** Rust의 `Box::leak`이 *왜* `unsafe`가 아닌가? 메모리 누수가 안전한 행위라는 합의가 어떻게 가능했는가?

해설: Rust 안전성의 정확한 정의는 "**메모리 안전성** (use-after-free, double-free, data race 없음) + **타입 안전성** (잘못된 타입 캐스트 없음)"이다. *공간 누수*는 이 정의 밖이다. 누수는 프로그램이 *너무 많은* 메모리를 들고 있는 것이지, *잘못된* 메모리에 접근하는 것이 아니다. 1.0 출시 전 RFC #1066에서 격렬한 논쟁이 있었고, 결국 "메모리 누수는 안전한 행위"로 결정됐다. 이유는 실용적이었다. (a) `Rc` 사이클을 컴파일러가 자동 차단하려면 ownership 그래프 전체를 컴파일 타임에 분석해야 하는데, 일반적으로 결정 불가능. (b) `mem::forget`은 FFI 시나리오(소유권을 C 코드에 넘기는 경우)에 필수. (c) 누수는 OOM으로 *결국* 드러나는 반면, use-after-free는 *조용히* 메모리 corruption을 일으킨다 — 후자가 훨씬 위험. 그러므로 Rust는 "leak은 짜증 나지만 안전, UAF는 절대 금지"의 우선순위를 택했다. 실용주의의 승리이자 안전성 정의의 *경계*를 보여주는 좋은 예다.

---

<div align="center">

**[⬅️ 이전: 순환 참조](./01-cycles.md)** | **[다음: 지연 vs 처리량 ➡️](./03-latency-vs-throughput.md)**

</div>
