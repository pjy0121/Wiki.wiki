#### 1. 네임스페이스 사용의 이점<br>
규모가 큰 프로그램을 만들 때, 코드의 소속을 나눔으로써 체계화가 가능하고,<br>
여러 사람이 공동으로 프로그램을 만들 경우 변수 또는 함수의 이름이 겹치는 경우를 줄일 수 있다.

#### 2. 기본 네임스페이스<br>
전역변수나 전역함수도 기본(default) 네임스페이스에 속한다.

#### 3. 중첩 네임스페이스<br>
네임스페이스 안에 또 다른 네임스페이스가 들어갈 수 있다.<br>
또한, 중첩된 네임스페이스에서 상위 네임스페이스와 같은 변수 이름을 사용할 수 있다.

```C++
int number = 0;
namespace ns1
{
    int number = 1;

    namespace ns2
    {
        int number = 2;

        namespace ns3
        {
            int number = 3;
        }
    }
}

int main(void)
{
    cout << number << endl;
    cout << ns1::number << endl;
    cout << ns1::ns2::number << endl;
    cout << ns1::ns2::ns3::number << endl;
	
    return 0;
}
```