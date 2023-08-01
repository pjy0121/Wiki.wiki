* [소프트웨어 공학](#소프트웨어-공학)
   * [SDLC(Software Development Life Cycle)](#sdlcsoftware-development-life-cycle)
   * [Software Development Process Models](#software-development-process-models)
   * [UML(Unified Modeling Language)](#umlunified-modeling-language)

* [Object Oriented Programming](#object-oriented-programming)
   * [OOP의 과정](#oop의-과정)
   * [OOP의 주요 특성](#oop의-주요-특성)
   * [SOLID 원칙](#solid-원칙)
   * [Inheritance vs Association vs Aggregation vs Composition](#inheritance-vs-association-vs-aggregation-vs-composition)
   * [다형성](#다형성polymorphism)
   * [디자인 패턴](#디자인-패턴design-pattern)

* ⭕ issues
   * [절차지향(SASD) vs 객체지향(OOAD) 설계 방법론](#-절차지향sasd-vs-객체지향ooad-설계-방법론)
   * [다형성을 구현하는 방법 - Inheritance vs Composition](#-다형성을-구현하는-방법---inheritance-vs-composition)
   * [다중 상속의 문제점](#-다중-상속의-문제점)
   * [기능적 요구사항 vs 비기능적 요구사항](#-기능적-요구사항-vs-비기능적-요구사항)


# 소프트웨어 공학

## SDLC(Software Development Life Cycle)
<<작성 필요>><br> 

## Software Development Process Models
problem domain에 따라 적절한 소프트웨어 개발 방법론을 선택 혹은 혼합 적용하여 소프트웨어를 설계/구현해야 한다.

#### Waterfall Model
: SDLC의 각 단계를 한 단계씩 진행해나가는 전통적인 소프트웨어 개발 방법론.<br>
- 보통 한 번으로 끝나지는 않고 전체 과정을 여러 번 iteration한다.<br>
- 일반적으로 아주 소규모 프로젝트 혹은 요구사항이 확실히 정해져 있는 대규모 프로젝트에 주로 쓰인다.<br>
- 요구사항 변경, 잘못된 설계 등에 유연하게 대처할 수 없다는 단점이 있다.<br>

#### Iterative Model
: SDLC의 각 단계를 여러 cycle을 거치며 진행하는 소프트웨어 개발 방법론.<br>
- Incremental Model, Evolutionary Model, Component-Based Development(CBD), Iterative(Agile) Model, (Retional) Unified Process(UP) 등 많은 방법론들이 있었지만, 이제는 개념적으로만 남아 있고 거의 통합됐다고 보면 된다.<br>
- Waterfall 모델의 일부 단계에 반복을 추가하거나 여러 번의 prototype을 산출하여 feedback을 반영하거나 구현 범위를 나눠 각 구현 범위에 대해 아주 가벼운 설계를 포함한 SDLC를 진행한 후 합치는 등 여러 방식의 iteration 방식을 적용할 수 있다.<br>
- 요구사항이 불확실하거나 빠른 변화에 대응해야 하는 프로젝트에 적합하다.<br>

#### Agile Model
: Iterative Model 중 하나로, 보통 설계보다 개발에 중점을 두며, 매우 짧은 개발 주기로 돌아가는 XP(eXtreme Programming)나 테스트 중심의 TDD(Test-Driven-Development) 등이 쓰일 수 있다.<br>

#### Unified Process
: Iterative Model 중 하나로, OOAD 개발 방법론 중 사실상의 industry standard.<br>
- mini waterfall cycle을 3주 주기로 반복한다.

- 주요 특성<br>
(1) risk-driven<br>
    - Architecture-risky한(특정 Architecture로 구현되어야 하는) 요구사항들을 먼저 찾고, 여러 대안 Architecture들을 적용해보면서 적절한 Architecture를 결정한 다음 나머지를 구현해야 한다.<br>
    - valuable to client한(UI/UX같이 client가 민감하게 생각하는) 요구사항들을 먼저 찾고, 미리 구현해보고 피드백을 받아야 한다.
<<작성 필요>><br>

(2) client-driven<br>
iteration이 끝나면 requirement workshop을 한다.<br>
<<작성 필요>><br>

(3) architecture-centric<br>
<<작성 필요>><br>

- Development Cycle<br>
(1) inc.<br>
(2) Elaboration phase<br>
(3) Construction phase<br>
(4) transition phase<br>
<<작성 필요>><br>


## UML(Unified Modeling Language)
: 시스템을 분석, 설계 및 문서화하기 위해 사용되며, 소프트웨어 개발 과정에서 많은 이해 관계자들 간의 의사소통을 촉진하기 위해 사용되는 표준 시각적 모델링 언어. 본래 2.0에서 13개의 diagram이 있었으나, 2.2에서 profile diagram이 추가되어 14개가 되었다.<br>OOA에서는 Use Case Diagram이, OOD에서는 Sequence Diagram과 Class Diagram이 주가 된다.

![image](https://github.com/pjy0121/Wiki/assets/26163564/6efea82b-b50d-4080-8c2a-9aaedb2dae78)

#### Use Case Diagram
: external actor와 시스템에 대한 <u>기능적 요구사항</u>(Use Case)을 시나리오 기반의 텍스트와 그림으로 표현하는 diagram. 각각의 Use Case에 해당하는 시나리오를 텍스트로 적은 테이블(ex) Fully Dressed Form)까지 함께 작성하는 것이 좋다.<br>

- 구성 요소<br>

구성 요소 | 정의 | 표현 방식 | Description
:-------------: | ------------- | ------------- | -------------
**Actor** | 시스템과 상호작용하는 개체(entity) | 사람 모양 그림 | - 왼쪽에 그려지는 Actor(Primary Actor)는 시스템 외부에서 시스템과 상호작용하는 사용자 또는 외부 시스템을 나타낸다. 시스템의 기능을 사용하거나 시스템으로부터 정보를 받는 주체를 왼쪽 Actor로 선정하면 된다.<br>ex) 시스템의 사용자, 고객, 외부 서비스, 다른 시스템 등<br><br>- 오른쪽에 그려지는 Actor(Supporting Actor or Offstage Actor)는 주로 시스템 자체에 의해 수행되는 백그라운드 작업이나 시스템의 일부로서의 다른 부분을 나타낸다. 시스템 내부에서 동작하며 외부 사용자와는 직접적으로 상호작용하지 않는 주체를 오른쪽 Actor로 선정하면 된다.<br>ex) 시스템의 내부 프로세스, 자동화된 작업, 데이터베이스, 기타 서비스 등
**Use Case** | Actor와 연결되어 시스템이 수행하는 기능적인 요구사항을 나타내는 요소 | 동그라미와 Text | Use Case 안에 사용자 또는 Actor가 시스템으로부터 기대하는 결과를 기술한다. 따라서 하나의 Use Case "어떤 것을" 시스템이 "어떻게" 수행하는지를 나타낸다.
**Association(연관)** | Use Case와 Actor 간의 관계 | Actor와 Use Case 사이의 실선 | - 제어의 흐름을 의미한다. 단, 실행 순서를 의미하는 것은 아니다.<br>- 하나의 Actor가 여러 Use Case와 연관되거나, 하나의 Use Case가 여러 Actor와 연관될 수 있다.
**Include(포함)** | 하나의 Use Case가 다른 Use Case를 포함하는 관계 | 두 Use Case 사이의 점선 화살표와 ```<<include>>``` 표시 | - 어떤 기능을 행하는데 반드시 내부적으로 수행되어야 하는 기능을 의미하며, 두 Use Case 간의 선후관계를 의미하는 것이 아니다.<br>- 포함되는 기능 쪽에서 화살표가 시작되어 기본 기능 쪽으로 이어진다.<br>ex) 기본 Use Case : "티켓 구매", 포함 Use Case : "결제"
**Extend(확장)** | 하나의 Use Case가 다른 Use Case를 확장하는 관계 | 두 Use Case 사이의 점선 화살표와 ```<<extend>>``` 표시 | - optional한 추가 기능이 있는 상황에서 다른 Use Case를 확장하여 기능을 추가하는 것을 의미한다.<br>- 추가 기능 쪽에서 화살표가 시작되어 기본 기능 쪽으로 이어진다.<br>ex) 기본 Use Case : "티켓 구매", 확장 Use Case : "할인 쿠폰 적용"

ex)

<img width="515" alt="image" src="https://github.com/pjy0121/Wiki/assets/26163564/a4953b53-2588-4d01-a27f-34d397ac9297">

#### Sequence Diagram
Domain Model에 있는 객체들을 Role로 삼고 모든 Use Case들에 대하여 Use Case를 하나씩 가져 와서 operation(parameter 포함)으로 구성하고 이를 class diagram에 채워가는 방식으로 incremental하게 설계해나간다.<br>
동일한 객체가 여러 역할을 할 수 있기 때문에 Role이라고 부른다.<br>
Class Diagram에는 메소드 정의만 있고 body는 없기 때문에 body를 채울 때 Sequence Diagram에서의 호출 구조를 보면서 채우게 된다.

Role에서 다른 Role로 화살표를 이어 operation 실행 시나리오를 나타내고, 밑으로 갈수록 시간 순으로 뒤에 호출되는 것이다. 단, 두 시나리오 간 dependency가 없을 경우 실제 호출 순서는 바뀌어도 상관 없다. 네모 상자(execution specification)를 통해 메소드의 시작과 끝 지점을 표현한다.<br>
s1 :Sale은 Sale class의 instance s1 이라고 보면 되고, :Sale은 Sale class의 어떤 instance라고 보면 되고, instance 이름만 나타내고 클래스 이름도 생략해도 된다. instance가 없는 abstract class의 경우 ```<<metaclass>>```를 붙이면 된다. 여러 개일 경우 sales: ArrayList<Sale> 이런 식으로 표현해도 된다.<br>
Role 우측 상단에 1이라고 표기하면 Singleton 객체를 의미한다.<br>

밖에서 Role로 들어오는 메시지를 Found Message, 밖으로 나가는 메시지를 Lost Message라 부른다. 이 두 메시지는 호출에 시간 간격이 발생하지 않는다고 가정하는데, 반대로 호출부터 도달까지 시간이 걸리는 걸 표현하기 위해 대각선으로 그리는 Time-consuming Message가 있다. 보통 다른 네트워크 상에 있는 주체 간의 통신을 표현할 때 사용된다.<br>
화살표는 Synchronous(-▶), Asynchronous(ㅡ>), Response(<---)가 있는데, Sync는 return이 올 때까지 기다리는 방식이므로 대부분의 경우 Sync와 Response(ACK)의 세트를 사용한다. Response는 생략될 수 있다.<br> 다른 thread를 통해 실행시키는 명령만 Async를 사용한다. Instance Creation(new)을 할 때는 생성하는 쪽 Role을 생성되는 클래스 Role보다 위에 그리고, 정중앙에 점선(--->)이 들어가게 그린다.<br> delete를 할 경우엔 Synchronous(-▶)에 ```<<destroy>>```를 붙여주고 화살표 끝에 X로 표시한다.<br>

**Combined Fragments and Operators**<br>
여러 시나리오를 한 장에 압축하여 그리기 위해 존재하는 predefined types and operations<br>
<<사진 필요>><br>
alt : switch문<br>
: alt 범위 네모칸으로 감싼 후 점선으로 네모칸의 영역을 구분하고 맨 위에 ```[condition]```을 써주면 각 영역 별 하나의 case를 의미한다. default case의 대해서는 보통 [else]로 표현한다.<br> 
opt : else 없는 if문<br>
: opt 범위 네모칸으로 감싼 후 맨 위에 ```[condition]```을 써주면 조건 하에 실행되는 시나리오를 표현할 수 있다.
loop : for/while문<br>
: loop(min, max) 혹은 loop(min..max) 범위 네모칸으로 감싼 후 맨 위에 ```[condition]```을 써주면 조건 하에 최소 min번에서 최대 max번 반복 수행되는 시나리오를 표현할 수 있다.<br>
ex1) loop(3, 8)이면 3번째까지는 조건을 안 보고 무조건 실행하고 4번째부터는 조건 만족 시 실행하고, 8번까지 조건을 다 만족했더라도 9번째는 실행할 수 없다.<br>
ex2) loop(0, *)이면 처음부터 조건을 보고 계속 조건을 만족하면 무한 루프가 가능하다.<br>
break : loop break<br>
: 반드시 다른 네모칸 안에 속해야 하며, break 범위 네모칸으로 감싼 후 맨 위에 ```[condition]```을 써주면 조건을 만족할 때 break 네모칸 안의 시나리오를 실행한 뒤 밖의 네모칸도 탈출한다. 조건문을 만족하지 않으면 break 네모칸은 무시되고 밖의 네모칸 로직만 수행된다. 만약 자신을 감싸고 있는 네모칸이 없다면 전체 시나리오(전체 Sequence)의 종료를 의미한다.<br>
seq : dependency가 없는 시나리오들 사이에서의 순서는 뒤바뀔 수 있으니 가능한 모든 시나리오를 고려해야 한다는 표시임. 사실 seq가 없어도 이렇게 고려해야 함.<br>
<<사진 필요>><br>

이미 완성되어 있는 Sequence Diagram을 옆에 그려 놓고 ```sd 다이어그램이름``` 네모칸으로 감싸고 그걸 패키지화해서 ref 네모칸으로 그려서 재사용할 수 있다.<br>
<<사진 필요>><br>

iteration over a collection 기능도 확인하기<br>
<<사진 필요>><br>

<<작성 필요>><br>
#### Class Diagram
<<작성 필요>><br>



# SW Architecture
### ⭕ 절차지향(SASD) vs 객체지향(OOAD) 설계 방법론
**설계 방법론** | 절차지향(Structured Analysis and Design) | 객체지향(Object Oriented Analysis and Design)
:-------------: | ------------- | -------------
**주요 관심사** | data manipulation을 하기 위한 procedure들, 내부 동작을 위한 알고리즘과 자료구조 | 객체들, 객체들 간의 관계와 상호작용(object collaboration message passing) 
**개발 방식** | Top-Down Divide & Conquer 방식 | Bottom-Up
**주요 Diagram** | - SA : DFD(Data Flow Diagram)<br>- SD : Structed Chart | - OOA : Use Case Diagram<br>- OOD : Sequence Diagram, Class Diagram
**주요 특징** | - 데이터와 함수가 분리되어 있고 데이터가 함수로 전달되어 처리됨<br>- 데이터와 함수가 모두 외부로 노출됨<br>- 필요한 메모리를 직접 관리할 수 있기 때문에 메모리 사용 최적화, low-level 메모리 조작, 입출력 작업과 같은 시스템 수준 제어에 효율적<br>=> 하드웨어 제어가 필요한 low-level/임베디드 프로그래밍<br>- 코드의 재사용성이 낮고 복잡한 프로젝트의 관리가 어렵고 유지보수성이 떨어짐 | - 데이터와 관련 함수를 클래스로 묶어 객체를 통해 참조<br>- Encapsulation(캡슐화)를 통해 내부 데이터와 구현을 외부에 감추고 외부에서는 객체의 인터페이스를 통해 상호작용<br>- 여러 구성 요소가 얽혀 있는 복잡한 시스템 구현에 적합함
 

## OOP의 과정
OOA(Analysis) -> OOD(Design) -> OOI(Implementation)<br>

OOAD에는 UML Diagram들을 사용하며, 다음과 같은 과정을 한 단계씩 진행하는 Waterfall 방식이나 여러 Cycle을 거치는 Iterative한 방식으로 진행할 수 있다. 사실상의 표준은 Unified Process(UP) 기반의 Iterative OOAD이다.

```
(1) 모든 Use Case들을 다 찾는다.
(2) 객체들을 다 찾아서 Domain Model을 그린다.
-------------------------------------------------------- OOA ---------------------------------------------------
(3) (1), (2) 에서 찾은 모든 Use Case들에 대해 (4), (5)를 반복한다.
(4) Domain Model에 있는 객체들 사이에서 Use Case에 따른 시나리오를 파악하고, 이를 Sequence Diagram으로 나타낸다.
(5) Sequence Diagram을 통해 나온 operation들을 Class Diagram에 추가한다.
-------------------------------------------------------- OOD ---------------------------------------------------
(6) 설계에 입각하여 프로그래밍 & 테스팅한다.
-------------------------------------------------------- OOP ---------------------------------------------------
```

#### OOA
: problem domain에 대한 requirement, object identification 단계<br>
- 소프트웨어가 사용되는 환경의 application domain을 이해하고 기능적/비기능적 요구사항을 정의한다.<br>
    => Use Case Diagram과 SRS(Software Requirements Specification) 산출

- 정의된 요구사항에 따라 필요한 class와 object를 정의한다.<br>
    => 추상화된 개념적 모델(Domain Model) 산출
    => 클래스 다이어그램의 초안이 됨

#### OOD
: 추상적인 모델을 실제로 구현 가능한 객체로 만들고, 객체들 간의 상호작용을 정의하는 단계<br>
- 클래스들 간의 관계와 객체들이 가져야 하는 데이터(attribute)와 행위(operation)를 정의한다.<br>
    => static한 Class Diagram 산출

- 요구사항을 만족시키기 위해 객체들이 상호작용하는 구체적인 시나리오를 정의한다.<br>
    => dynamic한 Sequence Diagram 산출

#### OOI
<<작성필요>><br>


### ⭕ 기능적 요구사항 vs 비기능적 요구사항

분류 | 기능적 요구사항(Functional Requirements) | 비기능적 요구사항(Non-Functional Requirements, NFR)
:------: | ------ | ------
**정의** | 소프트웨어가 무엇을 해야 하는지, 사용자를 위해 제공하는 서비스와 기능이 무엇인지 기술 | 소프트웨어의 품질 특성이나 성능에 대한 제약조건들을 기술
**예시** | 입/출력, 데이터의 종류, 이루어지는 계산, 시점, 동기화 등 | 하드웨어 제약, 개발 환경, 사용할 개발 방법론, 품질 관련 제약 사항 등
**상세 예시** | - 사용자가 이메일을 작성할 수 있어야 한다.<br>- 사용자가 수신한 이메일을 읽을 수 있어야 한다.<br>- 사용자가 이메일을 삭제할 수 있어야 한다. | - 응답시간(Response Time): 이메일을 읽거나 보낼 때 시스템은 2초 이내에 응답해야 한다.<br>- 사용성(Usability): 사용자는 최소한의 훈련을 받고도 이메일을 쉽게 작성하고 관리할 수 있어야 한다.<br>- 보안(Security): 사용자의 이메일과 개인 정보는 암호화되어 전송되어야 한다.


## OOP의 주요 특성
#### Abstraction(추상화)
: 어떤 객체의 복잡한 세부 사항은 감추고 중요한 측면을 강조하는 프로그래밍 기법. 복잡한 대상을 추상화하여 단순한 객체로 모델링 한다. 현실의 대상을 클래스로, 클래스를 인터페이스로 추상화할 수 있다.

#### Encapsulation(캡슐화)
: 내부적으로 어떻게 동작하는지 몰라도 쉽게 사용할 수 있도록 하는 프로그래밍 기법. 객체가 외부에 노출해야 하는 부분과 노출하지 않아야 하는 부분을 명확하게 구분하여 정보 은닉(information hiding)이 가능하다.

#### Inheritance(상속) 
: 클래스를 계층화하여 기반 클래스가 가지고 있는 속성과 기능들을 파생 클래스가 가지게 하는 것. UML에서는 generalization이라고 부른다.
- is-a 관계(is a kind of : 파생 클래스 객체가 곧 기반 클래스 객체일 때)를 나타내는 경우에 적합하다.<br>
    ex) 컴퓨터는 전자기기이다.
- 클래스의 재사용성을 높이고 다형성을 이룰 수 있다는 장점이 있지만 상속은 기본적으로 파생 클래스에서 기반 클래스를 볼 수 있는 형태이므로 두 클래스가 서로 강하게 결합되며 캡슐화가 깨지는 방식이다. 상속을 남발하면 클래스 간의 결합도가 높아지고 의존성이 복잡해져 기반 클래스의 변경에 대해 파생 클래스의 구현을 바꿔야 하는 등 변화에 유연하게 대처하기 어렵다. 
- 다중 상속으로 인한 문제가 발생할 수 있다.

#### Polymorphism(다형성)
: 하나의 인터페이스로 context에 따라 각기 다른 구현으로 동작할 수 있는 능력. 즉 동일한 코드가 상황(객체의 종류)에 따라 다르게 동작하게 만드는 방법이다. 
- 상속과 함께 객체 지향 프로그래밍의 핵심 특징 중 하나이며, 여러 클래스들을 일관된 방식으로 다룰 수 있어 코드의 재사용성, 가독성, 유지보수성이 향상된다. 
- 인터페이스 혹은 상속을 통해 한 type의 참조 변수로 여러 type의 객체를 참조할 수 있도록 함으로써 객체(부품)를 다른 것으로 바꿔 낄 수 있도록 만들어 프로그램의 확장을 유연하게 한다. 

![image](https://user-images.githubusercontent.com/26163564/169324689-32cf7720-4d59-4b25-8b20-ec10e5896bb9.png)

- 기본적으로 다형성은 기반 클래스 멤버들이 주소 상에서 파생 클래스의 고유 멤버들보다 앞에 놓이기 때문에, 즉, 기반 클래스 타입의 객체를 기반 클래스의 타입으로 참조했을 때 객체의 시작 주소에 기반 클래스의 멤버가 들어있기 때문에 가능하다.

ex)
```cpp
class Animal
{
public:
    int age;
};
class Dog : public Animal
{
public:
    int color;
};
int main()
{
    Dog d;
    Dog* p1 = &d;
 
    /* 다형성을 이용한 upcasting */
    Animal* p2 = &d;
    p2->age = 10;    // 상속받은 멤버인 age가 고유 멤버인 color보다 앞에 있기 때문에 Animal형으로 가리켰을 때 age에 접근이 가능함
    p2->color = 10;    // compile error : 실제 메모리 상에서는 Dog 객체이기 때문에 color에 대한 공간은 있지만 Animal형으로 가리켰기 때문에 참조 불가
     static_cast<Dog*>(p3)->color = 10;    // Dog 고유 멤버에 접근 가능. 단, p2가 가리키는 곳에 Dog 객체가 들어있다는 것이 확실할 때만 사용
}
```

#### Composition : 객체를 다른 객체의 속성으로 포함 시켜 구현하는 방식.
- 객체 간의 결합도가 낮아 클래스 간 의존성이 줄어들고 런타임에 객체를 변경하거나 대체할 수 있는 동적 구성이 가능해 다형성을 이룰 수 있다는 장점이 있다. 하지만 추가적인 코드 작성이 필요하며, 여러 객체를 조합하면 복잡성이 증가할 수 있다.
- has-a 관계(어떤 객체가 다른 객체를 포함하는 관계일 때)를 나타내는 경우에 적합하다.<br>
    ex) 컴퓨터는 CPU를 가지고 있다.

### ⭕ 다형성을 구현하는 방법 - Inheritance vs Composition
다형성을 구현하는 방법에는 다음 두 가지가 있다.<br>

#### 상속(Inheritance)을 통한 구현
: 코드 재사용성이 높아 적은 코드로 간결하게 구현할 수 있으며, 클래스 간의 관계가 명확히 보인다는 장점이 있는 반면, 결합도가 높아 유지보수가 어려울 수 있고, 다중 상속으로 인한 문제가 발생할 수 있다.<br>

- 구현 과정<br>
(1) 부모 클래스에서 가상 함수(Virtual Function)를 선언하고 자식 클래스들에서 overriding 한다.<br>
(2) client 코드에서 부모 클래스의 포인터나 참조를 사용하여 다양한 자식 클래스 객체들을 처리하도록 코드를 작성한다.<br>
(3) runtime에 Virtual Table을 검색하여 객체의 실제 type에 따라 가상 함수가 동적으로 바인딩되어 적절한 자식 클래스 메소드가 호출된다.<br>

ex)
```cpp
#include <iostream>
using namespace std;

class Animal {
public:
    virtual void makeSound() {
        cout << "Some generic animal sound\n";
    }
};

class Dog : public Animal {
public:
    void makeSound() override {
        cout << "Woof!\n";
    }
};

class Cat : public Animal {
public:
    void makeSound() override {
        cout << "Meow!\n";
        }
};

int main() {
    Animal* animal1 = new Dog();    // Dog 객체를 Animal 포인터로 가리킴
    Animal* animal2 = new Cat();    // Cat 객체를 Animal 포인터로 가리킴

    animal1->makeSound();    // "Woof!"
    animal2->makeSound();    // "Meow!"

    delete animal1;
    delete animal2;

    return 0;
}
```

#### Composition을 통한 구현<br>
: 인터페이스를 통해 클래스 간 결합도가 낮추고 의존성을 최소화할 수 있으며 runtime에 동작할 객체를 동적으로 결정할 수 있다. 하지만 상대적으로 많은 wrapping 코드가 필요해져 복잡해진다.<br>

- 구현 과정<br>
(1) 인터페이스 혹은 추상 클래스를 설계하고 이를 구현하는 클래스들을 만든다.<br>
(2) 다형성을 적용할 클래스에 인터페이스 혹은 추상 클래스 type 멤버 변수를 포함시킨다(composition 시킨다).<br>
(3) client 코드에서 인터페이스나 추상 클래스에서 정의한 공통 메소드를 호출한다.<br>
(4) runtime에 composition된 멤버 변수의 type은 동적으로 결정되고, 실제 type에 따른 메소드가 호출된다.<br>

ex)
```cpp
#include <iostream>
using namespace std;

class AnimalSound {
public:
    virtual void makeSound() = 0;
};

class DogSound : public AnimalSound {
public:
    void makeSound() override {
        cout << "Woof!" << endl;
    }
};

class CatSound : public AnimalSound {
public:
    void makeSound() override {
        cout << "Meow!" << endl;
    }
};

class Animal {
private:
    AnimalSound* sound;

public:
    Animal(AnimalSound* sound) : sound(sound) {}

    void makeSound() {
        sound->makeSound();
    }
};

int main() {
    DogSound dogSound;
    CatSound catSound;

    Animal dog(&dogSound);    // DogSound 객체를 Animal 객체에 Composition
    Animal cat(&catSound);    // CatSound 객체를 Animal 객체에 Composition

    dog.makeSound();    // "Woof!"
    cat.makeSound();    // "Meow!"

    return 0;
}
```


## SOLID 원칙
: 객체지향 설계의 5대 원칙

원칙 | 의미 | 개념
-- | -- | --
SRP(Single responsibility principle) | 단일 책임 원칙 | 한 클래스는 하나의 책임만 가져야 한다.
OCP(Open/closed principle) | 개방-폐쇄 원칙 | 소프트웨어 요소는 확장에는 열려 있으나 변경에는 닫혀 있어야 한다. 즉, 쉽게 새로운 기능을 추가할 수 있으며 그로 인해 기존 코드 변경은 없어야 한다.
LSP(Liskov substitution principle) | 리스코프 치환 원칙 | 프로그램의 객체는 프로그램의 정확성을 깨뜨리지 않으면서 하위 타입의 인스턴스로 바꿀 수 있어야 한다.
ISP(Interface segregation principle) | 인터페이스 분리 원칙 | 특정 클라이언트를 위한 인터페이스 여러 개가 범용 인터페이스 하나보다 낫다.
DIP(Dependency inversion principle) | 의존관계 역전 원칙 | 프로그래머는 추상화에 의존 해야지, 구체화에 의존하면 안된다. 의존성 주입은 이 원칙을 따르는 방법 중 하나다.


### Inheritance vs Association vs Aggregation vs Composition
<<작성필요>><br>
Inheritance (상속) : 클래스 간의 계층 구조를 구축하는 데 사용

특징:
클래스 간의 계층 구조를 구축하는 데 사용됩니다.
부모 클래스(상위 클래스 또는 슈퍼 클래스)의 속성과 메서드를 자식 클래스(하위 클래스 또는 서브 클래스)가 상속받아 사용할 수 있습니다.
부모 클래스의 특성을 자식 클래스가 확장하거나 수정하여 다양한 기능을 구현할 수 있습니다.
차이점:
상속은 "is-a" 관계를 나타냅니다. 자식 클래스는 부모 클래스의 특성을 가지면서 그보다 더 구체화된 타입입니다.
부모 클래스의 멤버들은 자식 클래스에게 상속되어 사용될 수 있습니다.
자식 클래스는 부모 클래스의 멤버들을 재정의(오버라이딩)하거나 확장할 수 있습니다.
Association (연관 관계):

특징:
두 개의 클래스가 어떤 형태의 관계를 맺고 있는지를 나타냅니다.
한 클래스의 객체가 다른 클래스의 객체와 상호 작용할 수 있는 관계를 말합니다.
클래스 간의 의존성이 있으며, 객체 간의 연결이나 메시지 전달 등으로 구현될 수 있습니다.
차이점:
연관 관계는 단방향 또는 양방향일 수 있으며, 방향성을 가질 수 있습니다.
두 클래스 간에는 직접적인 의존성이 없으며, 독립적으로 존재할 수 있습니다.
Aggregation (집합 관계):

특징:
전체와 부분의 관계를 나타냅니다.
한 클래스의 객체가 다른 클래스의 객체들을 포함하고 있으며, 라이프사이클이 다를 수 있습니다.
부분 객체는 전체 객체와 독립적으로 존재할 수 있으며, 전체 객체가 사라져도 부분 객체는 계속 남을 수 있습니다.
차이점:
집합 관계는 "has-a" 관계를 나타냅니다. 전체 객체는 부분 객체를 소유하고 있습니다.
전체 객체는 부분 객체를 참조할 수 있지만, 부분 객체는 전체 객체를 참조할 수 없습니다.
Composition (구성 관계):

특징:
전체와 부분의 강한 관계를 나타냅니다.
한 클래스의 객체가 다른 클래스의 객체들을 포함하며, 라이프사이클이 동일합니다.
전체 객체의 생성과 소멸이 부분 객체에 직접적으로 영향을 미칩니다.
차이점:
구성 관계는 "contains-a" 관계를 나타냅니다. 전체 객체는 부분 객체를 포함하고 소유합니다.
전체 객체는 부분 객체를 참조하고 소유하며, 부분 객체는 전체 객체에 대한 의존성이 있습니다.
요약하면, 상속은 계층 구조를 구축하고 부모 클래스의 속성과 메서드를 자식 클래스가 상속받아 사용합니다. 연관 관계는 클래스 간의 상호 작용을 나타내고 의존성이 있습니다. 집합 관계는 전체와 부분의 관계를 나타내고 부분 객체는 독립적으로 존재할 수 있습니다. 구성 관계는 전체와 부분의 강한 관계를 나타내고 부분 객체는 전체 객체에 종속적입니다.

Association: 모든 오브젝트가 각자의 라이프사이클을 가지고 있고, 어떤 오브젝트가 다른 오브젝트를 소유하지는 않은 경우입니다.

ex) 많은 학생이 한 선생님에게 Association를 가질 수 있고, 한 학생이 여러 선생님에게 Association를 가질 수 있음. 하지만 누가 누구를 소유하거나 하지는 않습니다. 각자가 생성/소멸을 독립적으로 합니다.


Aggregation: Association의 특별한 경우인데, 모든 오브젝트가 각자의 라이프사이클을 가지고 있으며, 한 오브젝트가 다른 오브젝트를 소유하고 있는 경우입니다.

선생님이 어떤 부서에 Aggregation되어 있다고 합시다. 소속된 관계이기 때문에, 한 선생님이 여러 부서에 Aggregation될 수는 없습니다. 그렇다고 해서 부서가 소멸될 때 선생님도 소멸되는 것은 아닙니다. 이것을 "has-a" 관계라고 할 수 있습니다.


Composition: Aggregation의 특별한 경우인데, 이것을 "죽음의" 연관관계라고 부를 수도 있습니다. 강력하게 연관된 Aggregation이며, 자식 오브젝트는 자신의 라이프사이클을 가지지 않고, 부모 오브젝트가 소멸될 경우 자식 오브젝트도 함께 소멸됩니다.

집과 그 안의 방 사이의 관계라 할 수 있습니다. 집은 여러 개의 방을 가지고 있고, 방은 절대로 독립적인 라이프사이클을 가질 수 없습니다. 집을 소멸시키면, 방도 함께 소멸될 것입니다.

한 문제는 여러 개의 선택지를 가질 수 있고, 선택지는 여러 문제에 속할 수 없습니다. 문제를 소멸 시킬 때, 선택지도 함께 소멸될 것입니다.

### ⭕ 다중 상속의 문제점
C++은 다중 상속이 지원되지만 java는 다중 상속의 여러가지 위험성 때문에 지원하지 않는다.

- 다이아몬드 문제(Diamond Problem) : 클래스 D가 클래스 A로부터 파생된 두 개 이상의 클래스(B, C)로부터 상속을 받았다고 가정해보자. A의 함수를 B, C가 각자 overriding 했다면 클래스 D를 통해 해당 함수를 호출했을 때 어떤 함수가 불려야 하는지가 모호해지는 문제가 생긴다.
- 복잡성 증대 : 클래스들 간의 관계(의존성)가 매우 복잡해지며, 상속 받은 필드와 메소드에 대한 추적이 쉽지가 않다. 이에 따라 코드 가독성이 떨어질 수 있다.
- 결합도 증가 : 클래스 간의 결합도가 증가한다. 어떤 클래스의 변경에 의해 다른 클래스들이 영향을 받을 가능성이 높아져 소스코드 유지보수가 어려워질 수 있다.

## 디자인 패턴(Design Pattern)
: 자주 반복되는 소프트웨어 설계 문제들에 대하여 널리 알려진 해결책에 이름을 부여 한 것.<br> 
주로 1994년에 4명의 C++ 개발자가 쓴, GoF(Gangs Of Four)'s Design Patterns로 알려져 있는 책에서 소개한 23개의 디자인 패턴을 의미한다.

우리가 만나게 되는 설계 문제는 과거에 이미 해결된 문제일 가능성이 매우 크며, 그 성공적인 해결책들을 재사용함으로써 
- 개발 시간이 절약되고 생산성이 향상된다.
- 변화와 확장에 유연하고 잘 구조화된 객체지향 시스템을 설계할 수 있다.
- 개발자들 사이에서 간결하고 효과적인 의사소통 수단이 된다.

**패턴의 종류**

![image](https://github.com/pjy0121/Wiki/assets/26163564/9c3bc249-0c3c-4f87-9c89-9fb12c436fe6)

- Creational Patterns<br>
: 생성의 책임을 클라이언트가 갖는 것이 아니라 다른 클래스나 객체에게 위임하여 객체 간의 결합도를 낮추고 객체 생성의 복잡도를 숨기는 방법. 즉, 클라이언트는 new 연산자를 사용하지 않고도 객체를 제공 받을 수 있다.

- Structural Patterns<br>
: 클래스와 객체 조합하여 더 크고 복잡한 구조를 만드는 방법. 클래스들 사이의 관계를 조직화하고, 인터페이스를 통해 상호작용하도록 설계하여 유지보수와 확장을 용이하게 한다.

- Behavioral Patterns<br>
: 객체들의 행동 방식과 책임 분배에 초점을 맞춰 소프트웨어 구조를 단순화하고 유연성을 제공하는 방법.

각 디자인 패턴에 대한 설명은 양이 방대하여 다음 페이지에 기술.


#### (1) Prototype Pattern
: 견본이 되는 객체를 만들고 견본 객체를 복사(clone)해서 새로운 객체를 만드는 패턴.<br>
복사 생성자를 이용해 자신과 동일한 값을 가지는 객체를 생성하여 return하는 clone 메소드를 구현

```cpp
class Animal
{
    virtual Animal* clone() = 0;
    virtual ~Animal() {}
};

class Dog
{
    // overriding 시 상속 관계에 있는 type은 변경 가능(Animal* -> Dog*)
    Dog* clone() override
    {
        return new Dog(*this);    // 복사 생성자가 호출됨
    }
};
```

#### (2) Singleton Pattern




#### Abstract Factory Pattern
#### Factory-Method Pattern
#### Template-Method Pattern

#### Builder Pattern
공정 과정은 동일하지만 공정의 결과로 다양한 객체가 생성되는 다른 디자인 패턴. 생성 대상 객체가 optional한 속성을 많이 가질 때 주로 쓰임<br>
ex) 피자집에서 각 피자를 만드는 과정(객체 생성 과정)은 똑같기 때문에 주방장(Director Class)은 PizzaBuilder의 종류가 정해지고 Director.construct 함수가 불리면 해당 종류의 피자 객체를 만들어 return한다.

```cpp
// Product
class Pizza
{
private:
    std::string dough;
    std::string sauce;
    std::string topping;

public:
    Pizza() {}
    ~Pizza() {}

    void setDough(const std::string& d) { dough = d; };
    void setSauce(const std::string& s) { sauce = s; };
    void setTopping(const std::string& t) { topping = t; }

    void showPizza()
    {
        std::cout << "Pizza with Dough as " << dough
            << ", Sauce as " << sauce
            << " and Topping as " << topping << std::endl;
    }
};

// Abstract Builder
class PizzaBuilder
{
public:
    PizzaBuilder() {}
    virtual ~PizzaBuilder() {}
    virtual void buildDough(Pizza* pizza) = 0;
    virtual void buildSauce(Pizza* pizza) = 0;
    virtual void buildTopping(Pizza* pizza) = 0;
};

// ConcreteBuilder
class HawaiianPizzaBuilder : public PizzaBuilder
{
public:
    HawaiianPizzaBuilder() : PizzaBuilder() {}
    ~HawaiianPizzaBuilder() {}

    void buildDough(Pizza* pizza) { pizza->setDough("cross"); }
    void buildSauce(Pizza* pizza) { pizza->setSauce("mild"); }
    void buildTopping(Pizza* pizza) { pizza->setTopping("ham and pineapple"); }
};

// ConcreteBuilder
class SpicyPizzaBuilder : public PizzaBuilder
{
public:
    SpicyPizzaBuilder() : PizzaBuilder() {}
    ~SpicyPizzaBuilder() {}

    void buildDough(Pizza* pizza) { pizza->setDough("pan baked"); }
    void buildSauce(Pizza* pizza) { pizza->setSauce("hot"); }
    void buildTopping(Pizza* pizza) { pizza->setTopping("pepperoni and salami"); }
};

// Director
class Cook
{
private:
    PizzaBuilder* pizzaBuilder = nullptr;
public:
    void setPizzaBuilder(PizzaBuilder* builder) { pizzaBuilder = builder; }
    Pizza* construct()
    {
        Pizza* pizza = new Pizza;
        pizzaBuilder->buildDough(pizza);
        pizzaBuilder->buildSauce(pizza);
        pizzaBuilder->buildTopping(pizza);

        return pizza;
    }
};

int main()
{
    Cook cook;
    HawaiianPizzaBuilder hawaiianPizzaBuilder;
    SpicyPizzaBuilder spicyPizzaBuilder;

    cook.setPizzaBuilder(&hawaiianPizzaBuilder);
    Pizza* p1 = cook.construct();
    p1->showPizza();

    cook.setPizzaBuilder(&spicyPizzaBuilder);
    Pizza* p2 = cook.construct();
    p2->showPizza();
}
```

> **실행결과**<br><br>
    Pizza with Dough as cross, Sauce as mild and Topping as ham and pineapple<br>
    Pizza with Dough as pan baked, Sauce as hot and Topping as pepperoni and salami

#### Strategy Pattern
#### State Pattern
: 객체의 내부 상태에 따라 모든 행위가 변경되어 마치 다른 클래스의 객체가 된 것처럼 동작하게 하는 디자인 패턴. 하지만 내부 데이터(멤버 필드)는 보존됨

```cpp
struct ICharacterState
{
    virtual void walk() = 0;
    virtual void jump() = 0;
    virtual ~ICharacterState() {}
};
class Character
{
    std::string name;
    ICharacterState* state = nullptr;
public:
    Character(const std::string& name)
        : name(name)
    { }

    void setCharaterState(ICharacterState* state) { this->state = state; }
    void walk() { if (state) state->walk(); }
    void jump() { if (state) state->jump(); }
    void printName()
    { std::cout << this->name << std::endl; }
};

// 모드(상태)에 따라 각 동작을 정의하는 클래스 제공
class NormalMode : public ICharacterState
{
public:
    void walk() override { std::cout << "walk" << std::endl; }
    void jump() override { std::cout << "jump" << std::endl; }
};

class SuperMode : public ICharacterState
{
public:
    void walk() override { std::cout << "run!!" << std::endl; }
    void jump() override { std::cout << "fly!!" << std::endl; }
};

int main()
{
    NormalMode normalMode;
    SuperMode superMode;

    Character* user = new Character("SONIC");
    user->setCharaterState(&normalMode);
    user->walk();
    user->jump();
    user->printName();

    user->setCharaterState(&superMode);    // 마치 다른 클래스의 객체가 된 것처럼 모든 동작이 변경됨
    user->walk();
    user->jump();
    user->printName();		// 동작(메소드)은 변경되었지만 데이터(멤버 필드)는 유지
}
```

> **실행결과**<br><br>
    walk<br>
    jump<br>
    SONIC<br>
    run!!<br>
    fly!!<br>
    SONIC

#### Memento Pattern

#### Policy Base Design Pattern
#### Observer Pattern
#### Command Pattern
#### Iterator Pattern
컬렉션의 내부 구조와 관계 없이 그 안에 있는 모든 항목을 공통된 방식으로 열거할 수 있는 방법을 제공하는 디자인 패턴


#### Visitor Pattern


#### Flyweight Pattern
속성이 같은 객체를 공유하여 사용하는 디자인 패턴. 즉, 속성이 같은 객체들을 동일 객체로 취급하여 new 연산자에 의한 메모리 낭비를 줄임<br>

```cpp
#include <iostream>
#include <string>
#include <unordered_map>

class Skill
{
	std::string name;

	Skill(const std::string& name) : name(name)    // 생성자를 private으로 선언하여 오직 SkillFactory에서만 스킬을 생성할 수 있도록 함
	{ }
public:
	void use() { std::cout << this->name << std::endl; }

	friend class SkillFactory;    // SkillFactory 클래스의 모든 private에 접근할 수 있게 됨
};

/* Skill 객체의 생성을 담당하는 SkillFactory를 따로 둠
=> 하나만 필요하므로 Singleton Pattern을 사용하여 관리 용이 */
class SkillFactory
{
private:
	SkillFactory() {}
public:	
	std::unordered_map<std::string, Skill*> skillDict;    // 스킬 사전

	static SkillFactory& getInstance()
	{
		static SkillFactory instance;
		return instance;
	}
	SkillFactory(SkillFactory&) = delete;
	void operator=(SkillFactory&) = delete;

	Skill* create(const std::string& name)
	{
		Skill* p = skillDict[name];
		if (!p)    // 스킬 사전에 없다면 새로 만들어줌
		{
			p = new Skill(name);
			skillDict[name] = p;
		}
		return p;
	}
};

int main()
{
	SkillFactory& skillFactory = SkillFactory::getInstance();

	Skill* skill1 = skillFactory.create("flash");
	skill1->use();

	Skill* skill2 = skillFactory.create("flash");
	skill2->use();

	std::cout << skill1 << ", " << skill2 << std::endl;    // skill1과 skill2의 주소가 같음 => 이름이 동일하면 객체 공유
}
```


#### Adapter Pattern
: 한 클래스의 인터페이스를 클라이언트에서 사용하고자 하는 다른 인터페이스로 변환하여 인터페이스의 불일치를 해결하는 패턴.<br>
호환성 문제로 같이 사용할 수 없는 클래스들을 연결해서 사용할 수 있다. 즉, 마치 다른 인터페이스를 구현한 것처럼 사용할 수 있다.<br>
ex) 220V용 장비를 110V 코드에서 쓸 수 있게끔 중간에 Adapter를 둠

- 클래스 Adapter
```cpp
struct Human
{
    virtual void speak() = 0;
    virtual ~Human() {}
};

struct Dog
{
    virtual void bark() = 0;
    virtual ~Dog() {}
};

class Poodle : public Dog
{
public:
    void bark() override { std::cout << "Wal!" << std::endl; }
};

/* Human과 Poodle을 동시에 상속받은 클래스 내에서 메소드를 재정의 */
class HumanAdapter : public Human, public Poodle
{
public:
    void speak() override
    {
        Poodle::bark();
    }
};

int main(void)
{
    HumanAdapter hp; 
    hp.speak();    // 마치 Human 인터페이스를 구현한 것처럼 동작시킬 수 있음

    return 0;
}
```

- 객체 Adapter
```cpp
struct Human
{
    virtual void speak() = 0;
    virtual ~Human() {}
};

struct Dog
{
    virtual void bark() = 0;
    virtual ~Dog() {}
};

class Poodle : public Dog
{
public:
    void bark() override { std::cout << "Wal!" << std::endl; }
};

/* Dog의 포인터를 필드로 가지고 있음 */
class HumanAdapter : public Human
{
    Dog* dog;
public:
    HumanAdapter(Dog* dog)
    : dog(dog)
    { }

    void speak() override 
    {
        dog->bark();
    }
};

int main(void)
{
    Poodle p;
    HumanAdapter* hp = new HumanAdapter(&p);    // Poodle 객체에 HumanAdapter를 씌워서
    hp->speak();    // 마치 Human 인터페이스를 구현한 것처럼 동작 시킬 수 있음

    return 0;
}
```

#### Proxy Pattern 
: 기존 요소를 대신하여 중간 대리자 역할을 수행하는 클래스를 만드는 디자인 패턴<br>
ex) remote proxy : 원격 서버를 대신하는 클래스. 자주 오는 요청들에 대한 결과를 캐싱 가능하며 간편하게 사용 가능(실제 proxy 서버도 실제 서버 주소를 캐싱하고 있다가 도메인(DNS) 요청이 오면 바로 연결해줌)


#### Facade Pattern
: 복잡한 subsystem을 사용하기 쉽도록 하기 위해 단순한 인터페이스로 정의하는 설계 방법. 최상단 wrapper라고 볼 수 있음<br>
python, C# 같은 언어들은 Facade가 잘 정의되어 있어서 사용하기 쉬움

```cpp
#define _WINSOCK_DEPRECATED_NO_WARNINGS
#include <iostream>
#include <WinSock2.h>
#pragma comment(lib, "ws2_32.lib")
using namespace std;

class NetworkInit
{
public:
    // 네트워크 라이브러리 초기화
    NetworkInit()
    {
        WSADATA w;
        WSAStartup(0x202, &w);
    }
    ~NetworkInit()
    {
        WSACleanup();
    }
};

// IP 주소를 관리하는 클래스
class IPAddress
{
    SOCKADDR_IN addr;
public:
    IPAddress(const char* ip, short port)
    {
        addr.sin_family = AF_INET;
        addr.sin_port = htons(port);
        addr.sin_addr.s_addr = inet_addr(ip);
    }
    SOCKADDR* getRawAddress()
    {
        return (SOCKADDR*)&addr;
    }
};

// Socket 통신을 담당하는 클래스
class Socket
{
    int sock;
public:
    Socket(int type) { sock = socket(PF_INET, type, 0); }

    void Bind(IPAddress* ip)
    {
        ::bind(sock, ip->getRawAddress(), sizeof(SOCKADDR_IN));
    }
    void Listen() { ::listen(sock, 5); }

    void Accept()
    {
        struct sockaddr_in addr2 = { 0 };
        int sz = sizeof(addr2);

        accept(sock, (SOCKADDR*)&addr2, &sz);
    }
};

class TCPServer
{
public:
    NetworkInit init;
    Socket sock{SOCK_STREAM};

    void Start(const char* ip, short port)
    {
        IPAddress addr(ip, port);

        sock.Bind(&addr);
        sock.Listen();
        sock.Accept();
    }
};

int main()
{
    TCPServer server;    // TCPServer Facade를 잘 정의해놓았기 때문에
    server.Start("127.0.0.1", 4000);    // 사용자는 한 줄이면 server start가 가능하다
}
```

#### Bridge Pattern
#### Composite Pattern
#### Decorator Pattern
