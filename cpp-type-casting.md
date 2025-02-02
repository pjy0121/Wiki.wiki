단순히 괄호를 사용하는 C에서와 다르게 C++에서의 형 변환은 연산자를 통해 어떤 목적의 변환인지를 명확하게 드러냄.
따라서 소스코드의 가독성이 향상되고 코드 리뷰에 용이함.

C-style 형 변환에서는 다음과 같은 의도하지 않았거나 위험한 형 변환이 가능함
- 상수성(const) 제거
C-style 형 변환으로는 기본적으로 const 객체에 대한 변경이 가능하기 때문에 객체의 무결성이 붕괴될 위험이 있음
- 상속 관계가 아닌 타입 간 포인터 변환
C-style 형 변환은 타입 검사 없이 단순히 강제로 변환을 시도하기 때문에, 연관 없는 타입 간 변환이 발생하면 런타임 에러나 메모리 접근 오류로 쉽게 이어질 수 있음
- C 스타일 캐스트는 단순히 메모리 상의 비트만 복사하는 방식(reinterpret_cast와 유사)으로 동작할 수 있어, 상속 관계에서 안전한 변환이 필요한 경우 static_cast나 dynamic_cast를 사용하지 않고 C 스타일 캐스트를 사용하면 잘못된 객체의 메서드를 호출하는 등 undefined behavior로 이어질 수 있음

static_cast : 실제 객체가 해당 타입이 아니더라도 항상 성공하므로 위험
compile-time에 처리하기 때문에 overhead가 없음. 해당 객체가 확실하다면 static을 쓰는 것이 바람직함
dynamic_cast : 실제 객체가 해당 타입일 때만 성공. 아니면 0(nullptr) 반환
=> run-time에 처리하므로 overhead 큼
=> 사용을 위해서는 가상함수가 하나 이상 있어야 함(type 조사 시 가상함수 테이블을 쓰기 때문)
=> 가상함수 테이블에 자식의 type에 대한 정보를 넣어 놓음

- 참고 예제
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