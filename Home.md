## 정리해야 할 것
**Interpreter vs Compiler**
- Interpreter : 코드를 한 줄씩 읽어 들여 해석하고 그때마다 코드를 직접 실행하는 방식으로 동작한다. 개발이 빠르고, 한 줄씩 실행하기 때문에 디버깅에 용이하다. 또한 플랫폼에 독립적으로 스크립트를 실행할 수 있으나, 코드 실행을 위해서는 반드시 인터프리터가 필요하므로 배포에 용이하지 않다.
- Compiler : 프로그래밍 언어로 작성된 전체 코드를 기계어로 변환하는 과정(컴파일)을 거쳐 실행 파일을 생성하는 방식으로 동작한다. 따라서 Compile Time이 필요하지만 구문 오류나 타입 오류 등을 미리 검출하여 실행 시간 오류를 줄일 수 있고, 실행 속도가 인터프리터보다 빠르다. 실행 파일은 소스코드가 없어도 다른 machine에서 실행 가능하기 때문에 배포 시 컴파일러를 함께 배포할 필요가 없다.

** 컴파일 언어가 빠른 이유**
컴파일 언어가 인터프리터로 실행하는 스크립트보다 빠른 이유는 다음과 같다.
- 기본적으로 컴퓨터가 바로 실행할 수 있는 기계어 코드를 생성하기 때문에 빠르다.
- 컴파일 시 여러 최적화 기법(inline 확장, 반복문 최적화, 불필요한 코드 제거 등)을 사용하여 소스코드를 최적화한다.
- 인터프리터는 실행 시점에 변수의 타입을 동적으로 결정하지만 컴파일 언어는 Compile Time에 정적으로 타입을 결정한다.
- 반복 실행 시 실행 파일의 일부를 캐싱한다.

**Shallow Copy vs Deep Copy**<br>
shallow copy(얕은 복사)와 deep copy(깊은 복사)는 객체 복사에 사용되는 두 가지 주요 방법입니다. 이 두 방법은 객체의 내용을 새로운 객체로 복사하는데 사용되며, 그러나 복사하는 방법에 차이가 있습니다.<br>

Shallow Copy (얕은 복사):<br>
얕은 복사는 원본 객체의 주소를 공유하는 방식으로 동작합니다. 원본 객체와 복사본 객체는 동일한 내부 객체(또는 자식 객체)를 참조합니다. 즉, 객체 자체는 복사되지만 그 내부 객체는 동일한 메모리 주소를 공유합니다. 만약 내부 객체가 변경되면 원본과 복사본 모두 영향을 받습니다.
얕은 복사는 복사 작업이 빠르고 비용이 적게 든다는 장점이 있지만, 원본과 복사본 사이에 연결이 유지되어 의도치 않은 결과를 초래할 수도 있습니다.

Deep Copy (깊은 복사):<br>
깊은 복사는 원본 객체와 복사본 객체가 완전히 별개의 메모리 주소를 가지며, 객체 내부의 모든 객체들까지 재귀적으로 복사됩니다. 따라서 원본과 복사본은 서로 독립적이며, 한 객체의 변경이 다른 객체에 영향을 미치지 않습니다.
깊은 복사는 복사 작업이 더 복잡하고 비용이 많이 들지만, 원본과 복사본이 서로 독립적으로 동작하는 것이 보장되므로 안정성과 예측 가능성을 높여줍니다.

얕은 복사와 깊은 복사의 선택은 상황에 따라 다르며, 객체의 구조와 복사해야 하는 내용을 고려하여 적절한 방법을 선택해야 합니다. 얕은 복사는 객체가 복잡한 참조 구조를 가지지 않을 때 사용할 수 있고, 깊은 복사는 객체 내부에 자식 객체들이 있거나, 원본과 복사본이 독립적으로 동작해야 할 때 유용합니다.

언어에 따라 얕은 복사와 깊은 복사를 지원하는 메서드나 기능이 다를 수 있으므로 개발 언어의 문서를 참조하여 해당 기능을 사용하거나 직접 구현해야 합니다.

2. C++ 언어 관련
3. Cloud & DevOps + build 자동화
4. 네트워크 & Web(MVC)
5. 컴퓨터 구조
6. 운영체제(프로세스 스케줄링, 멀티 스레딩)
7. 인공지능

8. SW Testing<br>
Mock vs Stub : 진짜 객체와 똑같이 작동하도록 한 객체란 것은 동일하지만 Mock은 asserting의 target, Stub은 아님<br>

