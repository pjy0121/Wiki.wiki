#### 1. 클래스 밖에서도 오버로딩이 가능할까?<br>
클래스 안에서나, 네임스페이스 안에서나, 전역적으로나(기본 네임스페이스가 존재하기 때문)<br>
메소드 혹은 함수의 오버로딩이 가능하다.

```C++
int add(int x)
{ return x; }

namespace myspace
{
    int add(int x)
    { return x + 1; }

    int add(int x, int y)
    { return x + y; }

    int add(const vector<int>& x)
    {
        int sum = 0;
        for (int i = 0; i < x.size(); i++)
            sum += x[i];
        return sum;
    }
}

int main(void)
{
    vector<int> operands = { 1, 2, 3, 4, 5 };

    cout << add(operands[0]) << endl;	// 1+0

    cout << myspace::add(operands[0]) << endl;	// 1+1
    cout << myspace::add(operands[0], operands[1]) << endl;	// 1+2
    cout << myspace::add(operands) << endl;	// 1+2+3+4+5

    return 0;
}
```

> **실행결과**<br><br>
    1<br>
    2<br>
    3<br>
    15<br>


#### 2. 연산자 overloading