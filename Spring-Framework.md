### 1. MVC 패턴

Spring Boot가 제공해줄 수 있는 것들
: Spring Boot offers a fast way to build applications. It looks at your classpath and at beans you have configured, makes reasonable assumptions about what you’re missing, and adds it. With Spring Boot you can focus more on business features and less on infrastructure.

: Spring Boot doesn’t generate code or make edits to your files. Instead, when you start up your application, Spring Boot dynamically wires up beans and settings and applies them to your application context.

The main() method uses Spring Boot’s SpringApplication.run() method to launch an application. Did you notice that there wasn’t a single line of XML? No web.xml file either. This web application is 100% pure Java and you didn’t have to deal with configuring any plumbing or infrastructure.

1. DI(Dependency Injection, 의존성 주입)

어떤 객체를 만들기 위해서는 다른 객체를 부품으로 사용해야할 수가 있다.
어떤 객체 내에서 다른 객체를 사용할 때 해당 객체에 '의존'한다고 말한다.<br>
예를 들어, 자동차 객체 A를 만들 때 앞 바퀴로 B타이어, 뒷 바퀴로 C타이어 객체를 사용해야한다면 A는 B, C에 의존성을 갖고 있는 것이다.<br>
- A객체 내에서 new키워드를 통해 B, C객체를 직접 생성해준다면 이것은 의존성을 직접 만들어주는 것이다.
- **외부에서 B, C 객체를 생성한 후 setter메소드나 A 객체의 생성자를 통하여 A에 집어넣어 줄 경우 의존성을 외부에서 주입한다고 한다.**

Spring에서는 후자를 채택하고 있으며 이를 DI라고 한다.

2. IoC(Inversion of Control, 제어 역행)

3. AOP(Aspect-Oriented Programming, 관점 지향 프로그래밍)