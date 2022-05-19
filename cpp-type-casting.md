TODO

static_cast : 실제 객체가 해당 타입이 아니라도 항상 성공하므로 위험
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