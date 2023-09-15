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

#### Layered Style

#### Dispatcher Architecture Style
똑같은 서버를 replication해서 관리하는 구조.

#### Pipe and Filter Style
Filter는 Data 처리 Component, Pipe는 Data를 전송하는 Component
Data가 streaming 형태일 때 사용한다.

#### Publish-Subscribe Style

#### Microkernel Architecture Style

#### Microservice Architecture Style

#### N-tier Architecture Style
tier : Architectrue 내 물리적 구성 요소. UML에서는 Node라고 부른다.

#### Client Server Architecture Style
여러 Client 어플리케이션들이 Server가 제공하는 기능들을 공유한다. 
단점 : Client-Server 간 네트워크 통신으로 인한 오버헤드가 있다.

#### Peer-to-peer Architecture Style
Peer들 간의 Collaboration

#### Master-Slave Architecture Style
Master와 연결된 여러 Server(Slave)들에게 각자 다른 작업(dedicated service)을 할당하는 구조. 각 서버는 복제본이 아니다.

#### Event-driven Architecture Style


#### Batch Sequential Style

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

<<이미지>>
https://miro.medium.com/v2/resize:fit:1400/0*9W0PtgPXpCzXt9_c.jpg

### ⭕ Shared Repository Style vs Blackboard Style
Shared Repository는 Passive한 공통 저장소의 역할만 하는 반면 Blackboard는 공통 저장소 역할을 함과 동시에 데이터의 변경을 Controller에게 알려주는 Active한 주체이다.

참고 : https://mypark.tistory.com/entry/Architecture-Styles