* [Type Casting](#type-casting)
   * [static_cast](#static_cast)
   * [dynamic_cast](#dynamic_cast)
   * [reinterpret_cast](#reinterpret_cast)
   * [const_cast](#const_cast)

* ⭕ Issues
   * [C-style 형변환 vs C++ style 형변환](#-c-style-형변환-vs-c-style-형변환)

## Type Casting
: 객체의 자료형을 변환하는 것

### ⭕ C-style 형변환 vs C++ style 형변환
단순히 괄호를 사용하는 C에서와 다르게 C++에서의 형변환은 연산자를 통해 어떤 목적의 변환인지를 명확하게 드러냄<br>
=> 소스코드의 가독성 향상, 코드 리뷰에 용이

C-style 형 변환에서는 다음과 같은 의도하지 않았거나 위험한 형 변환이 가능함
- 상수성(const) 제거<br>
C-style 형변환으로는 기본적으로 const 객체에 대한 형변환이 가능하기 때문에 객체의 무결성이 붕괴될 위험이 있음
- 상속 관계가 아닌 타입 간 포인터 변환<br>
C-style 형변환은 타입 검사 없이 강제로 변환을 시도하기 때문에, 연관 없는 타입 간 변환이 발생하면 런타임 에러나 메모리 접근 오류로 이어질 수 있음
- C-style 형변환은 단순히 메모리 상의 비트만 복사하는 방식(reinterpret_cast와 유사)으로 동작하여 상속 관계에서 잘못된 객체의 메서드를 호출하는 등 undefined behavior로 이어질 수 있음

### static_cast
: 잘못된 형변환을 컴파일 단계에서 걸러줌
- 실제 객체가 해당 타입이 아니더라도 항상 성공하므로 위험하지만 해당 타입이 확실하다면 static을 쓰는 것이 바람직함
- 기본 자료형 간 변환, 열거형(enum)과 정수형 간 변환
- 상속 관계에서 주로 업캐스팅(derived -> base)에 사용
- void 포인터를 구체적인 타입 포인터로 변환

예시 1)
```cpp
#include <iostream>
using namespace std;

int main() {
    double* doublePtr = new double(1.2345);
    int integer = static_cast<int>(*doublePtr);        // OK
    cout << integer << endl;                           // [출력] 1
    int* integerPtr = static_cast<int*>(doublePtr);    // 컴파일 에러

    delete doublePtr;
    return 0;
}
```

예시 2)
```cpp
#include <iostream>
using namespace std;

class Animal {
public:
    virtual ~Animal() {}
};

class Bird : public Animal {
public:
    void fly() { cout << "Bird::fly()\n"; }
};

int main() {
    Animal* a = new Animal();
    Animal* b = new Bird();

    // 안전한 다운캐스팅
    Bird* owl = static_cast<Bird*>(a);
    owl->fly();    // [출력] Bird::fly()

    // 위험한 다운캐스팅
    Bird* crow = static_cast<Bird*>(b);
    crow->fly();    // undefined behavior

    delete a;
    delete b;
    return 0;
}
```

### dynamic_cast
: 런타임에 실제 객체 타입을 확인하여 올바르지 않은 변환인 경우 nullptr(포인터 변환)를 반환하거나 std::bad_cast 예외(참조 변환)를 발생시킴
- 상속 관계에서 다운캐스팅(base -> derived)을 안전하게 수행
- base 클래스에 하나 이상의 가상 함수가 있어야 함. 없으면 컴파일 에러 (type 조사 시 가상함수 테이블을 쓰기 때문)

예시)
```cpp
#include <iostream>
using namespace std;

class Animal {
public:
    virtual ~Animal() {}
};

class Bird : public Animal {
public:
    void fly() { cout << "Bird::fly()\n"; }
};

int main() {
    Animal* a = new Bird;
    Derived* owl = dynamic_cast<Derived*>(a);
    if (owl)
        owl->fly();
    else
        cout << "다운캐스팅 실패" << endl;

    delete a;
    return 0;
}
```

예시)
```cpp
#include <iostream>

// upcasting3-1.cpp
class Animal
{
public:
	virtual ~Animal() {}
	int age;
};
class Cat : public Animal
{
};
class Dog : public Animal
{
public:
	int color;
};

void NewYear(Animal* p)
{
	++(p->age);

	/* 이 방식은 나쁜 Design임 => 웬만하면 dynamic_cast는 쓰지 마라!!
	Dog* pDog = dynamic_cast<Dog*>(p);
	std::cout << pDog << std::endl;

	if (pDog != nullptr)
		pDog->color = 10;
	*/
}

void NewYear(Dog* p)
{
	NewYear(static_cast<Animal*>(p));	// NewYear(p) 라고 해버리면 이 함수에 대한 재귀호출이 됨. casting 필요
	p->color = 10;
}
```

일반적으로 dynamic_cast를 피하는 방향으로 설계하는 것이 좋음. dynamic_cast의 사용은 종종 설계상의 문제를 나타내는 신호가 될 수 있음.<br>
하지만 여전히 안전한 타입 변환이 필요한 경우에는 사용 고려
- 복잡한 다중 상속 구조인 경우
- 일부 디자인 패턴 구현
- 외부에서 객체를 받아오는 경우

```cpp
#include <iostream>
using namespace std;

class Animal {
public:
    virtual void cry() { std::cout << "cry!\n"; }
};

class Bird : public Animal {
public:
    void cry() override { std::cout << "kkakaka!\n"; }
    void fly() { cout << "fly!"; }
};

class Fish : public Animal {
public:
    void cry() override { std::cout << "fifi!\n"; }
    void swim() { cout << "swim!\n"; }
};

void run(Animal* animal) {
    animal->cry();

    if (Bird* bird = dynamic_cast<Bird*>(animal))
        bird->fly();
    else if (Fish* fish = dynamic_cast<Fish*>(animal))
        fish->swim();
}
```

위 예시의 문제점
- 런타임 오버헤드가 큼
- 새로운 동물 클래스가 추가될 때마다 함수 수정 필요

개선된 예시)
```cpp
void run(Animal* animal) {
    animal->cry();
}

void run(Bird* bird) {
    bird->cry();
    run(static_cast<Animal*>(bird));    // run(bird)를 하면 재귀 함수가 되어버리므로 형변환 필요
}
```

### reinterpret_cast
- 모든 형변환 연산자 중 가장 쎈놈
- 서로 관련 없는 포인터 타입 간의 변환, 포인터와 정수형 사이의 변환 (포인터가 아닌 서로 다른 자료형끼리는 불가)
- 메모리 내 데이터의 비트 패턴 그대로 새로운 타입으로 재해석하므로 타입 체계를 무시한 변환을 허용

예시)
```cpp
#include <iostream>
using namespace std;

int main() {
    // 포인터 간 변환(주소값 재해석)
    int num = 65;
    int* intPtr = &num;
    char* charPtr = reinterpret_cast<char*>(intPtr);
    cout << static_cast<int>(*charPtr) << endl;

    // 정수값을 포인터로 변환(위험)
    uintptr_t addr = 0x1234;
    int* dangerousPtr = reinterpret_cast<int*>(addr);

    return 0;
}
```

