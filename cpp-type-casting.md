단순히 괄호를 사용하는 C에서와 다르게 C++에서의 형변환은 연산자를 통해 어떤 목적의 변환인지를 명확하게 드러냄.
따라서 소스코드의 가독성이 향상되고 코드 리뷰에 용이함.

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
    double* doublePtr = new double(10.1234);
    int integer = static_cast<int>(*doublePtr);        // OK
    cout << integer << endl;                           // [출력] 10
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

class Bird : public Base {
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

class Bird : public Base {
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

오리지널 버전
```cpp
class Animal {
public:
    virtual void makeSound() { std::cout << "Some generic animal sound\n"; }
};

class Dog : public Animal {
public:
    void makeSound() override { std::cout << "Woof!\n"; }
    void wagTail() { std::cout << "Dog is wagging its tail\n"; }
};

class Cat : public Animal {
public:
    void makeSound() override { std::cout << "Meow!\n"; }
    void purr() { std::cout << "Cat is purring\n"; }
};

void petAnimal(Animal* animal) {
    animal->makeSound();
    
    // 나쁜 예: 타입 체크 및 다운캐스팅
    if (Dog* dog = dynamic_cast<Dog*>(animal)) {
        dog->wagTail();
    } else if (Cat* cat = dynamic_cast<Cat*>(animal)) {
        cat->purr();
    }
}
```

이 예시의 문제점:
dynamic_cast를 사용한 타입 체크는 런타임 비용이 높습니다.
새로운 동물 클래스가 추가될 때마다 petAnimal 함수를 수정해야 합니다.
객체의 구체적인 타입에 의존하여 동작이 결정되므로, 다형성의 이점을 활용하지 못합니다.

개선된 버전
```cpp
class Animal {
public:
    virtual void makeSound() = 0;
    virtual void performSpecialAction() = 0;
    virtual ~Animal() = default;
};

class Dog : public Animal {
public:
    void makeSound() override { std::cout << "Woof!\n"; }
    void performSpecialAction() override { std::cout << "Dog is wagging its tail\n"; }
};

class Cat : public Animal {
public:
    void makeSound() override { std::cout << "Meow!\n"; }
    void performSpecialAction() override { std::cout << "Cat is purring\n"; }
};

void petAnimal(Animal* animal) {
    animal->makeSound();
    animal->performSpecialAction();
}
```

다형성을 활용하여 타입 체크나 다운캐스팅 없이 동작합니다.
새로운 동물 클래스를 추가해도 petAnimal 함수를 수정할 필요가 없습니다.
코드가 더 간결하고 이해하기 쉬워졌습니다.
각 동물 클래스는 자신의 특별한 행동을 스스로 정의합니다.


일반적으로 dynamic_cast를 피하는 방향으로 설계하는 것이 좋습니다. dynamic_cast의 사용은 종종 설계상의 문제를 나타내는 신호가 될 수 있습니다. 

dynamic_cast가 필요할 수 있는 경우
레거시 코드 통합:
기존의 레거시 시스템과 통합해야 할 때 dynamic_cast가 필요할 수 있습니다.
다중 상속:
복잡한 다중 상속 구조에서 안전한 타입 변환이 필요할 때 사용될 수 있습니다.
플러그인 시스템:
런타임에 동적으로 로드되는 플러그인 시스템에서 타입 확인이 필요할 때 사용될 수 있습니다.
특정 디자인 패턴:
일부 디자인 패턴(예: 방문자 패턴의 일부 구현)에서는 dynamic_cast가 유용할 수 있습니다.
결론적으로, dynamic_cast를 피하고 더 나은 객체 지향 설계 원칙을 적용하는 것이 좋습니다. 하지만 완전히 피할 수 없는 상황도 있으므로, 그런 경우에는 신중하게 사용해야 합니다. 항상 더 나은 설계 대안을 먼저 고려하고, dynamic_cast는 마지막 수단으로 사용하는 것이 바람직합니다.

