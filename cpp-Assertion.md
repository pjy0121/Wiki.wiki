* [Assertion](#assertion)
   * [assert 매크로](#assert-매크로)
   * [static_assert 키워드](#static_assert-키워드)

* ⭕ Issues
   * [assert vs static_assert](#-assert-vs-static_assert)

## Assertion
: 프로그래머의 실수를 방지하기 위해 특정 시점에 특정 조건을 만족해야 한다고 가정하는 것. 조건을 만족하지 않을 경우 프로그램이 중단됨.<br>
보통 프로그램 로직 상 일어나서는 안 되는 조건을 걸어 놓고, assertion이 발생하면 디버깅하는 용도로 사용함

### assert 매크로
```cpp
#include <cassert>

assert(expression);
```
런타임에 평가 가능한 모든 표현식을 사용할 수 있음(컴파일 타임에 평가할 수 있는 표현식을 assert에 넣어도 컴파일러가 static_assert를 하지 않음).
debug 모드에서만 동작하며 release 모드에는 비활성화 됨. 런타임에 검사하기 때문에 발견이 느림, debugging 시 약간의 성능 저하가 있음

예시)
```cpp
#include <iostream>
#include <cassert>
using namespace std;

int main() {
    int n = 3;
    assert(n != NULL);

    return 0;
}
```

### static_assert 키워드
```cpp
static_assert(constant-expression, error-message);
```
컴파일 타임에 평가 가능한 상수 표현식만 사용 가능하며 위반 시 컴파일 에러가 남.<br>
런타임 오버헤드가 없고 빠르게 문제를 발견할 수 있음.<br>
static_assert를 통해 정적/동적 바인딩을 구분할 수 있으므로 확인용으로도 사용 가능.<br>
assert와 달리 에러 메시지를 지정할 수 있음

예시)
```cpp
#include <iostream>
#include <cassert>
using namespace std;

constexpr int MaxStructSize = 64;
class Animal {
    int age;
};

int main() {
    static_assert(sizeof(Animal) <= MaxStructSize, "Struct size must be smaller than 64B");    // 구조체나 객체의 크기 검증
    static_assert(sizeof(void*) == 8, "64-bit platform required");    // 실행 플랫폼 검증

    return 0;
}
```

constexpr 함수와 template 함수에서는 함수의 매개변수 제약 가능
```cpp
template<int n>
constexpr int factorial() {
    static_assert(n >= 0, "Factorial is only defined for non-negative integers");
    
    if constexpr (n == 0 || n == 1) {
        return 1;
    } else {
        return n * factorial<n - 1>();
    }
}

template<class T>
void swap(T& a, T& b) noexcept
{
    static_assert(std::is_copy_constructible_v<T>,
                  "Swap requires copying");
    static_assert(std::is_nothrow_copy_constructible_v<T> &&
                  std::is_nothrow_copy_assignable_v<T>,
                  "Swap requires nothrow copy/assign");
    auto c = b;
    b = a;
    a = c;
}
```

**참고) noexcept 연산자**<br>
: 특정 함수 내에서 exception이 발생하지 않는다는 것을 알려주는 역할을 함

- 사용 시 장점
  - 컴파일러가 예외 처리 관련 코드를 생성하지 않아 성능 향상 가능
  - 함수가 예외를 던지지 않음을 명확히 표현할 수 있음

- 사용 시 주의사항
  - noexcept 함수에서 예외가 발생하면 std::terminate()가 호출되어 프로그램이 즉시 종료됨
  - 간접적인 예외(내부에서 호출하는 다른 함수들에서 발생하는 예외)가 없어야 함

- 주요 사용 사례
  - 이동 생성자와 이동 대입 연산자
  - swap 함수
  - 소멸자 (기본적으로 noexcept)
  - 예외를 절대 던지지 않는 함수


### ⭕ assert vs static_assert

