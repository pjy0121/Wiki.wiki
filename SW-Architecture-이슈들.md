* [소프트웨어 공학](#소프트웨어-공학)
   * [SDLC(Software Development Life Cycle)](#sdlcsoftware-development-life-cycle)
   * [Software Development Process Models](#software-development-process-models)
   * [UML(Unified Modeling Language)](#umlunified-modeling-language)

* [SW Architecture](#sw-architecture)
   * [SW 설계 과정(GREEN Methodology)](#sw-설계-과정green-methodology)
   * [OOP의 과정](#oop의-과정)
   * [OOP의 주요 특성](#oop의-주요-특성)
   * [SOLID 원칙](#solid-원칙)
   * [디자인 패턴](#디자인-패턴design-patterns)
   * [SW Architecture Styles](#sw-architecture-styles)
   * [SW Architecture Tactics](#sw-architecture-tactics)


* ⭕ Issues
   * [좋은 SW Architecture란?](#-좋은-sw-architecture란)
   * [Relationships between Classes](#-relationships-between-classes)
   * [절차지향(SASD) vs 객체지향(OOAD) 설계 방법론](#-절차지향sasd-vs-객체지향ooad-설계-방법론)
   * [기능적 요구사항 vs 비기능적 요구사항](#-기능적-요구사항-vs-비기능적-요구사항)
   * [다중 상속의 문제점](#-다중-상속의-문제점)
   * [다형성을 구현하는 방법 - Inheritance vs Composition](#-다형성을-구현하는-방법---inheritance-vs-composition)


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
: 시스템을 분석, 설계 및 문서화하기 위해 사용되며, 소프트웨어 개발 과정에서 많은 이해 관계자들 간의 의사소통을 촉진하기 위해 사용되는 표준 시각적 모델링 언어. 본래 2.0에서 13개의 Diagram이 있었으나, 2.2에서 profile diagram이 추가되어 14개가 되었다.<br>OOA에서는 Use Case Diagram이, OOD에서는 Sequence Diagram과 Class Diagram이 주가 된다.

![image](https://github.com/pjy0121/Wiki/assets/26163564/6efea82b-b50d-4080-8c2a-9aaedb2dae78)

#### Use Case Diagram
: external actor와 시스템에 대한 <u>기능적 요구사항</u>(Use Case)을 시나리오 기반의 텍스트와 그림으로 표현하는 Diagram. 각각의 Use Case에 해당하는 시나리오를 텍스트로 적은 테이블(ex) Fully Dressed Form)까지 함께 작성하는 것이 좋다.<br>
Functional Group을 찾고, 각 Functional Group에 대해 CRUD 기능을 추가하면 Use Case를 거의 다 찾을 수 있다.<br>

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
: 객체 간의 상호작용을 시각적으로 표현한 Diagram. 객체들이 주고 받는 메시지와 상호작용의 시간 순서와 병렬처리 및 동시성이 있는 부분을 쉽게 파악할 수 있다. Class Diagram에는 메소드의 정의만 있고 body는 없기 때문에 body를 채울 때는 Sequence Diagram에서의 호출 구조를 보면서 채우게 된다.

구성 요소 | 정의 | 표현 방식 | Description
:-------------: | ------------- | ------------- | -------------
**Role** | 객체가 시스템에서 수행하는 특정 기능이나 책임 | 사각형 | - 여러 객체가 동일한 클래스부터 생성될 수 있으며 객체마다 다른 역할을 수행할 수 있고, 동일한 객체가 시나리오마다 다른 역할을 할 수도 있기 때문에 객체가 아닌 Role이라고 부른다.<br>- 
**Message** | - 객체들이 주고 받는 데이터(request & response)와 객체 간의 상호작용(메소드 호출과 반환)을 동시에 나타내는 화살표 | 메시지의 종류(하단에 기술)에 따른 화살표 | - 화살표의 방향은 data flow를 나타낸다.<br>- Diagram의 밑으로 갈수록 시간 순으로 나중에 호출되는 것이다. 단, 두 시나리오 간 dependency가 없을 경우, 실제 호출 순서는 바뀌어도 상관 없다. 특히 **```[seq]```** fragment가 있을 경우에는 반대로 그려진 순서대로 무조건 따르진 않는 다는 것을 것을 의미하기 때문에 모든 가능한 순서를 고려해야 하며, **```[strict]```** fragment가 있을 경우에는 이와 반대로 그려진 순서대로 해석해야 한다.<br>- 밖에서 Role로 들어오는 메시지를 Found Message, 밖으로 나가는 메시지를 Lost Message라 부른다. 이 두 메시지는 호출에 시간 간격이 발생하지 않는다고 가정한다.<br>- 호출부터 도달까지 시간이 걸리는 걸 표현하기 위해 대각선으로 그리는 Time-consuming Message가 있다. 보통 다른 네트워크 상에 있는 주체 간의 통신을 표현할 때 사용된다.
**Life Line** | 객체의 생명 주기를 나타내는 수직선 | 점선 | - 객체가 메시지와 상호작용하는 기간, 즉, 객체의 메소드 호출 시간과 반환 시간을 표시하는 데 사용된다.
**Activation** | . | .
<br>

- **메시지의 종류**<br>

    Message Type | 표현 방식 | 기능 | Description
    :------: | -------- | -------- | -------- |
    Synchronous Message<br>(동기 메시지) | 실선 & 채워진 화살표(ㅡ▶) | 메소드 실행 후 return이 올 때까지 기다림 | return이 올 때까지 기다리는 방식이므로 대부분의 경우 Sync와 Response(ACK) 메시지가 세트로 사용된다.
    Asynchronous Message<br>(비동기 메시지) | 실선 화살표(ㅡ>) | 메소드 실행 후 return을 기다리지 않고 다음 실행으로 넘어감 | 다른 thread를 통한 실행만 Async 방식으로 표현한다.
    Return Message<br>(반환 메시지) | 되돌아오는 점선 화살표(<--) | 호출된 메소드의 결과를 return | &nbsp;
    Create Message<br>(생성 메시지) | Role의 정중앙에 들어가는 점선 화살표(-->)<br>+ ```<<create>>``` 텍스트 | 대상 객체(Role)에 대한 instance 생성 | 생성하는 쪽 Role이 반드시 Diagram 위쪽에 위치해야 한다.
    Destroy Message<br>(소멸 메시지) | Sync 메시지<br>+ ```<<destroy>>``` 텍스트<br>+ 화살표 끝 X 표시 | 대상 객체(Role)에 대한 instance 소멸 | &nbsp;
    Self Message<br>(자체 메시지) | 자신에게서 나가서 자신에게 들어오는 Sync 메시지 | 자신의 메소드 호출 | &nbsp;
<br>

s1 :Sale은 Sale class의 instance s1 이라고 보면 되고, :Sale은 Sale class의 어떤 instance라고 보면 되고, instance 이름만 나타내고 클래스 이름도 생략해도 된다. instance가 없는 abstract class의 경우 ```<<metaclass>>```를 붙이면 된다. 여러 개일 경우 sales: ArrayList<Sale> 이런 식으로 표현해도 된다.<br>
Role 우측 상단에 1이라고 표기하면 Singleton 객체를 의미한다.<br>

- **Guard**<br>
: 단일 메시지에 대해 **```[condition]```**을 명시하여 조건을 적용할 수 있다.<br>
<<사진 필요>><br>

- **Combined Fragments and Operators**<br>
: 여러 시나리오를 한 장에 압축하여 그리기 위해 존재하는 사전 정의된 요소들. 각 Fragment의 범위를 큰 사각형으로 감싸서 시각적으로 표현한다.

    Fragment | 기능 | Description
    :------: | ------ | ------
    **```[alt]```** | switch문 | alt 범위 네모칸으로 감싼 후 점선으로 네모칸의 영역을 구분하고 맨 위에 **```[condition]```** 을 써주면 각 영역 별 하나의 case를 의미한다. default case의 대해서는 보통 [else]로 표현한다. 
    **```[opt]```** | else 없는 if문 | opt 범위 네모칸으로 감싼 후 맨 위에 **```[condition]```** 을 써주면 조건 하에 실행되는 시나리오를 표현할 수 있다.
    **```[loop]```** | for/while문 | loop(min, max) 혹은 loop(min..max) 범위 네모칸으로 감싼 후 맨 위에 **```[condition]```** 을 써주면 조건 하에 최소 min번에서 최대 max번 반복 수행되는 시나리오를 표현할 수 있다.<br>ex1) loop(3, 8)이면 3번째까지는 조건을 안 보고 무조건 실행하고 4번째부터는 조건 만족 시 실행하고, 8번까지 조건을 다 만족했더라도 9번째는 실행할 수 없다.<br>ex2) loop(0, *)이면 처음부터 조건을 보고 계속 조건을 만족하면 무한 루프가 가능하다.
    **```[break]```** | loop break | 반드시 다른 네모칸 안에 속해야 하며, break 범위 네모칸으로 감싼 후 맨 위에 **```[condition]```** 을 써주면 조건을 만족할 때 break 네모칸 안의 시나리오를 실행한 뒤 밖의 네모칸도 탈출한다. 조건문을 만족하지 않으면 break 네모칸은 무시되고 밖의 네모칸 로직만 수행된다. 만약 자신을 감싸고 있는 네모칸이 없다면 전체 시나리오(전체 Sequence)의 종료를 의미한다.
    **```[seq]```** | . | dependency가 없는 시나리오들 사이에서의 순서는 뒤바뀔 수 있으니 가능한 모든 시나리오를 고려해야 한다는 표시임. 사실 seq가 없어도 이렇게 고려해야 함.
    **```[strict]```** | . | . 
    **```[ref]```** | . | 이미 완성되어 있는 Sequence Diagram을 옆에 그려 놓고 **```sd 다이어그램이름```** 네모칸으로 감싸고 그걸 패키지화해서 ref 네모칸으로 그려서 재사용할 수 있다.

    iteration over a collection 기능도 확인하기<br>
    <<사진 필요>><br>

#### Class Diagram
: target 시스템의 영구적인 데이터를 객체 형태로 나타내고 클래스의 attribute, operation, 클래스 간 관계 정의하는 다이어그
포함 관계는 whole쪽에 마름모가 붙는다.

### ⭕ Relationships between Classes
결합도 순 : Dependency < Association < Aggregation < Composition < Inheritance

<img width="302" alt="image" src="https://github.com/pjy0121/Wiki/assets/26163564/96924998-38fb-4603-b0d6-6594b5834cc6">

- Class-level Relationship
   - Dependency : 두 클래스의 instance 간 temporal link. 보통 A 클래스의 메소드에서 B type을 인자로 받아 사용할 때 사용한다.
   - Association : 두 클래스의 instance 간 persistent link. 두 클래스는 포함 관계가 아니라 동등한 관계이다. 즉 양쪽의 instance는 독립적으로 생성 및 소멸된다. 보통 A 클래스에서 B type을 필드로 참조하고 있을 때 사용하며, 상호 간 invocation이나 주고 받는 것이 있을 때 연결하기도 한다.
   - Aggregation : part object가 없으면 whole object를 생성할 수 없다. 즉 생성자에서 part object를 주입 받거나 생성해야 한다.
   - Composition : part object가 없으면 whole object를 생성할 수 없으며, whole object와 part object가 함께 소멸되는 것이 보장된다. 즉 생성자에서 part object를 주입 받거나 생성하고 소멸자에서 delete해야 한다.

- Instance-level Relationship
   - Inheritance : 클래스 간의 상하 관계. subclass가 생성될 때 상속 받은 attribute들을 초기화해야 하기 때문에 subclass에서 superclass의 생성자가 기본적으로 호출된다. 소멸자도 마찬가지. 즉 subclass는 superclass에 생성부터 소멸까지 의존한다.

# SW Architecture
### ⭕좋은 SW Architecture란?
- 개발 이후 유지보수가 용이한 설계(보통 유지보수 비용이 개발 비용의 2배 이상)<br>
- Domain Knowledge의 특성과 잘 융합된 설계<br>
- Stakeholder(이해관계자)들의 요구사항을 잘 만족시키고 SW 품질 사양을 만족시키는 설계<br>
- Design이란 essential decision making for implementation이므로 design한 그대로 핵심 기능이 구현될 수 있어야 한다. 즉, SW 구현 능력을 갖춘 누구나 design을 보고 핵심 기능을 구현할 수 있어야 한다.<br>
- 요구사항이 변할 것을 미리 감안해서 변할 수 있는 것들은 변화에 유연하게 설계해야 한다.(Open-Closed Principle)<br>

### ⭕ 절차지향(SASD) vs 객체지향(OOAD) 설계 방법론
**설계 방법론** | 절차지향(Structured Analysis and Design) | 객체지향(Object Oriented Analysis and Design)
:-------------: | ------------- | -------------
**주요 관심사** | data manipulation을 하기 위한 procedure들, 내부 동작을 위한 알고리즘과 자료구조 | 객체들, 객체들 간의 관계와 상호작용(object collaboration message passing) 
**개발 방식** | Top-Down Divide & Conquer 방식 | Bottom-Up
**주요 Diagram** | - SA : DFD(Data Flow Diagram)<br>- SD : Structed Chart | - OOA : Use Case Diagram<br>- OOD : Sequence Diagram, Class Diagram
**주요 특징** | - 데이터와 함수가 분리되어 있고 데이터가 함수로 전달되어 처리됨<br>- 데이터와 함수가 모두 외부로 노출됨<br>- 필요한 메모리를 직접 관리할 수 있기 때문에 메모리 사용 최적화, low-level 메모리 조작, 입출력 작업과 같은 시스템 수준 제어에 효율적<br>=> 하드웨어 제어가 필요한 low-level/임베디드 프로그래밍<br>- 코드의 재사용성이 낮고 복잡한 프로젝트의 관리가 어렵고 유지보수성이 떨어짐 | - 데이터와 관련 함수를 클래스로 묶어 객체를 통해 참조<br>- Encapsulation(캡슐화)를 통해 내부 데이터와 구현을 외부에 감추고 외부에서는 객체의 인터페이스를 통해 상호작용<br>- 여러 구성 요소가 얽혀 있는 복잡한 시스템 구현에 적합함


## SW 설계 과정(GREEN Methodology)
>
    Requirements Refinement (요구사항 정제) => 기능/비기능적 요구사항에 대한 명세서 SRS(Software(System) Requirement Specification)
    -> System Context Analysis (Target 시스템과 도메인에 대한 분석)
    -> Schematic(Skeleton) Architecture Design with SW Architecture Styles (골조 설계)
    -> Architecture Design for Views (각 View에 따른 설계)
    -> Architecture Design for NFRs (NFR을 고려한 설계)
    -> Architecture Validation (마지막 검증) => 설계 결과 명세서 AD(Architecture Description 또는 Architecture Design Specification)

#### Requirements Refinement
(1) 시스템의 Stakeholder 식별<br>
(2) Functional Requirements 정제<br>
(3) Stakeholder별 Architectural Concern 얻어내기<br>
(4) Non-functional Requirements 정제<br>

#### System Context Analysis
(1) Boundary Context Analysis with 간단한 DFD(Data Flow Diagram)<br>
(2) Functional Context Analysis with Usecase Diagram<br>
(3) Information Context Analysis with Class Diagram<br>
(4) Behavior Context Analysis with Activity Diagram<br>
(5) Additional Context Analysis<br>

#### Schematic(Skeleton) Architecture Design with SW Architecture Styles<br>
(1) Identify Types of the System<br>
(2) Candidate Architecture Styles 도출<br>
(3) Candidate Architecture Styles 평가<br>
(4) Architecture Styles 통합<br>
(5) Schematic Architecture 정제<br>

#### Architecture Design for Views
사람은 똑똑하지 않기 때문에 여러 가지 View로 나눠서 Architecture를 design해야 한다. 실제 건축에서도 View를 분리하여 설계한다. 각 View에서의 지침사항인 ViewPoint를 잘 정의하면 View 설계가 쉬워진다.

(1) Functional View 설계 : Method 관점에서의 결정. Usecase Diagram 정제 및 Tier별 Functional Component들 도출<br>
(2) (Persistent)Information View 설계 : Data 관점에서의 결정. Class Diagram 정제 및 Tier별 Data Component들 도출<br>
(3) Behavior(Workflow, Process) View 설계 : Runtime 실행 순서(특히 main 함수의 control flow) 관점에서의 결정. Activity Diagram 정제<br>
(4) Development View 설계 : 실제 구현 관점에서의 결정. mandatory if applicable<br>
ex) 세부 알고리즘, framework, 학습 dataset, 핵심 feature 지정 등<br>
(5) Deployment View 설계 : 시스템 설치(HW/SW/Network) 관련 결정과 운영 준비<br>
ex) Device Node(Main Memory, Peripherals, GPU 등), Environment Node(OS 등 Application과 HW 사이의 모든 것)<br>

#### Architecture Design for NFRs
ISO 표준(ISO 9126)에서는 NFR을 4개의 Quality로 나누는데, 앞의 Quality가 다음 Quality에 영향을 미친다.<br>

<img width="627" alt="image" src="https://github.com/pjy0121/Wiki/assets/26163564/4e8cf2ee-7360-49f8-898f-f5d0687d9142"><br>

- Process Quality : 적절한 방법론<br>
- Internal Quality : Design Quality<br>
- External Quality : Source Code 구현의 Quality<br>
- Quality in Use : user가 느끼는 제품의 품질. 개발 시 예상했던 요구사항과 사용자의 경험이 다를 수 있으며, 사용자 환경이 개발 환경과 다를 수 있기 때문에 External Quality와 분리된다.<br>

<img width="663" alt="image" src="https://github.com/pjy0121/Wiki/assets/26163564/cb119100-f0af-4d15-94ee-cdbc17f638ce"><br>

시스템의 NFR을 만족 시키기 위해 각 품질 속성에 맞는 적절한 Tactic들을 평가하여 적용한다.<br>

(1) Identify Facts and Policies : 주어진 NFR에 대해 누구나 믿을 수 있을만한 관련 지식, 표준 찾기<br>
(2) Define Criteria for Tactics : 주어진 Fact들을 보고 도출할 수 있는 바람직한 기준 설정<br>
(3) Define & Evaluate Candidate Tactics : 주어진 Criteria를 만족시킬 수 있는 수단(tactic)들을 찾고 Cost, Benefit 분석 후 평가<br>
(4) Analyze impacts of Tactics : 각 View 기반 설계에 대한 영향성 분석<br>
(5) Apply Tactics on Views : 각 View 기반 설계에 결정된 Tactic들을 반영<br>


## OOP의 과정
OOA(Analysis) -> OOD(Design) -> OOI(Implementation)<br>

OOAD에는 UML Diagram들을 사용하며, 다음과 같은 과정을 한 단계씩 진행하는 Waterfall 방식이나 여러 Cycle을 거치는 Iterative한 방식으로 진행할 수 있다. 사실상의 표준은 Unified Process(UP) 기반의 Iterative OOAD이다.

```
(1) 모든 Use Case들을 다 찾는다. (Functional Group을 찾고, 각 Functional Group에 대해 CRUD 기능을 추가하면 거의 다 찾을 수 있다.)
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
: 클래스를 계층화하여 기반 클래스가 가지고 있는 속성과 기능들을 파생 클래스가 가지게 하는 것. 이를 통해 기반 클래스로 보낼 수 있는 모든 메시지는 파생 클래스로도 보낼 수 있게 되고, 기반 클래스 type의 변수로 파생 클래스 객체를 가리킬 수 있게 된다. UML에서는 generalization이라고 부른다.
- is-a 관계(is a kind of : 파생 클래스 객체가 곧 기반 클래스 객체일 때)를 나타내는 경우에 적합하다.<br>
    ex) 컴퓨터는 전자기기이다.
- 클래스의 재사용성을 높이고 다형성을 이룰 수 있다는 장점이 있지만 상속은 기본적으로 파생 클래스에서 기반 클래스를 볼 수 있는 형태이므로 두 클래스가 서로 강하게 결합되며 캡슐화가 깨지는 방식이다. 상속을 남발하면 클래스 간의 결합도가 높아지고 의존성이 복잡해져 기반 클래스의 변경에 대해 파생 클래스의 구현을 바꿔야 하는 등 변화에 유연하게 대처하기 어렵다. 
- 다중 상속으로 인한 문제가 발생할 수 있다.

### ⭕ 다중 상속의 문제점
C++은 다중 상속이 지원되지만 java는 다중 상속의 여러가지 위험성 때문에 지원하지 않는다.

- 다이아몬드 문제(Diamond Problem) : 클래스 D가 클래스 A로부터 파생된 두 개 이상의 클래스(B, C)로부터 상속을 받았다고 가정해보자. A의 함수를 B, C가 각자 overriding 했다면 클래스 D를 통해 해당 함수를 호출했을 때 어떤 함수가 불려야 하는지가 모호해지는 문제가 생긴다.
- 복잡성 증대 : 클래스들 간의 관계(의존성)가 매우 복잡해지며, 상속 받은 필드와 메소드에 대한 추적이 쉽지가 않다. 이에 따라 코드 가독성이 떨어질 수 있다.
- 결합도 증가 : 클래스 간의 결합도가 증가한다. 어떤 클래스의 변경에 의해 다른 클래스들이 영향을 받을 가능성이 높아져 소스코드 유지보수가 어려워질 수 있다.

#### Polymorphism(다형성)
: 하나의 인터페이스로 context에 따라 각기 다른 구현으로 동작할 수 있는 능력. 즉 동일한 코드가 상황(객체의 종류)에 따라 다르게 동작하게 만드는 방법이다. 
- 상속과 함께 객체 지향 프로그래밍의 핵심 특징 중 하나이며, 여러 클래스들을 일관된 방식으로 다룰 수 있어 코드의 재사용성, 가독성, 유지보수성이 향상된다. 
- 인터페이스 혹은 상속을 통해 한 type의 참조 변수로 여러 type의 객체를 참조할 수 있도록 함으로써 객체(부품)를 다른 것으로 바꿔 낄 수 있도록 만들어 프로그램의 확장을 유연하게 한다. 

![다형](https://user-images.githubusercontent.com/26163564/169324689-32cf7720-4d59-4b25-8b20-ec10e5896bb9.png)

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

#### Composition
: 객체를 다른 객체의 속성으로 포함 시켜 구현하는 방식.<br>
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


## 디자인 패턴(Design Patterns)
: 자주 반복되는 소프트웨어 설계 문제들에 대하여 널리 알려진 해결책에 이름을 부여 한 것.<br>
주로 1994년에 4명의 C++ 개발자가 쓴, GoF(Gangs Of Four)'s Design Patterns로 알려져 있는 책에서 소개한 23개의 디자인 패턴을 의미한다. 그 외 특정 언어를 위한 디자인 패턴은 보통 Coding Pattern이나 Programming Idiom이라고 불린다.<br>
전체 시스템 구조에 영향을 미치지 않는다는 점에서 Architecture Pattern들과 차이가 있으며, 이러한 특성 때문에 Micro-architecture Pattern이라고도 불린다. 

우리가 만나게 되는 설계 문제는 과거에 이미 해결된 문제일 가능성이 매우 크며, 그 성공적인 해결책들을 재사용함으로써 
- 개발 시간이 절약되고 생산성이 향상된다.
- 변화와 확장에 유연하고 잘 구조화된 객체지향 시스템을 설계할 수 있다.
- 개발자들 사이에서 간결하고 효과적인 의사소통 수단이 된다.

**패턴의 종류와 분류**

![image](https://github.com/pjy0121/Wiki/assets/26163564/9c3bc249-0c3c-4f87-9c89-9fb12c436fe6)

- Creational Patterns<br>
: 생성의 책임을 클라이언트가 갖는 것이 아니라 다른 클래스나 객체에게 위임하여 객체 간의 결합도를 낮추고 객체 생성의 복잡도를 숨기는 방법. 즉, 클라이언트는 new 연산자를 사용하지 않고도 객체를 제공 받을 수 있다.<br>
**"Separate creation"**

- Structural Patterns<br>
: 클래스와 객체 조합하여 더 크고 복잡한 구조를 만드는 방법. 클래스들 사이의 관계를 조직화하고, 인터페이스를 통해 상호작용하도록 설계하여 유지보수와 확장을 용이하게 한다.<br>
**"Organize classes and objects"**

- Behavioral Patterns<br>
: 객체들의 행동 방식과 책임 분배에 초점을 맞춰 소프트웨어 구조를 단순화하고 유연성을 제공하는 방법.<br>
**"Assigning responsibilities"**

- Class Scope Patterns<br>
: Class들의 관계만을 이용해 정의된 패턴들.

- Object Scope Patterns<br>
: 객체들간의 관계를 이용해 정의된 패턴들.

각 디자인 패턴에 대한 설명과 관련 이슈들은 양이 방대하여 [디자인 패턴](디자인-패턴)에 기술.<br>


## SW Architecture Styles
: Design Pattern이 특정 문제 해결을 위한 해결책이라면 Architecture Style은 전체 시스템 구조와 관련된 해결책이다.

각 Architecture Style에 대한 설명과 관련 이슈들은 양이 방대하여 [SW Architecture Styles](sw-architecture-styles)에 기술.<br>


## SW Architecture Tactics <<보완 필요>>
: 품질 속성에 영향을 주는 설계 결정. 품질 속성 시나리오에서의 자극(simulus)에 대해 기대하는 응답(response)이 나오도록 하기 위한 여러 방법 및 패턴. 여러 전술 목록들 중에서 적절한 전술을 선택하는 것은 다른 품질 속성들과의 trade off와 구현 비용 등을 고려해야 한다.

### 설계 전략 vs 설계 전술
- 설계 전략 : Architecture 전체에 영향을 미치는 큰 결정사항(global)
- 설계 전술 : 부분 부분에 영향을 미치는 결정사항(local)

설계 전술 결정에는 다음 사항들이 고려될 수 있다.
- 컴포넌트들에 대한 책임 할당(allocation of responsibilities) : 런타임 요소들 각각의 역할
- 조정 모델(coordination model) : 런타임 요소들 간의 상호작용
- 데이터 모델(data model) : 데이터를 표현하는 방식과 각 데이터의 속성
- 리소스 관리(resource management) : 공유되는 HW/SW resource 관리
- 아키텍처 요소 매핑(mapping architectural elements) : SW 요소와 환경 요소 사이의 매핑
- 바인딩 시간 결정(binding time decisions) : 런타임 요소들의 life cycle과 메모리 바인딩 시점 결정
- 기술 선택(choice of technology) : 선택된 전술을 실현하기 위한 적절한 기술 선택


#### 소프트웨어 품질 속성
(1) 변경 용이성(Modifiability)
: 기능 추가나 변경, 결함 수정 등에 소모되는 시간과 비용이 얼마나 적은지를 의미

(Simulus)                                   (response)
변경 요청 -> Modificability tactics ->  기대 시간/비용 안에서 변경이 되어야 함

**Modificability tactics**
- 응집도(Cohesion) 향상
=> 책임 재분배(책임에 따라 모듈 분할/병합)
=> Single Responsibility Principal

- Coupling 완화
=> Dispatcher, proxy, adapter 등의 중재자 사용
=> Encapsulation, Abstraction을 통해 concrete한 요소를 숨기고 인터페이스를 통해 상호작용

- 바인딩 지연
=> 사람의 작업이 컴퓨터의 작업보다 비싸므로 바인딩 시간을 뒤로 미뤄 컴퓨터가 가능한 변경을 수행하는 것이 비용 절약에 도움이 됨
(complie/build time -> configuration(deploy/loading) time -> runtime)

(2) Availability(가용성)
: 사용자가 필요로할 때 작업을 수행하는 시스템의 특성. 시스템의 신뢰성에 회복에 대한 개념까지 포함한다.
availability = uptime / (uptime + downtime)

fault(crash, timing error, bad response)
-----------> availability tactics 
-----------> fault 회피 및 복구(system down logging, alarm, recovery mode, 일시 중지)

**Availability Tactics**
- Fault Detenction
=> Monitoring, Ping/Echo, Heartbeat(주기적 생존 알림 전송), Voting(여러 노드들의 처리 결과로부터 오류 감지) 등
- Recovery
=> Exception Handling, Rollback, Active Redundancy(Hot Spare, 복제된 노드들을 모두 active 상태로 하여 작업을 양쪽에서 모두 수행), Passive Redundancy(Warm Spare, active 노드가 작업을 처리하고 나머지 passive 노드들은 주기적으로 업데이트), (Cold)Spare(실패 반영 전까지는 아무 것도 안 하다가 실패 발생 시 복제된 노드가 원본 노드를 대체), Retry, Ignore 등의 Preparation & Repair
=> State Resynchronization, 점증적 재시작 등의 Reintroduction

- Prevention
=> Memory Leakage 등 문제가 있는 요소 제거, 통계를 사용한 예측 및 방어, 리소스 추가 등

(3) Security
: 승인 받지 않은 접근으로부터 데이터와 정보를 보호하는 능력. 기밀성/무결성/보안 공격에 대한 가용성을 포함한다.

보안 공격 ------> Security Tactics -----> 공격 감지/방어/복구, 이후 추적

**Security Tactics**
- 침입 감지
=> 알려진 패턴과 비교, 해시값/CheckSum 검증, 트래픽 이상 감지 등

- 공격에 대한 저항(방어)
=> 데이터 암호화, 사용자 Identification/Authorization/Authentication을 통한 접근 제한, 데이터/개체 분리를 통한 공격 영향 최소화, 입력 Validation

- 공격 대응
=> 접근 차단(셔터 내리는 것과 비슷), 일정 시간 정보 잠금, 알림 전송

- 복구
=> 공격 기록 관리, 시스템 및 데이터 복구


(4) Usability(사용성)
: 사용자가 쉽게 원하는 작업을 할 수 있게 해주는 시스템의 능력. Efficiency와 Learnability를 포함한다.

시스템 효율적인 사용 ----> Usability Tactics ----> 적절한 기능 제공 및 예측

- User Initiative(사용자가 주도하는 작업에 대한 반응)
=> Cancel, Undo, pause/resume, aggregate(grouping) 등의 기능이 적절한 시점에 제공되어야 함
=> Cancel 시 리소스가 해제되어야 함

- System Initiative(시스템이 주도하는 기능)
=> UI/UX를 고려한 기능 배치 및 구성
=> 사용자 행위 유추나 예상 시간 계산 등 예측 작업


(5) Performance
: 시간적 요구사항을 만족하기 위한 소프트웨어 시스템의 능력. 사용자가 요청한 이벤트에 대해 지정된 시간 내 반응이 이루어져야 하며, latency, deadline(timeout), throughput(단위 시간 내 처리량), jitter(허용 가능한 지연 수준) 등의 수치를 고려해야 한다.

transaction 요청 ---> Performance Tactics ---> 제약시간 내 transaction 처리

**Performance Tactics**
- Control Resource Damand(요구된 리소스 제어)
=> Data Stream 내 Sampling Rate를 줄여서 처리하는 등의 연산 부하 절감
=> Event Queuing, Event priority 관리 및 스케줄링 등
=> 네트워크 통신 비용을 줄이거나(자원을 localize), 중재자 제거, Critical Session 최소화를 통해 지연을 줄일 수 있음

- Manage Resources
=> 자원 확장 또는 복사, Load Balancing, Caching
=> 병렬처리, 데이터 복제를 통한 중복 관리 등