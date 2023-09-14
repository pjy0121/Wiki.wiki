* [MVC Architecture Style](#mvc-architecture-style)
   * [Factory Method Pattern](#factory-method-pattern)

* [Creational Patterns - Object Scope](#creational-patterns---object-scope)
   * [Abstract Factory Pattern](#abstract-factory-pattern)
   * [Builder Pattern](#builder-pattern)
   * [Prototype Pattern](#prototype-pattern)
   * [Singleton Pattern](#singleton-pattern)

* [Structural Patterns](#structural-patterns)

* ⭕ Issues
   * [](#-클래스-adapter-vs-객체-adapter)
   * [](#-adapter-패턴으로-구현한-stl-자료구조)

## Software Architecture Styles

#### MVC Architecture Style

#### Blackboard Style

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

#### Shared Repository Architecture Style
고려 시점 : 여러 어플리케이션들에서 공통된 저장소를 통해 효율적으로 데이터를 공유하고 싶을 때 사용. 어플리케이션들 입장에서는 데이터를 쓰기만 하면 끝이므로 효율적.
장점 : 
단점 : DB Schema의 변경이 모든 Application의 구현에 영향을 미칠 수 있고, Shared R성능 병목/Single Point of Failure가 될 수 있음