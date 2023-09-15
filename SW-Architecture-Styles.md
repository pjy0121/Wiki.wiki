* [MVC Style](#mvc-style)
   * [Factory Method Pattern](#factory-method-pattern)

* [Creational Patterns - Object Scope](#creational-patterns---object-scope)
   * [Abstract Factory Pattern](#abstract-factory-pattern)
   * [Builder Pattern](#builder-pattern)
   * [Prototype Pattern](#prototype-pattern)
   * [Singleton Pattern](#singleton-pattern)

* [Structural Patterns](#structural-patterns)

* ⭕ Issues
   * [Shared Repository Style vs Blackboard Style](#-shared-repository-style-vs-blackboard-style)
   * [](#-adapter-패턴으로-구현한-stl-자료구조)

## SW Architecture Styles

#### MVC Style
사용자와의 interaction이 필요한 GUI 기반 어플리케이션 개발을 위한 Architecture Style. Model, View, Control Layer로 구성된다.

#### Layered Architecture Style
시스템을 고유 역할을 가진 여러 layer로 나누는 설계. 각 Layer는 독립된 R&R을 갖고, 바로 하위 layer에 대해서만 dependency를 갖는다.
복잡성 관리를 위해 바로 하위 layer와만 dependency를 가지게 하고 하위 layer와도 interface를 통해서만 참조하도록 하여 상위 layer가 하위 layer들의 변경에 영향을 받지 않도록 함

#### Dispatcher Architecture Style
똑같은 서버를 replication해서 관리하는 구조.

#### Pipe and Filter Style
Applicable Situation
(1) 한 시스템 안에 데이터를 처리하는 컴포넌트(Filter)가 여러 개 필요할 때
(2) Filter 간 데이터를 송수신하는 방식이 streaming 방식(queuing)으로 가능할 때(단, 데이터를 모아서 보내는 경우엔 batch sequential style을 사용)
(3) 한 Filter의 output을 복수 개의 Filter에 넘겨야 할 때

장점 : Filter는 독립적인 data 처리 모듈이므로 재사용 가능하다.

#### Batch Sequential Style
컴포넌트 사이에 Data 전송이 일어나며 Data의 처리가 순차적일 경우 사용한다.

Filter는 Data 처리 Component, Pipe는 Data를 전송하는 Component

#### Publish-Subscribe Style

#### Microkernel Architecture Style

#### Microservice Architecture Style
Client와 작은 기능들을 담당하고 있는 여러 microservice들 사이에서 오케스트레이션을 해주는 gateway를 두는 구조. gateway는 서비스를 제공하는 제공자가 여러 개 있을 때 interface를 adaptation해주고 현재 부하나 상태를 고려하여 service binding을 해준다.
복잡하고 제공해야 하는 독립적인 서비스들이 많으며, 자주 확장될 수 있는 시스템에 사용한다. 각 서비스는 시스템 외부에 존재한다.

What are the benefits of the style?
새로운 서비스 추가에 유리하며 공통 기능이 microservice로 분리되어 재사용성이 높아져서 비용 절감, 중간에 있는 gateway가 각각의 service들에 대한 오케스트레이션을 담당하여 load balancing 가능, 개별 service에 대한 별도 배포가 가능하도록 docker 같은 linux container 기술들을 접목시키기에 적합함, 하나의 service가 죽더라도 시스템 전체가 마비되지는 않음(high availability), 소비자(consumer) 입장에서는 수많은 기능 중 원하는 기능을 선택하여 제공받을 수 있음
=> provider 입장과 consumer 입장에서 따로 설명할 수 있으면 좋을 듯. 특히 consumer 입장이 중요

- What are the drawbacks of the style?
시스템의 구조가 복잡해지고 네트워크 상의 통신에 의한 overhead가 있을 수 있음, 통신 과정에서의 데이터 손실이나 데이터 동기화 관련 문제를 고려해야 함, stateful session 관리가 거의 불가능함(모든 client session에 대한 중간 상태 같은 걸 저장해주지 않고 대부분의 operation들이 개별 처리됨)

- 왜 Microservice Architecture로 전환할까?
user base 확보를 통해 각종 user contents, data를 확보할 수 있어 business에 도움이 되는 정보를 B2G로 팔 수 있음.


#### N-tier Architecture Style
네트워크 상에 여러 개의 물리적 computing system(tier)이 연결된 Architecture Style 
tier : Architectrue 내 물리적 구성 요소. UML에서는 Node라고 부른다.

#### Client Server Architecture Style
여러 Client 어플리케이션들이 Server가 제공하는 기능들을 공유한다. 
단점 : Client-Server 간 네트워크 통신으로 인한 오버헤드가 있다.

#### Peer-to-peer Architecture Style
Peer들 간의 Collaboration

#### Master-Slave Architecture Style
Master와 연결된 여러 Server(Slave)들에게 각자 다른 작업(dedicated service)을 할당하는 구조. 각 서버는 복제본이 아니다.

#### Event-driven Architecture Style
Event broker과 handler를 이용한 event 처리 구조. event 자율 처리 시스템을 만들 때 필수적임.

#### Broker Architecture Style
Client와 Server 사이에 위치하는 Broker Node가 각자의 역할을 대신 수행해준다.
Applicable Situation
여러 서비스 또는 컴포넌트끼리 통신을 해야 하는 상황. 특히 Message Queue 및 event-based 시스템에서 주로 사용된다.

장점 : 
(1) Client-Server가 Decoupling되어 Client는 Server의 상황이나 위치 등을 신경 쓰지 않아도 된다.
(2) Broker Node에서 트래픽 관리 및 Load Balancing 작업을 할 수 있다.

단점 :
(1) Broker가 성능 병목 지점 및 Single Point of Failure가 될 수 있다. 
(2) Message Passing이 두 배로 늘어나기 때문에 런타임 오버헤드가 생긴다.


#### Shared Repository Style
: 공동의 저장소(DB)와 연결된 여러 어플리케이션(Data Accessor)들에서 <u>직접 접근</u>하여 데이터를 공유하는 Architecture Style.<br>

<<이미지>>
https://mblogthumb-phinf.pstatic.net/MjAxOTAyMTZfOTAg/MDAxNTUwMjk1NjAxNDYy.v2r7dcr1RsaPeHZH1pcjsyHIwHtduAXEKHU40NcOUyIg.WjaYdH9hbKx6c6dwohi6ffCyYkz1htJjr6XtCUQJwcMg.PNG.wowzzin/image.png?type=w800

- Applicable Situation : 여러 어플리케이션들에서 공통된 저장소를 통해 대용량 데이터를 효율적으로 공유하고 싶을 때 사용한다.<br>
- 장점 : 각 어플리케이션의 입장에서는 공통 저장소에 새로운 값을 넣기만 하면 되고, 다른 쪽에서 넣은 모든 데이터도 얻을 수 있으므로 상호 간 통신이나 동기화 작업이 필요 없어 데이터 공유에 효율적이다.<br>
- 단점 : DB Schema의 변경이 모든 어플리케이션의 구현에 영향을 미칠 수 있고, 공통 저장소가 성능 병목 지점 및 Single Point of Failure가 될 수 있다.<br>

#### Blackboard Style
문제 해결을 위해 raw data를 high level의 data로 변환해야 할 경우 사용. public dataset을 넣어둔 blockboard의 변화를 모니터링하고 다음 action을 결정하는 controller 컴포넌트가 있다.

<<이미지>>
https://miro.medium.com/v2/resize:fit:1400/0*9W0PtgPXpCzXt9_c.jpg

### ⭕ Shared Repository Style vs Blackboard Style
Shared Repository는 Passive한 공통 저장소의 역할만 하는 반면 Blackboard는 공통 저장소 역할을 함과 동시에 데이터의 변경을 Controller에게 알려주는 Active한 주체이다.

참고 : https://mypark.tistory.com/entry/Architecture-Styles