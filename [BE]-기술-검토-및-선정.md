# 언어 - Java 21

## 설명

Java 21은 2023년 9월 출시된 최신 LTS 버전으로, Virtual Thread, Pattern Matching 완성, Sequenced Collection 기능과 함께 등장하였습니다. **2031년까지 장기 지원이 보장**되기 때문에 안정적입니다.

## 다른 LTS 버전 비교

| 구분 | Java 8 | Java 11 | Java 17 | Java 21 | Java 25 |
| --- | --- | --- | --- | --- | --- |
| 이전 LTS 대비 성능, 운영 개선 포인트 | Java 7 대비: 람다/스트림 도입으로 병렬 처리 패턴 변화, JIT·라이브러리 개선 | 기본 GC가 G1 → 지연시간 안정성 개선, 런타임 관측 성숙 | 저지연 GC(ZGC, Shenandoah) 실사용 가능, JIT 런타임 최적화 누적 | Virtual Threads로 동시성 비용 구조 변화, ZGC 세대화로 GC 효율 향상 | Generational Shenandoah로 GC 효율 개선, AOT 최적화로 시작 시간 단축,  |
| 추가된 핵심 기능 / API | Lambda Expressions,  Stream API | 표준 HTTP Client, JFR 활용 강화 | Sealed Classes, Records, Pattern Matching | Virtual Threads, Sequenced, Collections, FFM API | Scoped Values, Flexible Constructor Bodies, Structured Concurrency |
| LTS 지원 종료 | 2030-12 | 2024-09 | 2029-09 | 2031-09 | 2033-09 |
| Spring Boot 호환 범위 | Boot 2.0 ~ 2.7(Boot 3+ ❌) | Boot 2.x (특히 2.7)(Boot 3+ ❌) | Boot 2.7 / 3.x / 4.0(Boot 3+ 최소 요구 버전) | Boot 2.7 (≤21)Boot 3.2+ / 3.4 / 3.5 / 4.0 | Boot 3.5.5+ / 4.0+ |

| 항목 | **Java 8** | **Java 11** | **Java 17** | **Java 21** | **Java 25** |
| --- | --- | --- | --- | --- | --- |
| **Thread 모델** | Platform Thread만 지원 | Platform Thread만 지원 | Platform Thread만 지원 | Platform Thread + Virtual Thread | Platform Thread + Virtual Thread(안정화) |
| **최대 스레드 수** | ~수천 개 (메모리·OS 제약) | ~수천 개 (메모리 제약) | ~수천 개 (메모리 제약) | ~수백만 개 (JVM 관리) | ~수백만 개 (JVM 관리) |
| **스레드당 메모리** | 약 1MB (OS 스레드 스택) | 약 1MB (OS 스레드) | 약 1MB (OS 스레드) | 수 KB (Virtual Thread) | 수 KB (Virtual Thread) |
| **컨텍스트 스위칭** | OS 레벨 (느림, 수십 μs) | OS 레벨 (느림, 수십 μs) | OS 레벨 (느림, 수십 μs) | JVM 레벨 (빠름, 수 μs) | JVM 레벨 (빠름, 수 μs) |
| **Executor 개선** | 기본 `ThreadPoolExecutor` | 기본 `ThreadPoolExecutor` | 기본 `ThreadPoolExecutor` | `newVirtualThreadPerTaskExecutor()` | `newVirtualThreadPerTaskExecutor()` |

### GC

| 구분 | Java 8 | Java 11 | Java 17 | Java 21 | Java 25 |
| --- | --- | --- | --- | --- | --- |
| 기본 GC (디폴트) | Parallel GC (서버 VM 기준) | G1 GC | G1 GC | G1 GC | G1 GC |
| 해당 버전에서 추가된 GC | 기존 Serial / Parallel / CMS / G1 성숙 | Epsilon GC (No-Op), ZGC (Experimental) | 신규 GC 자체는 없음※ ZGC·Shenandoah가 이미 포함 | Generational ZGC | Generational Shenandoah (정식)  |
| PermGen 영역 | 존재(Class 메타데이터 고정 크기) | 삭제 → Metaspace 도입 | Metaspace | Metaspace | Metaspace |
| PermGen / Metaspace 효과 | PermGen OOM 발생 가능 | Native 메모리 기반OOM 리스크 감소 | 동일 | 동일 | 동일 |
| Shenandoah GC | ❌ 미지원 | 백포트 가능  | Production Ready | Production Ready | Generational Mode (정식) |
| ZGC 상태 | ❌ 미지원 | Experimental | Production Ready | Generational ZGC (정식) | Generational ZGC (정식) |
| ZGC 최대 힙 | ❌ 미지원 | 4TB (Linux) | 16TB | 16TB | 16TB |
| ZGC 중단 시간 | ❌ 미지원 | < 10ms (목표) | < 10ms (목표) | < 1ms (Generational) | < 1ms (Generational) |

| **GC** | **Pause 특성** | **힙 확장성** | **Throughput** | **사용 사례** |
| --- | --- | --- | --- | --- |
| G1 | Region 단위, 100-200ms | 중대형 | 높음 | 범용 |
| Shenandoah | <10ms (예측 가능) | 초대형 (TB) | 약간 낮음 | 실시간/클라우드 |
| ZGC | <1ms (colored pointers) | TB+ | 낮음 | 극저지연 |
- G1: 예측 가능한 중간 수준의 pause 시간과 전체 처리량(throughput)의 균형을 목표로 설계된 GC입니다.
힙을 고정 크기의 연속된 영역이 아닌 다수의 Region으로 분할하고, 가비지가 가장 많은 Region부터 수거(Garbage-First)함으로써 전체 힙을 한 번에 멈추는 Full GC를 최소화하는 구조를 가지고 있습니다.
- Shenandoah GC: 힙 크기와 관계없이 예측 가능한 짧은 STW(Stop-The-World) pause 시간을 제공하는 것이 핵심 목표입니다. G1의 후속으로 큰 힙(수백 GB) 환경에서 G1의 긴 pause 문제를 해결하며, 대부분의 GC 작업을 동시에 수행합니다. JDK 15부터 안정화 되었고, JDK 25에서 Generational을 지원하면서 성능이 향상되었습니다.
- ZGC: 힙 크기와 관계없이 초저지연(ultra-low latency) 을 유지하는 것이 핵심 목표인 GC입니다. 모든 GC 단계(마킹, 재배치, 참조 처리)를 애플리케이션 스레드와 동시에(concurrent) 수행하여 STW(Stop-The-World) pause 시간을 일반적으로 10ms 이하, Generational ZGC 기준으로는 1ms 이하 로 제한하는 것을 목표로 설계되었습니다. JDK 21에서 Generational을 지원하면서 성능이 향상되었습니다.

## 선택 이유

### 1. Virtual Thread

기존에 자바 스레드 생성 시 JNI가 OS 커널에 스레드 생성을 요청하고, 자바 스레드와 커널 스레드를 매핑해주는 작업을 수행했습니다. 그렇기 때문에 스레드 생성에 한계가 있었고, Blocking 작업 시 다른 스레드가 커널 스레드를 점유하여 작업을 수행하는 컨텍스트 스위칭이 발생합니다. 스레드의 컨텍스트 스위칭은 프로세스의 컨텍스트 스위칭보다 비용이 저렴하다는 장점이 있었지만, 요청이 많은 환경에서는 많은 스레드가 생성되어 컨텍스트 스위칭 비용도 늘어나게 되었습니다.

이런 문제를 해결하기 위해 등장한 스레드 모델이 경량 스레드 모델인 Virtual Thread 입니다.

|  | **Thread** | **Virtual Thread** |
| --- | --- | --- |
| Stack 사이즈 | ~2MB | ~10KB |
| 생성시간 | ~1ms | ~1µs |
| 컨텍스트 스위칭 | ~100µs | ~10µs |

