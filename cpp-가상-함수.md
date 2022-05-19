TODO

가상함수 override 시 오타 발생 혹은 parameter 착각 => error가 아니라 새로운 가상함수라고 인지한다.
이를 해결하기 위해 C++11부터 override 키워드 도입됨 => 반드시 쓰는 것을 권장.
override를 붙이면 virtual을 안 붙여도 재정의라는 것을 알기 때문에 가독성 측면에서 문제가 없음

```cpp
class Base
{
public:
    virtual void add(int a, int b) {}
    virtual void sub(int a, int b) {}
    virtual ~Base() {}
};

class Derived : public Base
{
public:
    void add(int a, int b) override final {}    // final을 붙이면 더 이상 재정의할 수 없음(이 클래스의 자식 클래스가 재정의 불가)
    void sub(int a, int b) override {}
    virtual ~Derived() {}
};

class Derived2 : public Derived
{
public:
    void add(int a, int b) override {}    // 재정의 불가
    void sub(int a, int b) override {}
};
```

추상 클래스 : 순수 가상 함수가 1개 이상 있는 클래스
=> 객체를 만들 수 없으며 자식 클래스에서 특정한 함수를 반드시 만들어야 한다고 지시
=> 객체는 만들 수 없지만 포인터는 만들 수 있음


인터페이스를 만들 때 struct를 사용하면 "public:" 를 안 적어도 됨. 이외엔 모든 게 같음.
C++에서 class는 기본 접근 제한자가 private, struct는 public인 것 말고는 차이 없음.

인터페이스 사용 시 약한 결합(loosely coupling) : 하나의 클래스가 다른 클래스 사용 시 규칙을 담은 인터페이스를 통해서 사용하는 것
이 됨. Effective C++의 격언 - 가상함수가 아닌 함수를 재정의하지 말라!