### const_cast
- 포인터나 참조에서 const(또는 volatile) 속성을 제거하거나 추가
- 함수가 수정 가능한 포인터를 요구하지만 호출 시점에 const 객체만 가지고 있을 때 사용
- 컴파일 타임에 처리되므로 런타임 오버헤드가 발생하지 않음
- 원본 데이터의 상수성은 변경되지 않으므로 이미 const로 선언된 객체의 값을 변경하려 하면 undefined behavior로 이어질 수 있음

예시 1)
```cpp
#include <iostream>
using namespace std;

void modifyValue(const int* ptr, int value) {
    cout << "before : " << *ptr << endl;

    // 상수성을 제거하여 수정
    int* nonConstPtr = const_cast<int*>(ptr);
    *nonConstPtr = value;
    cout << "after : " << *ptr << endl;
}

int main() {
    int a = 1;
    modifyValue(&a, 100);

    const int b = 2;
    modifyValue(&b, 200);    // const로 선언된 객체에 대한 수정 => undefined behavior

    return 0;
}
```

예시 2)
```cpp
#include <iostream>
using namespace std;

class Animal {
public:
    int age = 0;
    void setAge(int _age) { age = _age; }
    int getAge() const { return age; }
};

int main() {
    const Animal tiger;
    Animal* nonConstTiger = const_cast<Animal*>(&const);
    cout << nonConstTiger->getValue() << endl;    // [출력] 0

    nonConstTiger->setValue(42);    // const로 선언된 객체에 대한 수정 => undefined behavior
    cout << nonConstTiger->getValue() << endl;

    return 0;
}
```

예시 3)
```cpp
// const 추가
int x = 20;
const int* xp = const_cast<const int*>(&x);    // 읽기전용 포인터

// volatile 추가
int y = 40;
volatile int* yp = const_cast<volatile int*>(&y);
```