Pyscript vs Pyodide (WebAssembly)<br>
- Pyscript는 Python 코드를 Javascript 코드로 변환한 것을 브라우저에서 해석하는 방식<br>
- Pyodide는 사용자 로컬에 웹 브라우저 샌드박스(가상 환경)를 구성하고 Python 인터프리터 + 라이브러리들을 담은 모듈을 그 안에 다운로드하여 브라우저 내에서 
Python 코드를 실행시키는 방식<br>
=> 서버의 개입 없이 로컬 리소스를 사용하여 코드를 실행시킨다.

Class Diagram : target 시스템의 영구적인 데이터를 객체 형태로 나타내고 클래스의 attribute, operation, 클래스 간 관계 정의
Sequence Diagram : message 전달 관계를 중점으로 객체 간의 상호작용을 보여줄 때 사용. 하나의 message 흐름을 코드 한 줄로 구현 가능.
State Machine Diagram : 상태 전이와 그로 인한 변화(state dependent behavior)가 명확히 정의되어 있는 시스템에 대해 사용. 이런 시스템에 대해 대체할 다른 diagram이 없음. State Machine Diagram으로 설계된 내용을 구현하기 위해 State Pattern을 사용하면 좋다.
Architecture Style : Design Pattern이 특정 문제 해결을 위한 해결책이라면 Architecture Style은 전체 시스템 구조와 관련된 해결책임.
DFD에 대한 설명 추가
DFD의 Data Store는 DB table => class가 됨
context view에서는 data flow의 이름은 표현하지 않고 화살표만 표현하면 됨.
DFD에서 Data Store는 하나의 process에만 연결될 수 있음. 따라서 두 개의 process에 연결되어야 하는 Data Store가 있다면 둘 다에 존재해야 함
이전 기록, 즉, session (result of business logic)data는 반드시 저장되어야 함.
모든 data flow는 process와 이루어져야 함!!

### ⭕ Relationships between Classes
결합도 순 : Dependency < Association < Aggregation < Composition < Inheritance

- Class-level Relationship
   - Dependency : 두 클래스의 instance 간 temporal link. 보통 A 클래스의 메소드에서 B type을 인자로 받아 사용할 때 사용한다.
   - Association : 두 클래스의 instance 간 persistent link. 두 클래스는 포함 관계가 아니라 동등한 관계이다. 즉 양쪽의 instance는 독립적으로 생성 및 소멸된다. 보통 A 클래스에서 B type을 필드로 참조하고 있을 때 사용하며, 상호 간 invocation이나 주고 받는 것이 있을 때 연결하기도 한다.
   - Aggregation : part object가 없으면 whole object를 생성할 수 없다. 즉 생성자에서 part object를 주입 받거나 생성해야 한다.
   - Composition : part object가 없으면 whole object를 생성할 수 없으며, whole object와 part object가 함께 소멸되는 것이 보장된다. 즉 생성자에서 part object를 주입 받거나 생성하고 소멸자에서 delete해야 한다.

- Instance-level Relationship
   - Inheritance : 클래스 간의 상하 관계. subclass가 생성될 때 상속 받은 attribute들을 초기화해야 하기 때문에 subclass에서 superclass의 생성자가 기본적으로 호출된다. 소멸자도 마찬가지. 즉 subclass는 superclass에 생성부터 소멸까지 의존한다.

dependency가 Relationship을 상속, association이 dependency를 상속(part object까지 갖고 있음), composition이 association을 상속(part object를 지워야된다는 조건 포함), inheritance Relation을 상속 받음.

<<전체 상속 구조 그림 필요>>


### ⭕좋은 SW Architecture란? <<<<<<각 내용 확인 후 보수 필요>>>>>>
- 개발 이후 유지보수가 용이한 설계(보통 유지보수 비용이 개발 비용의 2배 이상)
- Domain Knowledge의 특성과 잘 융합된 설계
- Stakeholder(이해관계자)들의 요구사항을 잘 만족시키고 SW 품질 사양을 만족시키는 설계
- Design이란 Essential decision making for implementation이므로 design한 그대로 핵심 기능이 구현될 수 있어야 함. 즉, SW 구현 능력만 갖춘 누구나 design을 보고 핵심 기능을 구현할 수 있어야 할 듯?
- 요구사항이 변할 것을 미리 감안해서 변할 수 있는 것들은 변화에 유연하게 설계해야 함(open-closed principle)
즉, Design == Implementation 이다!!!!!!!!

