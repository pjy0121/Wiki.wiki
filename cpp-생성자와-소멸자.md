#### 1. 생성자와 소멸자
클래스 객체가 생성/소멸될 때 자동으로 호출되는 함수. 반환 형식이 없으며, 함수 이름이 클래스 이름과 동일<br>
생성자와 소멸자가 없는 클래스는 없으며, <u>생성자는 다중 정의 가능, 소멸자는 불가함</u>

#### 2. 프로그램에서 가장 먼저 호출되는 함수는 main함수다??
C 프로그램에서 가장 먼저 호출되는 함수는 main 함수이지만, C++에서는 전역변수로 만들어진 객체의 생성자가 main 함수 이전에 호출됨

```cpp
class Pokemon
{
public:
    string name;

    // 생성자
    Pokemon(string _name)
        : name(_name)
    { cout << name << "생성" << endl; }

    // 소멸자
    // 객체는 선언된 블록 범위가 끝난 뒤 소멸
    ~Pokemon()
    { cout << name << "소멸" << endl; }

    // 복사 생성자
    Pokemon(const Pokemon& p)
    {
        name = p.name + " clone";
        cout << name << "복사" << endl;
    }
};

Pokemon p1("피카츄");
Pokemon p2("라이츄");	// 전역변수가 저장되는 Data 영역에서도 늦게 생성된 애가 먼저 없어지나 봄

int main(void)
{
    cout << "\n--- main 함수 시작 ---\n" << endl;
	
    Pokemon p3("파이리");
    Pokemon p4(p3);
    Pokemon p5("꼬부기");	// 지역변수는 stack에 쌓이므로 늦게 생성된 애가 먼저 없어짐

    Pokemon *p6 = new Pokemon("버터풀");    // 동적할당된 메모리는 main이 끝나도 자동으로 없어지지 않는다
    Pokemon *p7 = new Pokemon("야도란");
    delete p7;

    /* 인스턴스들의 소멸자가 main 함수 이후에 호출됨 */
    cout << "\n--- main 함수 종료 ---\n" << endl;
    return 0;
}
```
실행 결과를 보면, main 함수 이전에 전역으로 생성한 객체의 생성자가 먼저 호출되고, main 함수가 끝난 다음 이 객체의 소멸자가 호출된다.
main 함수 안에서 생성한 객체(지역변수)들은 main 함수가 종료된 후 소멸되는 것 같아 보이지만 실제로는 main 함수의 종료와 함께 소멸된다.<br>

각 객체들의 소멸 순서를 살펴보면, 변수들이 스택에 들어가기 때문에 생성 순서의 역순으로 해제된다. 정확히는 모르겠으나, 전역변수도 이와 같은 순서로 해제되는 걸로 봐선 Data 영역도 비슷한 방식으로 동작하는 것 같다.
동적할당 후 해제해주지 않은 버터풀 객체는 프로그램 종료 시점에도 해제되지 않으니 메모리 누수가 발생한다.

> **실행결과**<br><br>
피카츄생성<br>
라이츄생성<br><br>
--- main 함수 시작 ---<br><br>
파이리생성<br>
파이리 clone복사<br>
꼬부기생성<br>
버터풀생성<br>
야도란생성<br>
야도란소멸<br><br>
--- main 함수 종료 ---<br><br>
꼬부기소멸<br>
파이리 clone소멸<br>
파이리소멸<br>
라이츄소멸<br>
피카츄소멸

#### 3. 상속 시 생성자와 소멸자
기반 클래스의 default 생성자가 없으면 자식 클래스 생성자 선언 시 컴파일 에러가 나므로 직접 기반 클래스의 생성자를 호출해줘야 함
```cpp
class Derived : public Base
{
public:
    // 컴파일러가 Derived() : Base() 로 변경 => 만약 Base()가 없으면 컴파일 에러
    Derived() { std::cout << "Derived()" << std::endl; }
	
    // 컴파일러가 Derived(int a) : Base() 로 변경
    Derived(int a) { std::cout << "Derived(int)" << std::endl; }

    // 기반 클래스의 생성자 직접 호출
    Derived(double a) : Base(a) { std::cout << "Derived(double)" << std::endl; }

    ~Derived() 
    { 
        std::cout << "~Derived()" << std::endl;
        // 컴파일러가 끝에 Base::~Base() 를 추가해줌
    }
};
```
