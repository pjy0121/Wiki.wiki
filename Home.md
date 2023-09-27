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
Timing Diagram : 시간의 변화에 따른 이벤트의 발생과 그에 따른 object의 상태 전환을 표현하는 데 사용되는 다이어그램

DFD에 대한 설명 추가
DFD의 Data Store는 DB table => class가 됨
context view에서는 data flow의 이름은 표현하지 않고 화살표만 표현하면 됨.
DFD에서 Data Store는 하나의 process에만 연결될 수 있음. 따라서 두 개의 process에 연결되어야 하는 Data Store가 있다면 둘 다에 존재해야 함
이전 기록, 즉, session (result of business logic)data는 반드시 저장되어야 함.
모든 data flow는 process와 이루어져야 함!!

### 디자인패턴들
1. Factory Method 패턴
Object를 생성하는 interface를 정의하고 어떤 Concrete Class가 생성될지는 subclass에게 맡기는 디자인 패턴. client가 실제로 어떤 객체가 생성되는지 모르며, 따라서 client의 영향 없이 객체 생성을 변경할 수 있다. ex) 기존 main에서 new ConcretePizza -> 변경 후 main에서 PizzaStore의 createPizze만 호출

2. Composite 패턴
Object의 계층 구조를 위한 디자인 패턴으로, 단일 object와 복합 object 구분 없이 동일한 인터페이스로 관리할 수 있다.
ex) 파일 시스템 : 폴더와 파일이 계층 구조로 존재하며 단일 operation을 가진다.

3. Strategy 패턴
알고리즘을 encapsulate하여 알고리즘을 런타임에 교환하여 사용할 수 있는 디자인 패턴. Client와 상관 없이 알고리즘을 변경할 수 있다는 장점이 있다. Context는 Strategy attrubute로 가지고 있으며, Concrete Strategy에서 overriding된 알고리즘들을 호출할 수 있다.


### View
[SW Architecture View]
건축 구조도에 단면도(여러 층, 수직), 평면도(한 층, 수평), 배치도 등 여러 지도(View)가 있는 것처럼 SW 설계에도 여러 ViewPoint(관점)로 구조화할 수 있다.

- View : 시스템을 이루는 SW요소들의 집합과 SW요소들의 연관 관계를 추상적으로 표현한 것
- View Point : View를 구조화하는 관점

단면도는 Module View,
=> 개발자 관점의 정적인 설계. 이를 보고 코드를 작성한다. 
ex) class나 package, DB table 등과 그것들의 관계
평면도는 Runtime View(Component & Connector View)로 대응된다.
=> 사용자의 기대를 만족시키기 위한 설계. 시스템 실행 시에만 존재하게 된다.
ex) 객체, thread, process 등과 그것들의 call/return 관계
Allocation View는 시스템 내 서로 다른 요소 사이에 발생하는 mapping 관계를 나타내는 설계이다. 
ex) client-server 간 mapping, docker container 구성 등

ex) Module View
1층          main
2층 split lower upper merge
3층    config input/output

ex) Runtime View => 단면도에서 한 층을 잘랐다고 보면 됨
      lower
split      merge
      upper


[Module View]
주요한 구현 단위(모듈)를 열거하고 모듈 간 관계 표시가 중점이 됨.
Module View는 구현을 위한 View이므로 주로 internal quality attribute(Modifiability, Reuseability 등)에 관심이 있으며, 성능, 신뢰성과 같은 runtime 품질 분석에는 부적합함.

Package 단위로 보여주는 Decomposition Style이나
<<uses>>로 표현하는 Uses Style이나 interface 구현을 의미하는 Generalization Style, Layered Style을 포함함.


[C&C View]
실행 시간에 존재하는 요소들(메모리에 올라가는 것들)과 그것들의 상호작용에 따른 정보의 흐름이 중점이 됨.
Pipe and Filter, Shared Data, Publish-Subscribe, Client-Server, Peer to Peer Style을 포함함.

개별 컴포넌트의 인터페이스들을 'Port'라고 부르며, 두 컴포넌트 간의 상호작용 메커니즘을 표현하기 위해 연결하는 선을 'Connector'라고 부름. Connector도 하나의 컴포넌트로 볼 수 있으며 이를 위한 인터페이스를 'Role'이라고 부름. Role은 Port와 연결되는 지점이 된다.
성능, 신뢰성, 가용성 등이 주요 quality attribute가 된다.


[Allocation View]
비용 예측이나 시스템 구성 요소들의 배치를 표현하는 데 도움이 됨. Deployment View를 포함함.
메모리와 계산 능력을 가진 단위를 노드로 부르고, 이들 간의 통신 경로나 dependency를 다이어그램 상에 표현한다. 그 과정에서 파일과 같은 산출물이 있다면 노드 내에 <<artifact>> 키워드의 사각형을 두어 표현한다. 



[네트워크]
- SSH(Secure Shell) : 원격 컴퓨터의 터미널 세션을 안전하게 제어하기 위한 통신 프로토콜. 기존에는 TelNet을 사용하였으나 보안성 때문에 SSH로 대체되었다. 어떤 shell을 쓰든 SSH로 원격 로그인 및 터미널 제어가 가능하며, SCP(Secure Copy Protocol나 SFTP(Secure File Transfer Protocol) 등의 프로토콜 확장을 사용한다면 파일 전송도 가능하다. Unix 시스템을 위해 만들어진 프로토콜이지만 Windows에서도 사용 가능하다. SSH 기본 Port는 22번이다.
- curl(Client for URLs) : CLI에서 URL에 접근하거나 URL을 통해 데이터를 주고 받는 데 사용되는 도구 및 라이브러리. HTTP, HTTPS, FTP, SCP, SMB 등 여러 프로토콜의 (프로토콜 접두사에 따른)URL 기반 통신에 사용 가능하다. 즉 로컬에서 터미널을 열거나 SSH로 원격 서버의 터미널을 열어서 curl을 통해 특정 URL에 접근할 수 있다.