* [MVC Architecture Style](#mvc-architecture-style)
   * [Factory Method Pattern](#factory-method-pattern)

* [Creational Patterns - Object Scope](#creational-patterns---object-scope)
   * [Abstract Factory Pattern](#abstract-factory-pattern)
   * [Builder Pattern](#builder-pattern)
   * [Prototype Pattern](#prototype-pattern)
   * [Singleton Pattern](#singleton-pattern)

* [Structural Patterns](#structural-patterns)

* ⭕ Issues
   * [Blackboard Style vs Shared Repository Style](#-blackboard-style-vs-shared-repository-style)
   * [](#-adapter-패턴으로-구현한-stl-자료구조)

## Software Architecture Styles

#### MVC Architecture Style

#### Layered Style

#### Dispatcher Architecture Style

#### Pipes and Filters Style

#### Publish-Subscribe Style

#### Microkernel Architecture Style

#### Microservice Architecture Style

#### N-tier Architecture Style

#### Client Server Architecture Style

#### Peer-to-peer Architecture Style

#### Event-driven Architecture Style

#### Batch Sequential Style

#### Blackboard Style

#### Shared Repository Style
: 공동의 저장소(DB)와 연결된 여러 어플리케이션(Data Accessor)들에서 직접 접근하여 데이터를 공유하는 Architecture Style.<br>

- Applicable Situation : 여러 어플리케이션들에서 공통된 저장소를 통해 대용량 데이터를 효율적으로 공유하고 싶을 때 사용한다.<br>
- 장점 : 각 어플리케이션의 입장에서는 공통 저장소에 새로운 값을 넣기만 하면 되고, 다른 쪽에서 넣은 모든 데이터도 얻을 수 있으므로 상호 간 통신이나 동기화 작업이 필요 없어 데이터 공유에 효율적이다.<br>
- 단점 : DB Schema의 변경이 모든 어플리케이션의 구현에 영향을 미칠 수 있고, 공통 저장소가 성능 병목 지점 및 Single Point of Failure가 될 수 있다.<br>

참고 : https://mypark.tistory.com/entry/Architecture-Styles