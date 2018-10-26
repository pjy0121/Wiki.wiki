동적할당을 할 경우 범위기반 for문을 사용할 수 없다.(연결리스트이기 때문)<br>

```C++
int *arr1 = new int[5];
arr1[0] = 0; arr1[1] = 1; arr1[2] = 2;

for (auto n : arr1)    // 에러
    cout << n << " ";
```

각 원소를 참조자로 받아오면 원소의 값을 변경할 경우 배열 내부의 값도 변하게 된다.

```C++
vector<int> arr2 = { 1, 2, 3, 4, 5 };

// 변수로 받아온 경우
for (auto n : arr2)
    n += 1;

// 배열 값 변경 안됨
for (auto n : arr2)
    cout << n << " ";
cout << endl;

// 참조자로 받아온 경우
for (auto &n : arr2)
    n += 1;

// 배열 값 변경 가능
for (auto n : arr2)
    cout << n << " ";
cout << endl;
```

> **실행결과**<br><br>
    1 2 3 4 5<br>
    2 3 4 5 6

내부적으로 보면, <u>변수로 받아온 경우 복사 생성자가 호출되지만 참조자로 받아온 경우 호출되지 않는다</u>.
```C++
class Pokemon
{
public:
    string name;
    Pokemon(string _name)
        : name(_name)
    { cout << _name << " 생성자" << endl; }

    ~Pokemon()
    { cout << name << " 소멸자" << endl; }

    Pokemon(const Pokemon& P)
    {
        this->name = P.name;
        cout << P.name << "복사" << endl;
    }
};

int main(void)
{
    vector<Pokemon> arr3 = { Pokemon("피카츄"), Pokemon("라이츄"), Pokemon("파이리") };

    cout << "\n--- 변수로 받아온 경우 ---" << endl;
    // 복사 생성자 호출 뒤 소멸
    for (auto n : arr3);
    cout << endl;

    cout << "\n--- 참조자로 받아온 경우 ---" << endl;
    // 객체를 복사하지 않음
    for (auto &n : arr3);
    cout << endl;

    return 0;
}
```

> **실행결과**<br><br>
    피카츄 생성자<br>
    라이츄 생성자<br>
    파이리 생성자<br>
    피카츄 복사<br>
    라이츄 복사<br>
    파이리 복사<br>
    파이리 소멸자<br>
    라이츄 소멸자<br>
    피카츄 소멸자<br><br>
    --- 변수로 받아온 경우 ---<br>
    피카츄 복사<br>
    피카츄 소멸자<br>
    라이츄 복사<br>
    라이츄 소멸자<br>
    파이리 복사<br>
    파이리 소멸자<br><br>
    --- 참조자로 받아온 경우 ---<br><br>
    피카츄 소멸자<br>
    라이츄 소멸자<br>
    파이리 소멸자<br>
