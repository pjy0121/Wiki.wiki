## 1. MVC 패턴
: 하나의 어플리케이션 동작에 필요한 요소들을 Model, View, Controller로 분리시킨 디자인 패턴

- **Model** : 클래스로 정의한, 어떤 정보를 담고 있는 객체(or POJO)<br>
- **View** : Model에 들어가있는 데이터를 UI에 나타내는 것과 관련된 코드(HTML, xml 등)<br>
- **Controller** : Model 객체에 대한 데이터 플로우 컨트롤, 데이터 플로우 과정에서 데이터가 바뀔 때마다 View를 업데이트<br>

#### 어플리케이션의 동작 절차
1. 사용자는 어플리케이션의 View를 보고 해당 뷰의 인터페이스(UI)를 통해 원하는 명령을 내린다.
2. 해당 인터페이스와 연결된 Controller 객체가 받아 사용자의 의중을 파악한다.<br>
(명령을 내리는 행위는 Controller 객체의 필드 메소드를 호출하는 행위이다. Controller는 Model 객체와 View 객체를
각각 필드로 갖고 있고, 해당 객체를 변화시키는 로직을 필드 메소드 안에서 호출한다.)
3. Controller는 Model이 갖고 있는 데이터를 조작하고 새로운 View를 만들어 업데이트 한다.
4. 사용자가 새로운 View를 보게 된다.

## 2. Spring Boot
: Spring framework의 여러 Dependency 추가 및 프로젝트 환경 세팅 등 설정을 간편하게 해주는 도구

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