Virtual Thread는 스레드 생성 시 OS 스레드를 직접 생성 하지 않고, JVM 내부의 ForkJoin Pool을 통해 Carrier Thread(실제 작업을 수행하는 Platform Thread)와 매핑되어 JVM 내부에서 스케줄링 됩니다. 그래서 I/O 작업과 같은 Blocking 작업을 수행할 때 Carrier Thread에서 언마운트되고, 대기 중인 Virtual Thread가 마운트됩니다. 이런 컨텍스트 스위칭이 OS 커널 개입 없이 JVM 내부에서 이루어지기 때문에 비용이 저렴합니다.

https://techblog.woowahan.com/15398/

다모는 음식점 데이터 수집을 위해 카카오맵 API(외부 API)를 호출해야합니다. [카카오맵 API(음식점)](https://dapi.kakao.com/v2/local/search/category?category_group_code=FD) 해당 API는 한번 호출 당 최대 45개의 데이터만 조회할 수 있기 때문에 rect를 잘게 쪼개어 여러번 호출하여 음식점 리스트를 만들고, 이 리스트를 기반으로 네이버 지도 크롤링을 수행하여 음식점의 메뉴 정보를 추가해야합니다.

이런 상황에서 java 21의 Virtual Thread는 외부 API 호출 작업에서 저렴하고 빠른 컨텍스트 스위칭과 생성되는 스레드의 제약이 없기 때문에 다모의 음식점 데이터 수집의 시간을 줄여줄 수 있다고 판단되어 도입하기로 결정했습니다.

### 2. Generational ZGC

ZGC는 이제 막 생성된 객체와 오래된 객체 간의 구분이 없이 단일 세대로 이루어져 있어 GC 수행 과정에서 모든 객체를 대상으로 정리가 발생하기 때문에 CPU 활용 효율이 좋지 않다는 단점이 있습니다. 이에 대한 부수 효과로 새로운 객체가 메모리에 할당되는 속도가 GC가 메모리를 회수하는 속도보다 빠를 때 할당 지연(Allocation Stall)문제가 발생합니다.

이런 문제를 해결하기 위해 Java 21에서 Generational ZGC가 등장했습니다. Generational ZGC는 weak-generational hypothesis(약한 세대 가설)을 활용하기 위해 Heap을 두 세대(Young, Old)로 분리했습니다. 객체가 할당되면 자주 스캔되는 Young Genertaion에 배치되고, 객체가 오래 살아남으면 Old Genertaion으로 승격됩니다.

이렇게 세대를 나눔으로 인해 단일 세대 ZGC에서 Heap 전역에서 수행하던 GC 작업을 Young Generation에서 자주 스캔함으로써 CPU를 효율적으로 사용할 수 있게 되었습니다.

https://wiki.openjdk.org/spaces/zgc/pages/34668579/Main

https://openjdk.org/jeps/439

https://inside.java/2023/11/28/gen-zgc-explainer/

https://sungjk.github.io/2024/06/29/zgc.html

### 3. 확장된 Pattern Matching 정식 지원

```java
// 기존 방식
if (obj instanceof String) {
		String s = (String) obj;
    System.out.println(s.toUpperCase());
}

// pattern matching
if (obj instanceof String s) {
    System.out.println(s.toUpperCase());
}
```

기존에는 `instanceof` 로 타입 검사 후 직접 캐스팅을 해야하는 번거로움이 있었는데, Java 16부터 불필요한 형변환 없이 바로 타입 매칭이 되도록 개선되었습니다. 

```java
record Point(int x, int y) {}

// 기존 방식
static void printSum(Object obj) {
    if (obj instanceof Point p) {
        int x = p.x();
        int y = p.y();
        System.out.println(x + y);
    }
}

// record patterns
static void printSum(Object obj) {
    if (obj instanceof Point(int x, int y)) {
        System.out.println(x + y);
    }
}
```

Java 21부터는 Record 타입과 Pattren Matching이 결합되어, 내부 필드를 구조 분해 방식으로 바로 추출할 수 있도록 지원합니다. https://openjdk.org/jeps/440

```java
// 기존 방식
static String formatter(Object obj) {
    String formatted = "unknown";
    if (obj instanceof Integer i) {
        formatted = String.format("int %d", i);
    } else if (obj instanceof Long l) {
        formatted = String.format("long %d", l);
    } else if (obj instanceof Double d) {
        formatted = String.format("double %f", d);
    }
    return formatted;
}

// switch patterm matching
static String formatterPatternSwitch(Object obj) {
    return switch (obj) {
        case Integer i -> String.format("int %d", i);
        case Long l    -> String.format("long %d", l);
        case Double d  -> String.format("double %f", d);
        default        -> obj.toString();
    };
}
```

if문이 아닌 switch 식에서도 타입 비교를 지원하기 때문에 간결하게 코드를 작성하고, 형변환 없이 특정 타입의 변수로 사용할 수 있기 때문에 가독성이 향상되었습니다. https://openjdk.org/jeps/441

### 이 외에도 추가된 기능

- Sequenced Collections
- switch문 enum 사용
- Key Encapsulation Mechanism API

## Java와 Kotlin의 차이점

### 1. Null Safety(널 안정성)

```java
// Java
String name = null // 모든 참조 타입 nullable

Optional<String> optionalName = Optional.ofNullable(name); // Optional로 명시적 처리

System.out.println(name.length()); // NPE 발생!!
```

```kotlin
// Kotlin
var name: String = null // 컴파일 에러
var nullableName: String? = null // nullable임을 ?로 명시적 처리

var length = nullableName?.length // null이면 null 반환
var result = nullableName ?: "default" // 엘비스 연산자로 null일 경우 대체 값 반환
var length = nullableName!!.length // null이면 예외 발생
```

Java는 Optional을 사용하지 않는다면 런타임에 NPE 발생이 가능합니다. 반면에, Kotlin은 컴파일 타임에 null 체크를 강제하고, 에디터에서 nullable 타입을 null 체크 없이 사용할 경우 경고를 띄워줍니다.

### 2. 함수형 프로그래밍

```java
// Java
List<String> names = users.stream()
    .filter(u -> u.getAge() > 18)
    .map(User::getName)
    .toList();
    
// 함수를 변수에 할당 (번거로움)
Function<Integer, Integer> square = x -> x * x;

// 최상위 함수 불가능 (클래스 필수)
public class MathUtils {
    public static int add(int a, int b) {
        return a + b;
    }
}
```

```kotlin
// Kotlin
val names = users
    .filter { it.age > 18 }
    .map { it.name }

// 함수 타입
val square: (Int) -> Int = { it * it }

// 최상위 함수 (클래스 없이)
fun add(a: Int, b: Int) = a + b

// 확장 함수
fun String.isPalindrome(): Boolean {
    return this == this.reversed()
}

"racecar".isPalindrome()  // true
```

Java는 Stream API 중심, 클래스 기반으로 구현되는데, Kotlin은 함수가 일급 객체로 취급되어 함수형 프로그래밍이 가능하고 확장 함수와 클래스 없이 최상위에 함수를 선언할 수 있습니다.

함수형 프로그래밍은 다음과 같은 개념을 중요하게 생각합니다.

- 참조 투명성: 외부의 값에 영향받지 않으며 동일한 입력에 항상 동일한 결과를 반환하는 성질입니다.
- 불변성: 변수의 값을 한 번 설정한 후에는 변경할 수 없다는 개념입니다. 자바에서는 final 키워드, 코틀린에서는 val 키워드로 불변성을 구현할 수 있습니다.
- 순수 함수: 함수의 결과가 오직 입력에만 의존하고, 함수 호출이 부작용(side effect)을 일으키지 않는 함수를 의미합니다.

이러한 개념들을 잘 지키면서 코드를 작성하면 코드의 안정성, 테스트 용이성, 병렬 처리 용이성 등의 장점을 얻을 수 있습니다.

### 3. 생성자

```kotlin
// Java
public class User {
    private String name;
    private int age;
    private String email;
    
    // 기본 생성자
    public User() {
        this("Unknown", 0, "");
    }
    
    // 주 생성자
    public User(String name, int age) {
        this(name, age, "");
    }
    
    // 전체 생성자
    public User(String name, int age, String email) {
        this.name = name;
        this.age = age;
        this.email = email;
    }
}
```

```kotlin
// 주 생성자 (클래스 헤더에)
class User(
    val name: String,
    val age: Int,
    val email: String = ""  // 기본값
) {
    // 초기화 블록
    init {
        require(age >= 0) { "Age must be positive" }
    }
    
    var password: String = ""
    
    // 보조 생성자
    constructor(name: String, age: Int, email: String, password: String) : this(name, age, email) {
        this.email = email
    }
}

// 사용
val user1 = User("Bob", 30, "bob@example.com")
val user2 = User("Bob", 30, "bob@example.com", "1234")
```

Java는 여러 생성자를 명시적으로 작성했지만, Kotlin은 클래스 헤더에 필드를 선언하면 자동으로 주 생성자가 만들어지고, 기본값 선언 시 해당 값을 생성자로 주입 받지 않으면 기본값으로 설정된다.

### 4. Named Arguments

```kotlin
// Java
public class User {
    private String email;
    private String name;
    private int age;
    private String address;
    
    public User(String email, String name, int age, String address) {
        this.email = email;
        this.name = name;
        this.age = age;
        this.address = address;
    }
}

// 사용 시 - 순서를 반드시 기억해야 함
User user1 = new User("test@naver.com", "test", 25, "Seoul");

// 문제점 1: 인자 순서를 헷갈리기 쉬움
User user2 = new User("test", "test@naver.com", 25, "Seoul");  // 잘못된 순서!

// 문제점 2: 가독성이 떨어짐 - 무엇이 무엇인지 알기 어려움
User user3 = new User("john@gmail.com", "John", 30, "Busan");

// 해결책: Builder 패턴 사용 (코드가 길어짐)
User user4 = User.builder()
    .email("test@naver.com")
    .name("test")
    .age(25)
    .address("Seoul")
    .build();
```

```kotlin
// Kotlin
data class User(
    val email: String,
    val name: String,
    val age: Int,
    val address: String
)

// Named Arguments 사용
val user1 = User(
    email = "test@naver.com",
    name = "test",
    age = 25,
    address = "Seoul"
)

// 장점 1: 순서 변경 가능
val user2 = User(
    name = "test",          // 순서 바꿔도 OK
    email = "test@naver.com",
    address = "Seoul",
    age = 25
)

// 장점 2: 가독성 향상
val user3 = User(
    email = "john@gmail.com",
    name = "John",
    age = 30,
    address = "Busan"
)

// 장점 3: 일부만 명명 가능 (혼용)
val user4 = User("test@naver.com", "test", age = 25, address = "Seoul")
```

Kotlin은 named argument로 인해 기존 Java에서 사용하던 builder 패턴 없이도, 명시적으로 파라미터를 지정할 수 있습니다.

---

# 프레임워크 - Spring Boot 4.0.1 + Spring Framework 7.0

## 설명

Spring Boot는 Spring Framework의 수동 설정(데이터베이스 연결, 서버 실행 환경 구성, 라이브러리 버전 맞추기 등) 기본 작업을 자동으로 해주기 때문에 개발자가 비즈니스 로직에 집중할 수 있도록 해줍니다. 뿐만 아니라 **Starter 의존성 관리, 내장 서버(Embedded Tomcat 등)**를 제공하여, 복잡한 환경 설정 과정을 줄이고 최소한의 준비만으로 애플리케이션을 바로 실행할 수 있게 합니다.

Spring Boot 4.0 부터는 Java 21과 25 사용을 권장하고, Jakarta EE 11, Servlet 6.1, JPA 3.2, Bean Validation 3.1로 업그레이드 되었습니다.

## 버전별 비교 요약

| 항목 | Spring Boot 3.4.x | Spring Boot 3.5.x | Spring Boot 4.0.x |
| --- | --- | --- | --- |
| **호환 Java 버전** | **Java 17+**, 최대 **Java 24**까지 호환 ([Home](https://docs.spring.io/spring-boot/3.4/system-requirements.html)) | **Java 17+**, 최대 **Java 25**까지 호환 ([Home](https://docs.spring.io/spring-boot/3.5/system-requirements.html)) | **Java 17+**, 최대 **Java 25**까지 호환 ([Home](https://docs.spring.io/spring-boot/system-requirements.html)) |
| **GraalVM / Native Image 지원(문서상)** | Native Image 변환 지원, **GraalVM 22.3+** ([Home](https://docs.spring.io/spring-boot/3.4/system-requirements.html)) | Native Image 변환 지원, **GraalVM 22.3+** ([Home](https://docs.spring.io/spring-boot/3.5/system-requirements.html)) | Native Image 변환 지원, **GraalVM 25+** ([Home](https://docs.spring.io/spring-boot/system-requirements.html)) |
| **AOT(Ahead-of-Time)** | “AOT processing / Native” 기능군이 제품에 포함되어 있고, Native Image 빌드 흐름을 공식 지원(Gradle/Maven native build tools 등) ([Home](https://docs.spring.io/spring-boot/3.4/system-requirements.html)) | 동일 ([Home](https://docs.spring.io/spring-boot/3.5/system-requirements.html)) | 동일 + 문서 내에 **AOT Cache** 섹션이 별도로 존재(운영/빌드 최적화 관점에서 AOT 주변 정리가 더 강해짐) ([Home](https://docs.spring.io/spring-boot/system-requirements.html)) |
| **Auto-configure 모듈화** | “모듈화” 자체는 아님. 대신 **auto-config 대체/교체(replacements) 메커니즘** 도입(업그레이드/리팩토링 시 자동설정 진화가 쉬워짐) ([GitHub](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-3.4-Release-Notes?utm_source=chatgpt.com)) | (큰 줄기 변화는 4.0에 집중) | **핵심 변화**: `spring-boot-autoconfigure` 같은 큰 덩어리를 **더 작고 목적이 분명한 모듈들로 분해**(“complete modularization”, “smaller & more focused jars”). 의존성/스타터 구성이 더 엄격·명확해짐 ([Home](https://spring.io/blog/2025/11/20/spring-boot-4-0-0-available-now?utm_source=chatgpt.com)) |
| **서블릿/Jakarta 기준(추가로 유용)** | Servlet 6.0 계열(Tomcat 10.1 등) ([Home](https://docs.spring.io/spring-boot/3.4/system-requirements.html)) | Servlet 6.0 계열(Tomcat 10.1 등) ([Home](https://docs.spring.io/spring-boot/3.5/system-requirements.html)) | **Servlet 6.1+**, Tomcat **11.0.x** 등으로 상향 ([Home](https://docs.spring.io/spring-boot/system-requirements.html)) |
| **빌드 도구 기준(추가로 유용)** | Gradle 7/8, Maven 3.6.3+ ([Home](https://docs.spring.io/spring-boot/3.4/system-requirements.html)) | Gradle 7/8, Maven 3.6.3+ ([Home](https://docs.spring.io/spring-boot/3.5/system-requirements.html)) | Gradle **8.14+ 또는 9.x**, Maven 3.6.3+ ([Home](https://docs.spring.io/spring-boot/system-requirements.html)) |

## 선택 이유

### 1. auto-configure 모듈화

```java
// 이전
build.gradle:
├── spring-boot-starter-validation
│   └── spring-boot-autoconfigure (12.5 MB) 전체 포함
│       ├── ValidationAutoConfiguration ✅
│       ├── JpaAutoConfiguration ❌
│       ├── WebMvcAutoConfiguration ❌
│       ├── RedisAutoConfiguration ❌
│       └── 500+ other configs ❌
│
└── spring-boot-starter-data-jpa
    └── spring-boot-autoconfigure (12.5 MB) 중복
        ├── JpaAutoConfiguration ✅
        ├── ValidationAutoConfiguration ❌
        └── 500+ other configs ❌

// auto-configure 모듈화
build.gradle:
├── spring-boot-starter-validation
│   └── spring-boot-autoconfigure-validation (0.8 MB) 필요한 것만
│       └── ValidationAutoConfiguration ✅
│
└── spring-boot-starter-data-jpa
    └── spring-boot-autoconfigure-jpa (2.8 MB) 필요한 것만
        ├── JpaAutoConfiguration ✅
        └── HibernateJpaAutoConfiguration ✅
```

Spring Boot 4.0 이전에는 모든 starter가 하나의 거대한 spring-boot-autoconfigure 모듈을 공유했습니다. 이로 인해 실제로 사용하지 않는 auto-configuration 클래스가 모두 classpath에 포함되어 애플리케이션 시작 시 조건 평가 대상이 되었습니다.

Spring Boot 4.0부터는 auto-configure 모듈이 기능별로 세분화되어 각 starter가 자신에게 필요한 auto-configure 모듈만 참조합니다. 이를 통해 불필요한 auto-configuration 클래스가 classpath에서 제외되어 조건 평가 오버헤드가 줄어들고, 결과적으로 시작 시간, 메모리 사용량, 빌드 시간이 개선되었습니다.

### 2. GraalVM Native Image 생성 최적화

Spring Boot 4.0부터 GraalVM 24와 완전 호환되고, AOT(Ahead-of -Time) 처리 향상으로 빌드 시간 단축 및 메모리 사용량이 감소했습니다.

<aside>

AOT 컴파일은 런타임이 아닌 빌드 시점에 애플리케이션 일부를 사전 처리하므로 더 빠른 시작, 더 낮은 메모리 사용량, JIT 워밍업 불필요 등 장점이 있습니다.

https://docs.spring.io/spring-framework/reference/core/aot.html

</aside>

| Spring Boot 버전 | GraalVM 지원 | 주요 특징 |
| --- | --- | --- |
| **3.1-3.2** | 개선 | 주요 모듈 지원 확대 |
| **3.3-3.5** | 안정화 | 대부분 기능 지원 |
| **4.0** | 최적화 | 완전 통합, 성능 향상 |

GraalVM Native Image는 Java 애플리케이션을 **네이티브 실행 파일**로 컴파일하는 기술로 JVM 없이도 실행 가능한 바이너리 파일을 생성하는 기술입니다. GraalVM Native Image를 사용하면 다음과 같은 장점이 있습니다.

- 애플리케이션 실행 속도 향상
- 메모리 사용량 절감
- Docker 이미지 크기 최소화 가능

애플리케이션 시작 속도와 리소스 효율성을 챙길 수 있기 때문에 다모의 컨테이너 기반 클라우드 네이티브 환경에 적합하다고 생각했습니다.

https://kimseungjae.tistory.com/37

### 3. Spring Data JPA Derived Queries 성능 향상(Spring Data)

```java
public interface UserRepository extends JpaRepository<User, Long> {
    // Derived Query
    List<User> findByUsername(String username);
}
```

Spring Data JPA는 파생 쿼리를 구현하기 위해 JPA Criteria API를 활용했습니다. 해당 방식을 JPQL과 같은 문자열 기반 쿼리와 벤치마크 한 결과 문자열 기반 쿼리가 더 빠른 성능을 보였습니다. 

그래서 Spring Data JPA 4.0 부터는 파생 쿼리를 Criteria API 대신 문자열 기반 JPQL 쿼리로 렌더링하는 방법을 적용하여 파생 쿼리들이 `@Query` 로 작성된 쿼리와 동일한 성능을 얻게 됩니다.

### 4. AOT Repository(Spring Data)

```java
public interface UserRepository extends JpaRepository<User, Long> {
    List<User> findByEmailContainingAndAgeGreaterThan(String email, int age);
}

// 빌드 타임에 다음 코드가 자동 생성
@Generated
public class UserRepository__AOT implements UserRepository {
    
    @Override
    public List<User> findByEmailContainingAndAgeGreaterThan(String email, int age) {
        // 사전 생성된 쿼리
        return entityManager.createQuery(
            "SELECT u FROM User u WHERE u.email LIKE :email AND u.age > :age",
            User.class
        )
        .setParameter("email", "%" + email + "%")
        .setParameter("age", age)
        .getResultList();
    }
}
```

AOT Repository는 애플리케이션 시작 시점에 리플렉션과 프록시를 통해 동적으로 분석/생성하던 Repository 쿼리 메서드들을 **빌드 타임에 소스 코드로 미리 생성**해두고, 런타임에는 만들어진 코드를 바로 연결해서 사용하면 되기 때문에 더 빠르게 시작하고 더 적은 리소스로 예측 가능하게 동작할 수 있습니다.

https://www.bumsiku.kr/spring7-springboot4-release-overview

### 5. HTTP Service Clients 자동 설정 - Spring Framework 7.0

자바 인터페이스에 어노테이션을 추가하면 Spring이 자동으로 구현체를 생성합니다.

```java
@HttpExchange(url = "https://api.example.com")
public interface UserApiClient {
    
    @GetExchange("/users/{id}")
    User getUser(@PathVariable Long id);
    
    @PostExchange("/users")
    User createUser(@RequestBody UserRequest request);
    
    // 쿼리 파라미터 자동 처리
    @GetExchange("/users/search")
    List<User> searchUsers(
        @RequestParam String name,
        @RequestParam(required = false) Integer age,
        @RequestParam(defaultValue = "name") String sort
    );
    
    // 헤더 자동 추가
    @GetExchange("/users/me")
    User getCurrentUser(@RequestHeader("Authorization") String token);
}

@Service
@RequiredArgsConstructor
public class UserService {
    private final UserApiClient userApiClient;
    
    public User getUser(Long id) {
        return userApiClient.getUser(id);
    }
    
    public List<User> findUsers(String name) {
        return userApiClient.searchUsers(name, null, "createdAt");
    }
}
```

기존 RestTemplate은 Mock 설정이 복잡하여 테스트 하기 번거롭다는 단점이 있습니다. 또, URL을 문자열로 조립해야하기 때문에 오타가 발생할 수 있고, 코드와 설정이 반복적으로 작성된다는 문제가 있었습니다.

해당 방식은 선언형으로 간단하게 HTTP Client를 구성하고, 통합 설정 관리를 통해 반복적인 설정 코드를 한 곳에서 관리할 수 있습니다. 또, `Mockito.mock` 으로 간단하게 MockClient를 구성하여 테스트 용이성을 챙길 수 있습니다.

다모는 카카오맵API 호출과 AI 모델 호출 등 외부 API 사용이 많을 것으로 예상되어 간단하게 HTTP Client를 구성할 수 있는 해당 기능을 유용하게 사용할 수 있다고 생각하였습니다.

### 6. API Versioning 자동 설정 - Spring Framework 7.0

```java
@RestController
@RequestMapping("/api")
public class ProductController {
    
    @GetMapping(value = "/products", version = "1.0")
    public List<ProductV1> getProductsV1() {
        return productService.getProductsV1();
    }
    
    @GetMapping(value = "/products", version = "2.0")
    public List<ProductV2> getProductsV2() {
        return productService.getProductsV2();
    }
}
```

같은 API 더라도 v1, v2, v3 버전에 따라서 요청에 필요한 값과 응답값이 다른 API가 있습니다. 이 때 버전 관리 전략을 직접 구현하지 않고, 구조화된 버전 정책을 유지할 수 있습니다.

### 7. Jackson 3.0 - Spring Framework 7.0

Jackson은 Java 애플리케이션에서 JSON 데이터를 자바 객체로 변환하거나 그 반대로 변환해주는 라이브러리로 Spring Framework에서 컨트롤러 반환 객체를 JSON으로 자동 변환, JSON 요청 본문을 자동으로 자바 객체로 변환해줍니다.

Spring Framework 7.0 부터 Jackson 3.0 버전으로 업데이트 되었는데, 다음과 같은 의미 있는 개선을 제공합니다.

- 성능 향상: JSON 파싱과 생성 속도가 대폭 개선되어 대용량 데이터 처리에 유리
- 메모리 효율성: 메모리 사용량 최적화로 안정적인 애플리케이션 운영
- 최신 Java 기능 지원: Java 17 이상의 Records. Pattern Matching 지원

---

# 빌드 도구 - Gradle

## 설명

빌드 도구는 소스코드를 실행가능한 애플리케이션으로 만드는 도구입니다. 필요한 모든 의존 라이브러리를 다운로드해 컴파일, 테스트, 패키징하여 배포할 수 있도록 만들어줍니다. Java 생태계에서 대표적으로 사용하는 빌드 도구에는 Maven과 Gradle이 있습니다.

| 항목 | Maven | Gradle |
| --- | --- | --- |
| 설정 언어 | XML (pom.xml) | Groovy 또는 Kotlin (build.gradle / build.gradle.kts) |
| 빌드 스크립트 | 선언적 (Declarative) | 선언적 + 명령적 (Declarative + Imperative) |
| 빌드 성능 | 상대적으로 느림 | 캐싱 및 병렬 빌드로 인해 더 빠름 |
| **증분 빌드 / 캐싱** | 제한적 | **강력함**(빌드 캐시, Task 단위 재실행) |
| 의존성 관리 | 고정된 생명주기와 의존성 관리 방식 | 유연한 생명주기와 의존성 관리 방식 |
| 플러그인 생태계 | 방대한 플러그인 생태계 | 풍부한 플러그인 생태계, 다양한 커뮤니티 플러그인 |
| 빌드 구성 | 표준화된 구성 (Convention over Configuration) | 구성 가능성 높음 (Highly Configurable) |
| 학습 곡선 | 상대적으로 완만함 | 다소 가파름 |
| 확장성 | XML 기반으로 확장성 제한적 | Groovy/Kotlin 스크립트를 통해 높은 확장성 |
| 도구 통합 | IDE 및 CI 도구와의 통합이 잘 되어 있음 | IDE 및 CI 도구와의 통합이 잘 되어 있음, 특히 Gradle Wrapper 지원 |
| 생명주기 | 고정된 빌드 생명주기 (compile, test, package 등) | 유연한 생명주기 및 사용자 정의 태스크 가능 |

Maven은 Ant의 외부 라이브러리 관리 기능이 부족하다는 단점을 보완하여 외부 라이브러리를 자동으로 다운로드, 관리할 수 있는 기능을 제공합니다. `clean - validate - compile - test - package - verify - install - site - deploy` 라는 고정된 생명주기를 가지기 때문에 항상 전체 생명주기를 돌아 빌드 속도가 느리다는 단점이 있습니다.

Gradle은 2007년 JetBrains회사의 Hans Dockter가 개발한 오픈 소스 빌드 자동화 도구로 Apache Ant와 Apache Maven의 장점을 결합하여 만들었습니다. 빌드 실행 시 캐싱을 수행하여 이후 변경된 코드에 대해서만 빌드를 수행하기 때문에 Maven과 비교했을 때 빌드 속도가 빠르다는 장점이 있습니다.

## 선택 이유

| 빌드 도구 | clean build (초) | build (초) | Code change then build (초) |
| --- | --- | --- | --- |
| **Maven** | 43 | 17 | 18 |
| **Gradle** | 25 | 1 | 4 |
| **Gradle 개선율** | **42% 향상** | **96% 향상** | **77% 향상** |
- 50개의 메인 클래스와 50개의 테스트 클래스를 가진 10개의 하위 프로젝트. 총 1,000개의 클래스 규모에서 Gradle이 Maven보다 성능 우위
- Gradle 8.x(Spring Boot 4.0.1 호환)부터 Java 증분 컴파일 분석 로직이 개선되어 분석 속도와 메모리 사용량이 줄었고, 분석 결과를 빌드 캐시에 저장해 캐시 히트 시 증분 컴파일까지 바로 적용
- 의존성 해석 엔진이 최적화되어 빌드 시간과 리소스 사용량이 감소

Gradle은 증분 빌드, 빌드 캐시, 병렬 실행, 데몬 프로세스 등으로 Maven보다 훨씬 빠른 빌드를 제공해줍니다. CI 과정에서 캐싱 활용으로 변경된 부분에 대해서만 빌드를 수행하기 때문에 빠르게 배포, 테스트를 수행할 수 있고, 로컬 환경에서도 이러한 이점을 활용할 수 있다고 판단하여 Gradle을 선택하게 되었습니다.

 https://gradle.org/whats-new/gradle-8/

---

# RDBMS - MySQL 8.0

## 설명

RDBMS는 데이터를 행과 열로 구성된 테이블 형태로 저장하고 관리하는 소프트웨어로 데이터 간의 관계를 정의하여 데이터를 체계적이고 효율적으로 다룰 수 있습니다. 대표적으로 MySQL, MariaDB, PostgreSQL이 있습니다.

그 중 MySQL은 세계에서 가장 널리 사용되는 오픈 소스 관계형 데이터베이스 관리 시스템(RDBMS)으로 데이터 저장 및 관리에 사용되며, 안정성, 성능, 확장성, 사용 편의성을 갖추고 있습니다.

## 필요한 데이터 저장소의 조건

다모 서비스에서 데이터를 다루기 위해 다음과 같은 조건을 충족해야 했습니다.

### 1. 데이터 영속성 보장

- 사용자가 회원 가입을 하고, 그룹에 가입하고, 회식에 참석하는 모든 데이터가 영구적인 보존이 필요
- 데이터를 휘발성 있는 저장소가 아닌 하드디스크 or SSD에 보관하여 영구적으로 보존해야함

### 2. 비즈니스 규칙 보장을 위한 일관성 보장

- 회식 중복 참여 금지와 그룹 중복 참여 금지와 같은 비즈니스 규칙이 깨지면 서비스 로직이 심각하게 꼬일 수 있기 때문에 강한 일관성이 필요
- 컬럼 타입, NULL 제약, UNIQUE 제약, FK 관계를 정의하고 이를 통해 일관된 형태로 관리가 필요
- 조건에 어긋나는 데이터 저장을 사전에 차단하여 충돌 가능성 제거

### 3. 트랜잭션과 투표 결과 정합성 보장

- 회식 참석/불참석 투표 결과는 이후 참석자들의 개인 특성을 기반으로 장소를 추천하는 핵심 데이터
- 사용자가 참석을 눌렀는데, 투표자 수만 증가하고 사용자의 참석 투표 여부가 저장되지 않으면 문제가 발생
- 모든 작업이 하나로 처리되어 모두 성공하거나 모두 실패하는 원자성을 통해 데이터의 정합성 보장이 필요

이러한 이유로 다모 서비스는 스키마 기반 강한 일관성, 데이터 영속성, 트랜잭션 기반 정합성 보장이 필수적인 서비스 특성에 가장 적합한 RDBMS를 데이터 저장소로 선택했습니다.

## RDBMS 종류별 비교

| 비교 항목 | **MySQL** | **MariaDB** | **PostgreSQL** |
| --- | --- | --- | --- |
| 단순 SELECT 성능 | 단순 읽기(프라이머리 키 기반, 짧은 쿼리)에 최적화 | MySQL과 단순 읽기 성능은 비슷하거나 약간 개선된 수준 | MySQL/MariaDB 대비 미세하게 느림 |
| INSERT/쓰기 성능 | 단일 INSERT에서 빠른 편 | MySQL 대비 쓰기 처리량과 동시성을 강화 | 대량 INSERT나 동시 쓰기에서 높은 처리량 |
| 집계/통계 쿼리 성능 | 단순 SUM/COUNT 정도의 집계는 충분히 빠름
다중 JOIN, 서브쿼리, 복잡한 GROUP BY/윈도우 함수가 많은 분석성 쿼리는 약함 | MySQL보다 플래너와 인덱스 최적화가 개선 | 복잡한 조인, 집계, 윈도우 함수·CTE에 강하고, 병렬 쿼리와 다양한 인덱스(GIN/BRIN 등) 덕분에 대규모 집계/통계, OLAP 성격 쿼리에서 우수한 성능 |
| **SQL 표준 준수** | 보통 수준 | 보통 수준 | **높음** |
| **읽기 성능** | **빠름**(read-heavy) | MySQL보다 빠름 | 우수 |
| **쓰기/동시성** | 강함 | 강함 | 복잡 + 장시간 트랜잭션도 강함 |
| **트랜잭션 / ACID** | 지원(InnoDB) | 지원 | **강력한 ACID 보장** |
| **인덱스 기능** | B-Tree, Fulltext | B-Tree, Fulltext | B-Tree, GiST, GIN, Partial |
| **운영 난이도** | **낮음** | 낮음~보통 | **보통~높음** |
| **커뮤니티/생태계** | 매우 큼 | 큼 | 매우 큼 |
| **성능 특성** | 읽기 성능 우수, 단순 트래픽 강점 | MySQL 대비 일부 워크로드 개선 | 쓰기/복잡 쿼리/대용량 처리 강점 |

다모 서비스의 기능을 고려했을 때 다음과 같은 이유로 **MySQL 8.0**으로 최종 결정하였습니다.

- 단순 SELECT/INSERT 쿼리의 비중이 매우 크고, 복잡한 집계/통계 쿼리가 많지 않음
- 짧은 운영 기간에 적용할 수 있는 낮은 운영 난이도와 커뮤니티 생태계가 크기 때문에 트러블 슈팅 시 많은 관련 자료 탐색과 유지보수가 쉬움
- MySQL 5.7 대비 Read/Write 워크로드 2배 향상, Descending Index, REDO 로그 개선, UTF8MB4 문자열 정렬 20배 향상

https://www.cloverinfotech.com/top-10-reasons-to-upgrade-to-mysql-8-0-today/

---

# ORM - JPA(Hibernate) & Spring Data JPA

## 설명

ORM은 객체와 관계형 데이터베이스 사이의 패러다임 불일치(객체지향의 문법과 데이터베이스의 문법이 다른 상황)를 해결하기 위해 사용되며 자바의 객체와 데이터베이스 테이블을 자동으로 연결하고 매핑하여 객체 지향 코드로 데이터를 조작할 수 있게 해주는 기술입니다.

JPA(Java Persistence API)는 ORM이라는 개념을 자바 진영에서 표준으로 정립한 명세, 인터페이스 모음으로 객체와 관계형 데이터베이스 간의 매핑을 정의하는데 사용됩니다. JPA의 구현체로는 Hibernate가 있고, JPA 표준이 탄생하기 이전부터 표준처럼 자리 잡았으며 JPA 명세 자체가 Hibernate를 토대로 만들어졌습니다.

Spring Data JPA는 JPA를 한 번 더 추상화해서 CRUD 메서드 제공, 동적 쿼리, 페이징, Auditing 등의 기능을 개발자가 쓰기 편하게 만들어준 도구입니다.

## 선택 이유

다모는 다음과 같은 이유로 JPA(Hibernate)와 Spring Data JPA를 채택하게 되었습니다.

### 1. 별도의 구현 없이 영속성 컨텍스트를 활용한 쓰기 지연

```java
@Transactional
public void saveUsers(List<User> users) { // user 50명
		// batch size = 50 
		// INSERT 쿼리 1번 수행
		userRepository.saveAll(users);
}
```

다모는 snowflake 알고리즘을 사용해서 애플리케이션에서 키를 생성하는 전략을 채택하고 있기 때문에, 별도의 구현 없이 batch size 설정으로 영속성 컨텍스트를 통해 쓰기 지연을 활용할 수 있습니다. 객체를 저장하는 작업 수행 시 데이터 베이스로 바로 INSERT 쿼리를 수행하지 않고, 영속성 컨텍스트에 저장해두었다가 `flush` 시점에 묶어서 처리하기 때문에 데이터베이스 접근을 최소화 할 수 있습니다.

### 2. 자주 사용하는 CRUD 기능 쿼리를 메서드로 제공

```java
public interface UserRepository extends JpaRepository<User, Long> {
}

userRepository.save(user);
userRepository.findById(userId);
userRepository.deleteById(userId);
```

자주 사용하는 기본적인 CRUD 쿼리를 JpaRepository 상속만으로도 지원해주기 때문에 반복적으로 직접 SQL을 작성하지 않아도 되어 생산성이 향상됩니다.

### 3. 메서드 기반 쿼리 & `@Query` 작성 시 타입 안정성

```java
public interface MeetingRepository extends JpaRepository<Meeting, Long> {
    List<Meeting> findByGroupIdAndStatus(Long groupId, MeetingStatus status);
    
    @Query("SELECT m FROM Meeting m WHERE m.id = :meetingId")
    Meeting findByMeetingId(@Param("meetingId") Long meetingId);
}
```

기존 문자열 기반 쿼리는 오타가 발생할 가능성이 크고, 오타 발생 시 런타임 시점에 오류가 발생하였습니다. 

메서드 기반 쿼리와 `@Query` 에 쿼리를 작성할 때 IDE의 자동 완성 도움을 받을 수 있어 오타를 방지할 수 있고, 오타가 발생해도 애플리케이션 실행 시점에 오류를 발견할 수 있어 순수 문자열 기반 SQL보다 안전합니다.

JPA와 Spring Data JPA는 기존 문자열 기반 쿼리 작성에 타입 안정성을 추가하여 런타임 시점에 알 수 있던 오류를 애플리케이션 실행 시점에 알 수 있게 되었고, 반복적으로 작성하던 보일러플레이트 작성을 줄여줍니다. 또, Auditing과 페이징 같은 기능을 제공해주기 때문에 개발 속도가 향상됩니다. 성능 측면에서는 영속성 컨텍스트를 잘 활용하면 쓰기 지연과 애플리케이션 레벨에서 Repeatable Read를 특별한 구현 없이 사용할 수 있다는 장점이 있습니다.

하지만, 간편하다는 장점 뒤에 성능 저하를 유발할 수 있는 부분도 있습니다. N + 1문제와 쓰기 지연 사용 시 너무 큰 batch size 설정으로 발생하는 OOME 등을 유발하지 않기 위해서 연관 엔티티 조회 시 fetch join 사용과 적절한 batch size 설정이 필요합니다.

---

# Spring Security + OAuth 2 + JWT

## 설명

Spring Security는 인증, 인가, 세션 관리 등 전반적인 보안 기능을 제공하는 Spring 공식 보안 프레임워크입니다. 인증/인가, 비밀번호 암호화, 세션 관련 보안 설정, CSRF, CORS 등 공통적이고 반복적인 보안 요구사항을 체계적으로 관리할 수 있습니다. 뿐만 아니라 보안 로직과 비즈니스 로직이 분리되어 유지보수성이 향상되는 효과도 누릴 수 있고, 검증된 보안 아키텍처를 통해 애플리케이션의 안정성을 높일 수 있습니다.

OAuth 2를 통해 소셜 로그인(카카오 로그인)을 도입하여 서비스 자체 로그인 없이 사용자가 간편하게 회원가입 및 로그인을 할 수 있도록 합니다. Spring Security가 제공하는 OAuth2 Client 모듈을 활용하여 소셜 로그인을 구현하고, 내부적으로는 JWT를 발급하여 무상태 방식으로 인증/인가를 수행합니다.

## 선택 이유

### 1. 보안 로직과 비즈니스 로직을 분리

보안 기능은 모든 API에 공통적으로 적용되어야 하기 때문에 각 컨트롤러나 서비스에서 개별적으로 처리할 경우 코드 중복과 복잡도가 증가합니다. Spring Security는 Filter Chain 기반 구조를 통해 요청 진입 단계에서 인증/인가를 처리함으로써, 컨트롤러와 서비스 계층이 비즈니스 로직에만 집중할 수 있도록 합니다.

### 2. 검증된 보안 기능 제공

보안 기능인 CSRF 방어, CORS 제어, 비밀번호 암호화 등은 직접 구현하려면 고려해야 할 것이 많고, 작은 실수가 큰 보안 사고로 이어질 수 있습니다. Spring Security는 설정 몇 줄만 코드에 추가하면 검증된 보안 기능을 제공해주기 때문에 보안 로직을 안정적이고 간편하게 구성할 수 있습니다.

### 3. JWT 인증으로 무상태 인증/인가 구현

**세션 기반 인증**

- 사용자의 인증 정보를 서버 측 세션에 저장하고, 쿠키에 JSESSIONID를 발급하여 세션을 식별
- 사용자 정보가 서버측 세션에 저장되기 때문에 서버의 메모리 부담이 커지고, 확장 시 다른 서버에도 세션을 공유해야하기 때문에 확장성이 떨어짐

**JWT 기반 인증**

- 사용자의 인증 정보를 JWT로 생성하여 클라이언트 측에 저장하고, 요청 시 헤더 or 쿠키를 통해 서버로 전송
- 서버가 별도의 저장 공간을 할당하지 않아도 되고, 클라이언트 측에서 JWT를 저장하기 때문에 무상태(stateless)한 인증으로 확장성 측면에서 유리함
- 자체 포함형 토큰으로 필요한 정보를 자체적으로 가지며 헤더와 페이로드를 암호화한 서명(Signature)으로 무결성 보장

세션 기반 인증과 JWT 기반 인증 방식 중 서버의 메모리 부담이 없고 확장성 측면에서 유리한 JWT 인증을 채택하였습니다. 하지만, 클라이언트에서 토큰을 관리하는 만큼 저장 위치에 따라 보안 취약점이 존재합니다. 쿠키에 저장하고, 서버에서 쿠키에 저장된 JWT를 읽어 인증을 수행하면 CSRF 공격의 취약점이 되고, 로컬 스토리지에 저장하면 XSS 공격의 취약점이 됩니다.

그래서 다모 서비스에서는 클라이언트 측 메모리에 토큰을 저장하고, 요청시 Authorization 헤더에 토큰을 추가하여 인증하는 방식으로 구현할 것 입니다. 다만, 페이지 새로고침 시 토큰이 사라지게 되므로 Refresh Token 전략이나 재발급 플로우를 함께 고려할 예정입니다.

---

# In-MemoryDB - Redis

## 설명

In-Memory DB는 기존 데이터베이스가 디스크에 데이터를 저장하는 것과 달리, 메모리에 데이터를 저장하여 관리하는 데이터베이스입니다. 2000년대 이후 메모리 가격이 지속적으로 하락하면서 대용량 메모리 사용에 대한 경제적 제약이 완화되었고, 동시에 빅데이터 시대가 도래하면서 디스크 I/O 병목 문제가 심화되었습니다. 여기에 실시간 데이터 처리에 대한 요구사항이 증가하면서, 이러한 배경들이 맞물려 메모리를 주 저장소로 활용하는 In-Memory DB가 등장하게 되었습니다. 

대표적인 In-MemoryDB로는 Redis, Memcached, Hazelcast, Apache Ignite 등이 있습니다.

## In-MemoryDB 비교

| 특성 | Redis | Memcached | Hazelcast | Apache Ignite |
| --- | --- | --- | --- | --- |
| **자료구조** | String, List, Set, Sorted Set, Hash, Bitmap, HyperLogLog, Stream, Geospatial | String (단순 key-value) | Map, List, Set, Queue, MultiMap, Ringbuffer, ReplicatedMap | Cache, Map, Set, Queue, AtomicLong, AtomicSequence |
| **TTL 지원** | 키 단위 TTL 설정 가능 (초/밀리초), EXPIRE, EXPIREAT, TTL 명령어 제공 | 키 단위 TTL 설정 가능 (초 단위), 설정 시 지정 또는 touch로 갱신 | Entry 단위 TTL 설정 가능, idle time 및 time-to-live 지원 | Entry 단위 TTL 설정 가능, eager/lazy eviction 정책 지원 |
| **부가 기능** | Pub/Sub 메시징, Lua 스크립팅,  Sentinel (HA) Cluster 모드, 영속성 (RDB, AOF), Streams 등 | 멀티스레드, CAS (Compare-And-Swap), Binary 프로토콜 등 | 분산 컴퓨팅, 분산 락, Pub/Sub, MapReduce, 이벤트 리스너 등 | SQL 쿼리 (ANSI-99), ACID 트랜잭션, 스트리밍 처리, 영속성 (메모리+디스크) |
| **Spring Boot 연동성** | **매우 우수** | **우수** | **우수** | **우수** |
| **설정 복잡도** | 낮음 | 매우 낮음 | 중간 | 높음  |

다모 서비스는 다양한 자료구조 활용의 필요성, pub/sub, ttl, Spring Data Redis를 통한 Spring Boot와의 호환성 등의 기능을 복합적으로 제공하는 Redis를 사용하는 것으로 결정했습니다.

## 선택 이유

Redis는 키-값(Key-Value) 구조로 데이터를 저장하는 In-Memory DB 입니다. In-Memory 기반으로 동작하기 때문에 응답 속도가 빠르고, 다양한 자료구조를 지원하기 때문에 다양한 데이터를 저장할 수 있습니다. 또, 요청을 단일 스레드에서 순차 처리해 연산이 사실상 원자적으로 수행되고 레이스 컨디션 문제가 발생할 확률이 적습니다. 이러한 특징 덕분에 Redis는 캐싱, 세션/토큰 저장, 실시간 통계/랭킹 등 다양한 기능에 활용됩니다.

### 1. 반복적인 조회가 많은 데이터 캐싱으로 DB 부하 줄이기(Look Aside)

- 지난 7일간의 데이터를 바탕으로 만들어진 인기 식당 레이팅은 메인 페이지에서 모든 사용자가 지속적으로 조회하고, 다음날 0시까지 갱신되지 않기 때문에 캐싱에 적합합니다.
- 회식 참석자가 장소 투표를 진행하는 동안 추천 식당 목록(5개)은 반복적으로 조회되고, 투표 시작 시 푸시 알림 발송 후 순간적인 트래픽 급증 상황에서 DB부하를 분산할 수 있기 때문에 캐싱에 적합합니다.

### 2. 카운트 집계를 분리하여 DB 락 경합 및 데드락 방지하기(Write Back)

회식 참석자들이 추천 식당에 대해 투표를 진행할 때, 푸시 알림 전송 후 순간적인 트래픽 급증으로 추천 식당 테이블에 대한 UPDATE 쿼리가 집중되면 레코드 락 경합이 발생합니다. 특히 추천 식당 테이블을 갱신할 때 외래 키로 연관된 회식 및 식당 테이블의 레코드에 S-Lock이 설정되면서 UPDATE 작업이 지연되거나 데드락이 발생할 가능성이 있습니다. 이러한 동시성 문제를 해결하기 위해 카운트를 Redis에서 집계한 후 일정 시간마다 DB에 동기화하는 방식을 사용합니다.

### 3. 다양한 자료구조 활용 가능

- Sorted Set: 일 단위로 식당 레이팅에 필요한 리뷰, 추천/비추천, AI 추천 횟수 등이 발생할 때마다 Sorted Set으로 실시간 집계가 가능합니다. 이로인해 일 단위 배치 작업을 없앨 수 있고, 7일간의 sorted set 결과를 바탕으로 7일간 식당 레이팅도 생성할 수 있습니다.
- Hash: `vote:{추천 식당 PK}:counts` 형태를 키로 추천과 비추천 수를 value로 저장하고, 증감 명령을 원자적으로 수행할 수 있습니다.
- Set: 식당 데이터 수집 시 이미 수집한 rect(좌측 X 좌표, 좌측 Y 좌표, 우측 X 좌표, 우측 Y 좌표 형식)에 대해서 중복 수집 방지를 할 수 있습니다.
- String: 지난 7일간 인기 식당 레이팅을 JSON으로 직렬화하여 `restaurants:rating` 키에 저장하여 한번에 조회할 수 있습니다.

---

# Message Queue - Apache Kafka

## 설명

애플리케이션이 강하게 결합되어 있으면 다음과 같은 문제가 발생합니다.

- Consumer의 작업 지연으로 Producer도 지연되고, 요청 유실
- Consumer 장애 발생 시 Producer까지 장애 전파

이런 문제를 해결하고자 Message Queue라는 개념이 등장했습니다.

Message Queue는 Queue라는 선입선출(First In First Out) 자료구조를 채택해서 메시지를 전달하는 메세지 지향 미들웨어를 구현한 시스템으로 애플리케이션간의 결합을 낮추기 위해 등장했습니다. Message Queue에는 다음과 같은 장점이 있습니다.

- 비동기 처리: Producer가 Consumer에게 직접 전송하지 않고 큐에 저장하여 Consumer가 자신의 처리량에 맞게 비동기로 처리
- 낮은 결합도: 중간에 큐를 두기 때문에 Consumer의 장애 발생 시에도 큐에 저장하여 장애 전파를 방지하고, 효율적인 유지보수가 가능
- 신뢰성: Consumer가 장애 발생으로 작업을 수행하지 못해도 복구 후 큐에 저장된 메시지를 통해 재시도 가능

## Message Queue 비교

다모 서비스는 대용량 음식점 데이터 수집 파이프라인 구축 시 서비스 간 결합도를 낮추기 위해 Message Queue를 고려하고 있습니다. 그래서 대표적인 Message Queue 3가지를 비교해보았습니다.

| 항목 | RabbitMQ | Redis Stream | Kafka |
| --- | --- | --- | --- |
| 메시지 내구성 | 디스크 영속 가능 (queue durable + persistent message) | 메모리 기반 (RDB/AOF로 영속성 제공, 주기적 백업) | 디스크 기반 강력한 내구성 |
| 순서 보장 | Queue 단위 보장 (단일 consumer 조건) | Consumer Group 내 Consumer당 순서 보장 | Partition 내 순서 보장 |
| 처리량 | 중간 (수만 TPS) | 중상 (수만수십만 TPS) | 매우 높음 (수십만~수백만 TPS) |
| 메시지 소비 방식 | Push 기반 (consumer가 구독) | Pull 기반 (XREAD, XREADGROUP) | Pull 기반 (consumer가 polling) |
| 메시지 재처리 | Requeue / DLQ (Dead Letter Exchange) | PEL(Pending Entries List) + XCLAIM, XAUTOCLAIM | Consumer Group Offset 조정으로 재처리 |
| 운영 편의성 | 관리 UI 풍부(Management Plugin), 설정 직관적, 모니터링 용이 | 가장 단순 (Redis 명령어 연장선), 별도 UI 없음 | 복잡 (Zookeeper/KRaft, 클러스터 관리, 파티션/리밸런싱 튜닝 필수) |
| 확장성 | 수직 확장 중심, 클러스터링 가능하나 제한적 | Redis Cluster로 수평 확장 가능하나 Stream 샤딩 수동 관리 | 뛰어난 수평 확장 (파티션 추가) |
| 사용 사례 | 작업 큐, 비동기 작업 처리, RPC 패턴, 라우팅이 복잡한 메시징 | 실시간 이벤트 처리, 경량 스트리밍, fan-out, 알림 | 대규모 이벤트 스트리밍, 로그 수집, 데이터 파이프라인, CDC |

서비스 권역을 넓히게 된다면 더 많은 음식점 데이터 수집이 생길 것으로 예상 됩니다. 그래서 Partition을 추가하여 간편한 수평 확장, 다운스트림 추가에 유연한 확장성, 디스크 기반 로그 저장으로 유실 걱정 없는 Kafka를 사용하는 것으로 결정했습니다. RabbitMQ와 Redis Stream은 다음과 같은 이유로 선정하지 않았습니다.

- RabbitMQ: 다운스트림 확장 시 fan-out은 여러 큐/바인딩/재처리 정책이 얽히며 운영 복잡도 향상
- Redis Stream: backlog가 길어질수록 retention/메모리 설계 부담이 커짐

## 선정 이유

### 1. 대규모 음식점 데이터 수집의 구조적 문제

카카오맵 **카테고리 기반 장소 검색 API**는 다음과 같은 제약을 가지고 있습니다.

- `rect(좌측 X, 좌측 Y, 우측 X, 우측 Y)` 단위로 검색 범위 지정
- 하나의 rect 당 **최대 3페이지**
- 페이지당 **최대 15개 장소 반환**

이로 인해 서울 전역 음식점 데이터(약 12만 개)를 수집하기 위해서는 rect를 최대한 **작은 단위로 분할하여 음식점** 중복, 누락 없이 **API 호출** 수행해야 합니다. 페이지당 평균 10개 음식점이 조회된다고 가정하면, **약 12,000건 이상의 음식점 수집 이벤트 발생가 발생하게 됩니다.** 즉, 음식점 데이터 수집 과정 자체가 **대량의 이벤트를 안정적으로 생성하는 구조**를 요구합니다.

### 2. 서비스 별 처리량 불균형과 장애 전파 방지

```java
[음식점 데이터 수집 서비스] -> [메뉴 정보 크롤링 서비스]
```

해당 구조에는 명확한 문제가 존재합니다.

- 음식점 데이터 수집
    - API 호출 중심
    - 상대적으로 빠른 처리
- 메뉴 정보 크롤링
    - 외부 페이지 접근
    - 파싱, 네트워크 지연
    - **처리 시간이 길고 변동성 큼**

해당 구조로 음식점 데이터 수집 서비스와 메뉴 정보 크롤링 서비스가 결합되어 있으면 상대적으로 오랜 시간이 걸리는 크롤링 서비스의 작업 지연이 발생으로 장애가 발생할 수 있습니다. 이로인해 장애가 음식점 데이터 수집 서비스까지 전파가 되어 데이터 수집이 정상적으로 이뤄질 수 없게 됩니다.

```java
[음식점 데이터 수집 서비스] -> Kafka -> [메뉴 정보 크롤링 서비스]
```

두 서비스 사이에 Kafka를 두어서 음식점 데이터를 수집할 때마다 이벤트를 발행하여 Kafka에 저장하고 즉시 다음 작업을 수행합니다. 이후 크롤링 서비스에서는 자신의 처리량에 맞게 비동기적으로 이벤트를 소비하여 작업을 수행할 수 있습니다. 이렇게 되면 장애 발생과 장애 전파의 위험이 줄어들고, 일시적인 지연이나 장애가 발생해도 Kafka에서 안전하게 보관하기 때문에 안정적으로 데이터를 수집할 수 있습니다.

### 3. Consumer Group으로 인한 확장성
```java
                    ┌────────────────────────────┐
                    │  음식점 데이터 수집 서비스       │
                    │  (카카오맵 API 호출)          │
                    └──────────────┬─────────────┘
                                   │
                                   │  음식점 수집 이벤트 발행
                                   ▼
                         ┌───────────────────┐
                         │       Kafka       │
                         │ Topic: restaurant │
                         └───────────────────┘
                                   │
         ┌─────────────────────────┼─────────────────────────┐
         │                         │                         │
         ▼                         ▼                         ▼
┌───────────────────┐   ┌───────────────────┐   ┌────────────────────────┐
│ Consumer Group A  │   │ Consumer Group B  │   │ Consumer Group C       │
│ (메뉴 크롤링)        │   │ (리뷰 크롤링)        │   │ (예약 가능 날짜 크롤링)     │
│                   │   │                   │   │                        │
│ 메뉴 정보           │   │ 리뷰 정보            │   │ 예약 가능 날짜           │
│ 크롤링 서비스        │   │ 크롤링 서비스         │   │ 크롤링 서비스             │
└───────────────────┘   └───────────────────┘   └────────────────────────┘

```
다모는 음식점 데이터 수집 이후 해당 API로 부터 제공받지 못하는 메뉴, 리뷰, 예약 가능 날짜에 대한 추가 정보를 크롤링을 통해 수집할 예정입니다. 이 때 Kafka는 Comsumer Group이 각자의 offset을 가지며 하나의 음식점 데이터 수집 이벤트를 소비할 수 있기 때문에 다운스트림 작업이 추가될 경우 유연하게 확장할 수 있습니다.