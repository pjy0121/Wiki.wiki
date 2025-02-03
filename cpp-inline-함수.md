* [inline 함수](#inline-함수)
   * [일반 함수 vs 인라인 함수](#일반-함수-vs-인라인-함수)
   * [inline 함수의 특성](#inline-함수의-특성)
   * [C의 inline vs C++의 inline](#c의-inline-vs-c--의-inline)
   * [const_cast](#const_cast)

* ⭕ Issues
   * [어떤 함수들이 inline화 될까?](#-어떤-함수들이-inline화-될까-)
   * [그럼 inline 키워드를 안 쓰면 되는 건가?](#-그럼-inline-키워드를-안-쓰면-되는-건가-)

## inline 함수
: 함수 호출 오버헤드를 줄이고 실행 속도를 개선하기 위해 설계된 기능

### 일반 함수 vs 인라인 함수
- 함수의 동작 방식<br>
: 프로그램 실행 중 특정 함수가 호출되면 스택 프레임을 생성하고 매개변수들과 레지스터값 등을 저장한 뒤, 해당 함수의 주소로 점프하여 함수를 실행하고 반환값을 저장하여 다시 원래 실행하던 주소로 되돌아온다.

- inline 함수의 동작 방식<br>
: 함수 호출을 코드 삽입으로 대체해 다른 주소로 점프했다가 올 필요가 없고 함수 호출 과정에서 스택 프레임 생성/해제 오버헤드가 감소하여 실행이 매우 빠르다.<br>

ex)
```cpp
inline int add(int a, int b) { 
    return a + b;
}

int main() { 
    return add(3, 5);
}
```

   (1) inline화가 되지 않았을 경우
   ```asm
   add:
       lea eax, [rdi+rsi]
       ret
   main:
       mov edi, 3
       mov esi, 5
       call add
       ret
   ```

   (2) inline화 되었을 경우
   ```asm
   main:
       mov eax, 8  ; 직접 값 치환
       ret
   ```

### inline 함수의 특성
- 장점<br>
: 일반 함수 호출보다 빠르다. 또, 매크로는 매개변수나 반환형을 결정할 수가 없어 괄호로 도배를 해줘야 하는 데 반해 일반 함수와 똑같이 쓰면 되므로 논리적 오류에 대해 더 안정적이고 작성이 쉽다.

- 단점<br>
: 매크로와 같은 단점을 가진다. 여러 번 호출되면 프로그램 내에 동일한 코드가 여러 번 삽입되어 바이너리 사이즈가 커지고 메모리 사용 측면에서 불리하다. 또한 디버깅할 때 inline 함수는 추적하기 어려울 수 있다.

### ⭕ 어떤 함수들이 inline화 될까?
inline 함수는 실행 시간이 짧고 빈번하게 호출되는 함수에 대하여 큰 효과가 있다.<br>
요즘 컴파일러들은 프로그래머가 inline을 명시해주든 아니든 최적화 과정에서 inline화를 하거나 거부한다.<br>
재귀함수((일부 컴파일 타임에 계산할 수 있는 경우는 제외)와 가상함수, 코드가 일정 수준 이상으로 긴 함수는 inline화되지 않는다.<br>

### ⭕ 그럼 inline 키워드를 안 쓰면 되는 건가?
컴파일러의 최적화 메커니즘(함수 크기, 호출 빈도, 캐시 효율 등)에 따라 inline화 되지만 개발자의 도메인 지식이나 설계 요구사항에 따라 inline화되어야 하는 상황이 존재한다. 또한 inline 키워드를 통해 개발자의 의도를 명시할 수 있고, 컴파일러에게 최적화 우선순위에 대한 힌트를 줄 수 있다.

### C의 inline vs C++의 inline
보통 함수는 헤더 파일에 선언만 하고 소스 파일에서 정의하는 방식으로 관리되지만, inline 함수는 보통 헤더 파일에서 정의까지 이루어지게 되므로, 이를 포함하는 모든 소스 파일에 해당 정의가 들어가게 됨<br>
=> 컴파일 과정에서는 문제가 없지만 링크 과정에서 함수의 여러 복사본이 생길 수 있음

#### C의 inline
- C에서는 컴파일러가 inline화하지 않을 경우를 대비해 별도의 실제 호출 가능한 함수 정의를 명시적으로 관리해야 함
- 함수를 헤더 파일에 정의할 때 static inline 또는 extern inline을 사용해야 함
- static inline을 사용하는 경우, 이 번역 단위(translation unit : 하나의 소스 파일과 그것에 포함된 헤더 파일을 포함하는 단위) 내에서만 사용하겠다는 의미<br>
   => 다중 정의에 따른 링크 오류를 피할 수 있으나, inline 확장이 안 될 경우에도 각 번역 단위마다 함수 정의가 존재
- extern inline을 사용하는 경우, 하나의 번역 단위에서만 정의를 제공하고 다른 번역 단위에서는 참조만 하도록 해야 함

#### C++의 inline
- C++에서도 동일한 번역 단위에서 중복 정의가 있으면 안 되지만, inline 함수에 대한 특수한 링크 규칙(ODR, One Definition Rule)에 의해 헤더 파일에 정의된 inline 함수는 예외적으로 허용됨<br>
   => 여러 번 정의되어도 링크 단계에서 하나의 정의로 통합 가능
- template이나 클래스 내부에 정의된 멤버 함수는 암시적으로 inline으로 취급됨<br>
   => 헤더 파일 내에 직접 정의하더라도 여러 곳에서 include 되었을 때 링커 오류가 발생하지 않음

예시 1)<br>
예를 들어, 아래와 같이 getX()를 호출하는 코드가 있다면,
```cpp
#include <iostream>
using namespace std;
 
class Point {
private:
    int x;
public:
    // 클래스 내부에 정의하면 자동으로 inline 후보가 됨
    int getX() const { return x; }
};
 
int main(void) {
    Point p;
    int value = p.getX();
    cout << value << endl;
}
```
getX() 함수의 본문인 return x; 가 직접 그 위치에 삽입되어 호출 오버헤드가 감소함.

예시 2)<br>
template 함수는 헤더 파일에 정의되는 경우가 많은데, inline으로 처리하면 여러 번 정의되어도 링크 오류 없이 관리됨.
```cpp
template<typename T>
inline T maxValue(T a, T b) {
    return (a > b) ? a : b;
}
```

또한 maxValue 함수가 inline화되면 실제 호출 시에 조건 연산자 코드가 호출 위치로 삽입되므로 호출 오버헤드가 감소함.<br>
따라서 아래와 같은 변환이 일어남.
```cpp
int m = maxValue(3, 5);     // before
int m = (3 > 5) ? 3 : 5;    // after
```