## SW 설계 과정
Requirements Refinement (요구사항 정제) => 기능/비기능적 요구사항에 대한 명세서 SRS(Software(System) Requirement Specification)<br>
-> System Context Analysis (Target 시스템과 도메인에 대한 분석)<br>
-> Schematic(Skeleton) Architecture Design with Architecture Styles (골조 설계)<br>
-> Architecture Design for Views (각 View에 따른 설계)<br>
-> Architecture Design for NFRs (NFR을 고려한 설계)<br>
-> Architecture Validation (마지막 검증) => 설계 결과 명세서 AD(Architecture Description 또는 Architecture Design Specification)<br>

#### Requirements Refinement
(1) 시스템의 Stakeholder 식별<br>
(2) Functional Requirements 정제<br>
(3) Stakeholder별 Architectural Concern 얻어내기<br>
(4) Non-functional Requirements 정제<br>

#### System Context Analysis
(1) Boundary Context Analysis by 간단한 DFD(Data Flow Diagram)
(2) Functional Context Analysis by Usecase Diagram
(3) Information Context Analysis by Class Diagram

#### Schematic(Skeleton) Architecture Design with Architecture Styles<br>
(1) Identify Types of the System<br>
(2) Define Candidate Architecture Styles<br>
(3) <<추가 필요>>


#### Architecture Design for Views
사람이 똑똑하지 않기 때문에 여러 가지 View로 나눠서 Architecture를 design해야 한다. 실제 건축에서도 View를 분리하여 설계한다. 각 View에서의 지침사항인 ViewPoint를 잘 정의하면 View 설계가 쉬워진다.<br>
(1) Functional View : Method 관점에서의 결정. Usecase Diagram 정제.<br>
(2) (Persistent)Information View : Data 관점에서의 결정. Class Diagram 정제.<br>
(3) Behavior(Workflow, Process) View : Runtime 실행 순서(특히 main 함수의 control flow) 관점에서의 결정. Activity Diagram 정제<br>
(4) Development View : 실제 구현 관점에서의 결정. mandatory if applicable<br>
ex) 세부 알고리즘, framework, 학습 dataset, 핵심 feature 지정 등<br>
(5) Deployment View : 시스템 설치(HW/SW/Network) 관련 결정과 운영 준비<br>
ex) Device Node(Main Memory, Peripherals, GPU 등), Environment Node(OS 등 Application과 HW 사이의 모든 것)

#### Design for NFRs
ISO 표준에서는 NFR을 4개의 Quality로 나누는데, 앞의 Quality가 다음 Quality에 영향을 미친다.<br>
- Process Quality : 적절한 방법론<br>
- Internal Quality : Design Quality<br>
- External Quality : Source Code 구현의 Quality<br>
- Quality in Use : user가 느끼는 제품의 품질. 개발 시 예상했던 요구사항과 사용자의 경험이 다를 수 있으며, 사용자 환경이 개발 환경과 다를 수 있기 때문에 External Quality와 분리된다.<br>

NFR을 만족시키기 위해 각 품질 속성에 맞는 적절한 Tactic들을 평가하여 적용한다.
(1) Identify Facts and Policies : 주어진 NFR에 대해 누구나 믿을 수 있을만한 관련 지식, 표준 찾기
(2) Define Criteria for Tactics : 주어진 Fact들을 보고 도출할 수 있는 바람직한 기준 설정
(3) Define & Evaluate Candidate Tactics : 주어진 Criteria를 만족시킬 수 있는 수단(tactic)들을 찾고 Cost, Benefit 분석 후 평가
(4) Analyze impacts of Tactics : 각 View 기반 설계에 대한 영향성 분석
(5) Apply Tactics on Views : 각 View 기반 설계에 결정된 Tactic들을 반영



### 디자인패턴들
1. Factory Method 패턴
Object를 생성하는 interface를 정의하고 어떤 Concrete Class가 생성될지는 subclass에게 맡기는 디자인 패턴. client가 실제로 어떤 객체가 생성되는지 모르며, 따라서 client의 영향 없이 객체 생성을 변경할 수 있다. ex) 기존 main에서 new ConcretePizza -> 변경 후 main에서 PizzaStore의 createPizze만 호출

2. Composite 패턴
Object의 계층 구조를 위한 디자인 패턴으로, 단일 object와 복합 object 구분 없이 동일한 인터페이스로 관리할 수 있다.
ex) 파일 시스템 : 폴더와 파일이 계층 구조로 존재하며 단일 operation을 가진다.

3. Strategy 패턴
알고리즘을 encapsulate하여 알고리즘을 런타임에 교환하여 사용할 수 있는 디자인 패턴. Client와 상관 없이 알고리즘을 변경할 수 있다는 장점이 있다. Context는 Strategy attrubute로 가지고 있으며, Concrete Strategy에서 overriding된 알고리즘들을 호출할 수 있다.