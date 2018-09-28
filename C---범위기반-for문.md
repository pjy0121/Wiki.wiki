동적할당을 할 경우 범위기반 for문을 사용할 수 없다.(연결리스트이기 때문)<br>
```C++
int *arr = new int[5]
```

각 원소를 참조자로 받아오면 원소의 값을 변경할 경우 배열 내부의 값도 변하게 된다.

 클래스로 해보기!
```C++
vector<int> arr = {1, 2, 3, 4, 5};

// 변수로 받아온 경우
for(auto n : arr)
    cout << n << ' ';
cout << endl;

// 참조자로 받아온 경우
for(auto &n : arr)
    cout << n << ' ';
cout << endl;
```

> 실행결과<br><br>
    1 2 3 4 5<br>
    1 2 3 4 5
