디폴트 매개변수와 overloading을 조합하여 사용할 경우 모호성 문제가 발생할 수 있다.<br>
모호성이 생기는 경우는 크게 다음 세 가지를 들 수 있다.

```
1) 디폴트 매개변수와 Overloading이 조합되었을 경우
2) using namespace로 인해 namespace 안의 멤버와 전역 변수 or 함수를 구분지을 수 없는 경우
3) using namespace로 인해 namespace를 구분지을 수 없는 경우
```

```C++
int add(int x)
{ return x + 1; }

int add(int x, int y = 10)
{ return x + y; }

int sub(int x)
{ return x - 1; }

namespace ns1
{
    int sub(int x)
    { return x - 1; }

    int mul(int x)
    { return x * 2; }
}

namespace ns2
{
	int mul(int x)
	{ return x * 3; }
}

int main(void)
{
    // 1) 디폴트 매개변수와 Overloading이 조합되었을 경우
    int add1 = add(1);	// 에러
    int sub1 = sub(1);

    // 2) using namespace로 인해 namespace 안의 멤버와 전역 변수 or 함수를 구분지을 수 없는 경우
    using namespace ns1;
    int sub2 = sub(1);	// 에러
    int mul1 = mul(1);

    // 3) using namespace로 인해 namespace를 구분지을 수 없는 경우 
    using namespace ns2;
    int mul2 = mul(1);	// 에러
}
```