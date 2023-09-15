### 1. OOP Concepts
- abstraction(추상화) : 어떤 객체의 복잡한 세부 사항은 감추고 중요한 측면을 강조하는 프로그래밍 기법
- encapsulation(캡슐화) : 외부에 노출해야 하는 부분과 아닌 부분을 명확하게 구분하여 내부적으로 어떻게 동작하는지 몰라도 쉽게 사용할 수 있도록 하는 프로그래밍 기법
- inheritance : 클래스를 계층화하여 기반 클래스가 가지고 있는 속성과 기능들을 파생 클래스가 가지게 하는 것
- polymorphism : 하나의 인터페이스로 context에 따라 각기 다른 구현으로 동작할 수 있는 능력. 즉 동일한 코드가 상황(객체의 종류)에 따라 다르게 동작하게 만든다.
- overriding :
- overloading :

### 2. OOAD
- usecase diagram : 시스템의 외부 actor와 FR을 정의<br>
=> Actor, Usecase, Association(제어의 흐름), Include(내부적으로 수행되는 기능), Extend(추가 기능)<br>
- class diagram : target 시스템의 영구적인 데이터를 객체 형태로 나타내고 클래스의 attribute, operation, 클래스 간 관계 정의<br>
=> class, relationship(dependency(두 클래스의 instance 간 temporal link. 메소드 인자로 받음), association(두 클래스의 instance 간 persistent link. 양쪽 클래스가 equal 관계), aggregation(포함 관계. part object이 없으면 whole object 생성 불가), composition(포함 관계. part object이 없으면 whole object 생성 불가 + 함께 소멸), generalization(생성부터 소멸까지 의존)), cardinality(의존 관계를 가질 수 있는 instance의 개수)<br>
- sequence diagram : 객체 간의 상호작용을 시각적으로 표현 / 시간 순서, 병렬처리/동시성 파악 쉬움<br>
=> Role, Message(Sync, Async, Return, Create, Destroy, Self), Life Line(호출-반환 표현), Guard(단일 조건문), Fragments(alt : switch-case, opt : if, loop, break, seq : dependency 없는 시나리오들 간 가능한 모든 순서 고려)<br>
- state machine diagram<br>
- timing diagram<br>
- activity diagram : 시스템 내 모든 유효한 실행 경로 정의<br>
=> initial node, final node, 화살표(control flow), decision(switch-case), merge(복수 개 join)

### 3. Design Patterns


### 4. Architecture Styles

### 5. Requirement Engineering

### 6. Skeleton/Core Architecture
Architecture Style의 적용성 평가를 어떻게 하는가? + 그 부분 보고서 내용

### 7. Design for Views
Applying ViewPoints

### 8. Design for NFRs
Tactics for NFR

### 9. Architecture 평가
ATAM : 시나리오 기반으로 SW Architecture를 평가하는 방법.

### 10. Re-engineering