## 0. 주요 용어 정리
① DAO(Data Access Object) : DB 연결 및 조작과 관련된 객체<br>
② 결합도 : 모듈 간의 상호 의존도<br>
③ 응집도 : 모듈 내 요소들의 관련도<br>
④ IoC : 
⑤ Bean : 
③ 컨테이너 : 

## 0. Annotations
① Configuration : 빈 팩토리를 위해 오브젝트 설정을 담당하는 클래스에 붙여 스프링에게 알려줌
② Bean : 실제 오브젝트를 만드는 메소드에 붙임. 이 메소드의 이름이 빈의 이름이 됨<br>
=> getBean 함수로 호출
③

## 1. 리팩토링(Refactoring)<br>
외부 동작 방식의 변화 없이, 내부 구조를 변경하여 어플리케이션을 재구성하는 작업.<br>
코드 품질과 가독성↑, 생산성↑, 모듈 별 분리를 통해 변화에 효율적으로 대응이 가능하기 때문에 유지보수에 용이

### (1) 개방 폐쇄 원칙(Opened-Closed Principle)<br>
"모듈은 확장에는 개방되어있어야 하고 변경에는 폐쇄되어있어야 한다"라는 객체지향 설계 원칙(SOLID) 중 하나.<br>

⇒ 낮은 결합도 : 어플리케이션의 각 모듈들 간 상호 의존도가 낮아야 하고<br>
⇒ 높은 응집도 : 하나의 모듈 안에 있는 요소들은 서로 관련이 있어야 한다.

### (2) 객체지향 디자인 패턴

- **메소드 추출 기법(Extract Method)** : 로직 내의 공통된 부분을 하나의 메소드로 분리해서 재사용하는 방식
 
- **템플릿 메소드 패턴(Template Method Pattern)** : 슈퍼 클래스에 protected 메소드로 기본 로직을 만들고 서브 클래스에서 오버라이딩 할 수 있도록 하거나, 슈퍼 클래스에 추상 메소드를 만들고 서브 클래스에서 메소드 바디를 구현해서 사용하도록 하는 디자인 패턴

- **팩토리 메소드 패턴(Factory Method Pattern)** : 인터페이스와 다형성을 이용하여 서브 클래스에서 구체적인 오브젝트 생성 방식을 결정하도록 하는 디자인 패턴. 공통 추상 클래스(인터페이스)를 만들어 동작 방식을 결정하고, 서브 클래스들에서는 그를 상속받은 특정 객체를 끼워 넣어주는 방식.<br>
예를 들어, 자동차에 들어가야 할 바퀴의 규격과 모양을 정해주면, 서브 클래스들에서는 원하는 색깔, 디자인, 재질을 가진 바퀴를 만들어서 돌려주면 된다.

- **전략패턴(Strategy Pattern)** : 인터페이스를 이용해 특정 기능의 알고리즘을 분리하여 변경하여도 프로그램 전체의 동작에 영향을 미치지 않도록 하는 디자인 패턴. 개방 폐쇄 원칙을 매우 잘 지키고 있기 때문에 객체지향 프로그래밍에서 매우 자주 활용된다.<br>
즉, 클래스를 교체해가면서 사용할 수 있기 때문에 '대체 가능한 전략'의 디자인 패턴.


## 2. 제어의 역전(IoC, Inversion Of Control)
오브젝트 제어 권한을 위임받은 쪽에서 오브젝트를 생성해 공급해주는 방식. 설계가 깔끔해지고 유연성과 확장성이 좋아진다.

**라이브러리 vs 프레임워크**
- 라이브러리 : 
- 프레임워크 : 

### (1) 오브젝트 팩토리<br>
리팩토링을 통해 오브젝트의 생성 방법을 결정하고 오브젝트를 만들어서 돌려주는 공장을 따로 분리해낸 것.<br>
오브젝트 팩토리에는 어떤 객체가 어떤 모듈 안에서 사용되고 어디로 전달되는지에 대한 정보가 모여 있기 때문에 각 모듈들의 의존관계에 대한 설계도로 볼 수 있다.

### (2) Bean<br>
IoC가 적용되어 스프링이 제어권을 갖고 직접 만들고 관계를 부여하는 오브젝트.

### (3) Bean Factory<br>
(= Spring Container, Application Context)<br>
빈의 생성과 관계설정 등의 제어를 수행하는 IoC 오브젝트. 기본적으로 빈을 싱글톤으로 만들어 보관하고 있다가,
설정 파일에 나와있는 대로 넣어준다. 일관된 방식으로, 특정 팩토리 클래스의 이름을 알 필요 없이 쓸 수 있으므로 유용하다.
빈 팩토리를 확장한 어플리케이션 컨텍스트를 주로 사용한다.

기본적으로는 싱글톤 레지스트리라서 그냥 빈을 넣어주면 요청할 때마다 같은 오브젝트를 돌려주지만
scope를 바꾸면 request, singleton, prototype, session 타입으로 설정할 수 있다. 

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
: Spring framework의 여러 Dependency 추가 및 프로젝트 환경설정 등을 간편하게 해주는 도구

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