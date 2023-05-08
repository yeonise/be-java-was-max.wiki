## `build.gradle`

``` java
plugins { // 플러그인 선언
    id 'java' // Java 언어를 사용하여 소스 코드를 컴파일하고 JAR 아카이브를 빌드하는 데 필요한 기능을 제공
    id 'idea' // IntelliJ IDEA IDE에서 Gradle 빌드를 지원하는 데 필요한 기능을 제공
}

group 'codesquad'
version '1.0-SNAPSHOT'
sourceCompatibility = 11 // Gradle 빌드 스크립트에서 Java 컴파일러에게 사용할 소스 코드 버전을 지정하는 데 사용되는 속성

repositories {
    mavenCentral() // Maven 중앙 저장소에서 라이브러리와 플러그인을 검색하도록 선언
}

dependencies {
    implementation 'ch.qos.logback:logback-classic:1.2.3' // Java 언어용 로깅 프레임워크
    implementation 'com.google.guava:guava:29.0-jre' // Google에서 개발한 Java 프로그래밍용 유틸리티 라이브러리
    implementation 'com.github.jknack:handlebars:4.2.0' // Mustache 템플릿 구문을 따르는 템플릿 엔진

    // JUnit 5는 Jupiter API와 Jupiter Engine으로 구성되어 있다.
    // Jupiter API는 테스트 코드 작성에 필요한 API를 제공하고 Jupiter Engine은 테스트 실행에 필요한 엔진을 제공한다.
    testImplementation 'org.junit.jupiter:junit-jupiter-api:5.8.1' // JUnit 5의 Jupiter API를 테스트 코드 작성 시에 사용하기 위해 선언
    testRuntimeOnly 'org.junit.jupiter:junit-jupiter-engine:5.8.1' // JUnit 5의 Jupiter Engine을 테스트 실행 시에 사용하기 위해 선언
    testImplementation 'org.assertj:assertj-core:3.16.1' // 다양한 테스트 메소드들을 제공하며 가독성 높은 테스트 코드 작성을 지원
}

test {
    // JUnit Platform은 JUnit 5를 실행하는 역할을 하며, Jupiter Engine은 JUnit Platform 위에서 동작한다.
    useJUnitPlatform() // 호출 시 Gradle은 JUnit Platform을 로드하고 Jupiter Engine을 이용하여 테스트를 실행
}
```

<br/>

## `logback`

로깅(logging)이란 애플리케이션이 동작하는 동안 **시스템의 상태나 동작 정보를 시간순으로 기록하는 것**을 의미한다.

로깅은 개발 영역 중 '비기능 요구사항'에 속한다. 즉, 사용자나 고객에게 필요한 기능은 아니라는 의미이다. 하지만 로깅은 디버깅하거나 개발 이후 발생한 문제를 해결할 때 원인을 분석하는 데 꼭 필요한 요소다.

자바 진영에서 가장 많이 사용되는 로깅 프레임워크는 **LogBack**이다. LogBack이란 log4j 이후에 출시된 로깅 프레임워크로서 slf4j를 기반으로 구현됐으며, 과거에 사용되던 log4j에 비해 월등한 성능을 자랑한다. 또한 스프링 부트의 `spring-boot-starter-web` 라이브러리 내부에 내장돼 있어 별도의 의존성을 추가하지 않아도 사용할 수 있다.

<br/>

### LogBack의 특징

  - 5개의 로그 레벨(TRACE, DEBUG, INFO, WARN, ERROR)를 설정할 수 있다.
  - 실제 운영 환경과 개발 환경에서 각각 다른 출력 레벨을 설정해서 로그를 확인할 수 있다.
  - LogBack의 설정 파일을 일정 시간마다 스캔해서 애플리케이션을 재가동하지 않아도 설정을 변경할 수 있다.
  - 별도의 프로그램 지원 없이도 자체적으로 로그 파일을 압축할 수 있다.
  - 저장된 로그 파일에 대한 보관 기간 등을 설정해서 관리할 수 있다.

> log4j(Log for Java): 2000년에 최초 출시된 Apache 재단의 로깅 라이브러리.  
slf4j(Simple Logging Facade for Java): 2006년에 출시된 로깅 추상화 라이브러리. 다른 로깅 라이브러리들과의 연결을 용이하게 하기 위한 인터페이스를 제공.  
LogBack: 2009년에 log4j의 창시자인 Ceki Gülcü에 의해 개발된 로깅 라이브러리. log4j를 개선.

<br/>

### LogBack 설정

일반적으로 `classpath`에 있는 설정 파일을 자동으로 참조하므로 LogBack 설정 파일은 `resource` 폴더 안에 생성한다. 파일명의 경우, 일반적인 자바 또는 스프링 프로젝트에서는 `logback.xml`이라는 이름으로 참조하지만 스프링 부트에서는 `logback-spring.xml` 파일을 참조한다.

> WAS는 스프링 부트 프로젝트가 아니기 때문에 `logback.xml`으로 설정한다.

``` xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE configuration>
<configuration>
	<appender name="STDOUT" class="ch.qos.logback.core.ConsoleAppender">
		<layout class="ch.qos.logback.classic.PatternLayout">
			<Pattern>%d{HH:mm:ss.SSS} [%-5level] [%thread] [%logger{36}] - %m%n</Pattern>
		</layout>
	</appender>
	
	<root level="DEBUG">
		<appender-ref ref="STDOUT" />
	</root>
</configuration>
```

- `<?xml version="1.0" encoding="UTF-8"?>` : 버전과 인코딩 방식 선언

- Appender 영역 : 로그의 형태를 설정하고 어떤 방법으로 출력할 것인지 설정
  - `class="ch.qos.logback.core.ConsoleAppender"` : 콘솔에 로그를 출력
  - FileAppender : 파일에 로그를 저장
  - RollingFileAppender : 여러 개의 파일을 순회하면서 로그를 저장
  - SMTPAppender : 메일로 로그를 전송
  - DBAppender : 데이터베이스에 로그를 저장
  - `<Pattern>%d{HH:mm:ss.SSS} [%-5level] [%thread] [%logger{36}] - %m%n</Pattern>` : 로그의 표현 형식을 패턴으로 정의

- Root 영역 : 설정 파일에 정의된 Appender를 활용하기 위해 Root 영역에서 Appender를 참조해서 로깅 레벨을 설정
  - 모든 패키지에 적용 예시
  ``` xml
  <root level="INFO">
    <appender-ref ref="console"/>
    <appender-ref ref="INFO_LOG"/>
  </root>
  ```
  - 특정 패키지에 적용 예시
  ``` xml
  <logger name="com.springboot.api.controller" level="DEBUG" additivity="false">
    <appender-ref ref="console"/>
    <appender-ref ref="INFO_LOG"/>
  </logger>
  ```
    - `name="com.springboot.api.controller"` : 패키지 단위로 로깅이 적용될 범위 지정
    - `level="DEBUG"` : 로그 레벨 지정
    - `additivity="false"` : 지정한 패키지 범위에 하위 패키지를 포함할지 여부를 결정 (default=true)

<br/>

### LogBack 적용

LogBack은 출력할 메시지를 Appender에게 전달할 `Logger` 객체를 각 클래스에 정의해서 사용한다. 다음과 같이 해당 클래스의 LOGGER 전역 변수로 `Logger` 객체를 정의한다.

``` java
private static final Logger LOGGER = LoggerFactory.getLogger(RequestHandler.class);
```

`Logger`는 `LoggerFactory`를 통해 객체를 생성한다. 이때 클래스의 이름을 함께 지정해서 클래스의 정보를 `Logger`에서 가져가게 한다.

<br/>

``` java
logger.debug("New Client Connect! Connected IP : {}, Port : {}", connection.getInetAddress(), connection.getPort());
```

`Logger`의 메서드를 호출한다. 설정한 로그 레벨과 그보다 높은 우선순위를 갖는 것들만 출력된다.

<br/>

## `guava`

Guava는 구글에서 만든 Java 프로그래밍을 위한 라이브러리로, Java의 표준 라이브러리에서 제공하지 않는 유용한 기능을 제공한다.

<br/>

### Guava의 주요 기능

1. 컬렉션 프레임워크 확장: 더 다양한 컬렉션 타입과 기능을 제공. _ex) Immutable Collections, Multimaps, BiMaps, Tables 등_
2. 문자열 처리: 문자열 처리를 위한 다양한 유틸리티를 제공. _ex) Strings, Joiner, Splitter, CharMatcher 등_
3. 입/출력 처리: 입/출력 처리를 위한 유틸리티를 제공. _ex) ByteStreams, CharStreams, Files, Resources 등_
4. 함수형 프로그래밍 지원: 함수형 프로그래밍 지원을 위한 유틸리티를 제공. _ex) Functions, Predicates, Suppliers, Optional 등_
5. 이벤트/리스너 프로그래밍: 이벤트/리스너 프로그래밍을 지원하는 유틸리티를 제공. _ex) EventBus_
6. 캐싱: 캐싱을 지원하는 유틸리티를 제공. _ex) CacheBuilder_
7. 타임스탬프: 타임스탬프 처리를 위한 유틸리티를 제공. _ex) Stopwatch_

<br/>

### Guava의 사용

``` java
package db;

import com.google.common.collect.Maps; // Guava 라이브러리 사용

public class Database {
    // Maps.newHashMap()는 Guava 라이브러리에서 제공하는 팩토리 메서드로, 내부적으로 new HashMap<>()를 호출하여 HashMap 객체를 생성한다.
    private static Map<String, User> users = Maps.newHashMap(); // Maps.newHashMap()는 null 값이 허용되지 않는 Map을 생성

    public static void addUser(User user) {
        users.put(user.getUserId(), user);
    }

    public static User findUserById(String userId) {
        return users.get(userId);
    }

    public static Collection<User> findAll() {
        return users.values();
    }
}
```