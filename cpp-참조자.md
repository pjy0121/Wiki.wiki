### 참조자
: 참조자는 별명을 붙이는 것과 같다.<br>
이미 있는 객체를 복사해서 사용하는 것이 아니라 이미 있는 객체를 가리키는 또 다른 포인터를 만드는 것이다.<br>
참조자의 값을 변경하면 원본의 값이 변경되며, 원본의 값을 변경해도 참조자의 값이 변경된다.


**1. 참조자 = 변절하지 않는 포인터**<br>
: 포인터와의 다른 점은 다른 대상을 참조하도록 변경되지 않는다는 것이다.
참조자는 반드시 유효한 객체를 가리키기 때문에 초기화되지 않은 참조는 만들 수 없다.
```cpp
int& ref1 = 3;    // OK
int& ref2;        // 컴파일 에러
```

**2.참조자와 성능**<br>
: 덩치 큰 자료는 참조자(주소)를 전달하는 것이 효율적이다.

### r-value 참조
[TODO]

### Value vs Pointer vs Reference
#### (1) Call by Value
- 객체가 함수 내로 전달될 때 복사된다. 이 때 복사 생성자가 호출되어 비용이 발생한다.
- 함수 내부에서 해당 객체를 변경하더라도 원본에 영향이 없다.

ex)
```cpp
#include <iostream>
using namespace std;

class Pokemon {
public:
    string name;
    int level;

    Pokemon(string _name, int _level) : name(_name), level(_level) {}

    void print() {
        cout << name << ", " << level << endl;
    }
};

void evolve(Pokemon p) {    // 복사 생성자가 호출됨
    p.name = "Pikachu";
    p.level = 2;
}

int main() {
    Pokemon p("Pichu", 1);
    evolve(p);
    p.print();
}
```
> [출력]<br>
   Pichu, 1

#### (2) Call by Pointer
- 복사가 발생하지 않아 성능이 좋고, 원본 객체를 직접 수정할 수 있다.
- const 포인터 인자는 함수 내에서 수정할 수 없다.
- nullptr가 전달될 가능성이 있다.

ex)
```cpp
void evolve(Pokemon* p) {
    if(p) {    // nullptr 체크 필요
        p->name = "Pikachu";
        p->level = 2;
    }
}

void printMatrix(Pokemon (*matrix)[2][2]) {    // 내부에서 멤버 함수를 호출하므로 const로 선언 불가
    for (int i = 0; i < 2; i++) {
        for (int j = 0; j < 2; j++)
            (*matrix)[i][j]->print();
    }
}

void printNumber(const int* n) {
    cout << *n << endl;
}

int main() {
    Pokemon p("Pichu", 1);
    Pokemon matrix[2][2] = { {p, p},
                             {p, p} };
    
    evolve(&p);
    p.print();
    printMatrix(&matrix);

    printNumber(&42);    // 리터럴의 주소는 구할 수 없으므로 컴파일 에러
}
```
> [출력]<br>
   Pikachu, 2<br>
   Pichu, 1<br>
   Pichu, 1<br>
   Pichu, 1<br>
   Pichu, 1

#### (2) Call by Reference
- 복사가 발생하지 않아 성능이 좋고, 원본 객체를 직접 수정할 수 있다.
- 참조자는 반드시 유효한 객체를 가리키기 때문에 nullptr이 전달될 가능성이 없다.
- const 참조 인자는 함수 내에서 수정할 수 없다.
- const 참조는 예외적으로 임시 객체를 인자로 넘길 수 있다. 컴파일러가 해당 함수가 인자로 넘긴 임시 객체를 참조하는 동안 임시 객체의 수명을 연장해준다.

ex)
```cpp
void evolve(Pokemon& p) {
    p.name = "Pikachu";
    p.level = 2;
}

void printMatrix(Pokemon (&matrix)[2][2]) {    // 내부에서 멤버 함수를 호출하므로 const로 선언 불가
    for (int i = 0; i < 2; i++) {
        for (int j = 0; j < 2; j++)
            matrix[i][j].print();
    }
}

void printNumber(const int& n) {
    cout << n << endl;
}

int main() {
    Pokemon p("Pichu", 1);
    Pokemon matrix[2][2] = { {p, p},
                             {p, p} };
    
    evolve(p);    // 객체를 그대로 넘긴다
    p.print();
    printMatrix(matrix);

    // 임시 객체를 넘기면 함수가 끝날 때까지 객체가 유지된다
    printNumber(42);
}
```

> [출력]<br>
   Pikachu, 2<br>
   Pichu, 1<br>
   Pichu, 1<br>
   Pichu, 1<br>
   Pichu, 1<br>
   42

#### (4) Return by Value
- 값이 복사되어 반환되므로 함수 내부의 지역변수도 반환할 수 있다. 이 때 복사 생성자가 호출되어 비용이 발생한다.

```cpp
Pokemon getPokemon() {
    Pokemon p("Pichu", 1);
    return p;   // 복사 생성자가 호출됨
}

int main() {
    Pokemon p1("Pichu", 1);
    Pokemon p2 = getPokemon();
    return 0;
}
```
위 예제에서 단순히 지역변수 p1에 대해서는 생성자만 호출된다. 하지만 p2에 대해서는 getPokemon() 함수 내부에서 생성자 1회, return할 때 복사 생성자 1회가 호출된다.<br>
따라서 함수 내에서 객체를 생성하여 return하는 것보다 그냥 지역변수를 만드는 것이 이득이다.<br>
Caller쪽에서 p1을 생성하고, p1의 참조나 포인터를 넘겨서 이후 처리를 하는 방식으로 설계하는 게 좋다.

#### (5) Return by Pointer
```cpp
Cell** getMatrix(int rows, int cols) {
    Cell** matrix = new Cell*[rows];
    for (int i = 0; i < rows; i++) {
        matrix[i] = new Cell[cols];
        for (int j = 0; j < cols; j++) {
            matrix[i][j] = Cell(i * cols + j + 1);
        }
    }
    return matrix;
}

int main() {
    int rows = 3, cols = 3;
    Cell** matrix = getMatrix(rows, cols);
    matrix[0][0].print(); // 1 출력

    // 메모리 해제
    for (int i = 0; i < rows; i++) {
        delete[] matrix[i];
    }
    delete[] matrix;
}
```

#### (6) Return by Reference
static 변수의 참조를 반환할 수 있음
```cpp
Cell (&getMatrix())[3][3] {
    static Cell matrix[3][3] = { {Cell(1), Cell(2), Cell(3)},
                                 {Cell(4), Cell(5), Cell(6)},
                                 {Cell(7), Cell(8), Cell(9)} };
    return matrix;
}

int main() {
    Cell (&matrix)[3][3] = getMatrix();
    matrix[0][0].print(); // 1 출력
}
```

```cpp
#include <iostream>

class Cell {
public:
    int value;
    Cell(int v = 0) : value(v) {}

    void print() const {
        std::cout << value << " ";
    }
};

// 템플릿을 사용하여 크기를 지정할 수 있도록 함
template <size_t ROWS, size_t COLS>
Cell (&getMatrix())[ROWS][COLS] {
    static Cell matrix[ROWS][COLS];  // 정적 배열 (크기 고정)
    
    // 값 초기화
    for (size_t i = 0; i < ROWS; i++) {
        for (size_t j = 0; j < COLS; j++) {
            matrix[i][j] = Cell(i * COLS + j + 1);
        }
    }
    
    return matrix;
}

int main() {
    constexpr size_t rows = 3, cols = 3;
    
    // 템플릿 인자로 크기 지정
    Cell (&matrix)[rows][cols] = getMatrix<rows, cols>();

    // 출력
    for (size_t i = 0; i < rows; i++) {
        for (size_t j = 0; j < cols; j++) {
            matrix[i][j].print();
        }
        std::cout << std::endl;
    }
}
```

```cpp
void printMatrix(Cell** matrix, int rows, int cols) {
    for (int i = 0; i < rows; i++) {
        for (int j = 0; j < cols; j++) {
            matrix[i][j].print();
        }
        std::cout << std::endl;
    }
}

int main() {
    int rows = 3, cols = 3;

    // 2차원 배열 동적 할당
    Cell** matrix = new Cell*[rows];
    for (int i = 0; i < rows; i++) {
        matrix[i] = new Cell[cols];
        for (int j = 0; j < cols; j++) {
            matrix[i][j] = Cell(i * cols + j + 1);
        }
    }

    printMatrix(matrix, rows, cols);

    // 메모리 해제
    for (int i = 0; i < rows; i++) {
        delete[] matrix[i];
    }
    delete[] matrix;

    return 0;
}void printMatrix(Cell** matrix, int rows, int cols) {
    for (int i = 0; i < rows; i++) {
        for (int j = 0; j < cols; j++) {
            matrix[i][j].print();
        }
        std::cout << std::endl;
    }
}

int main() {
    int rows = 3, cols = 3;

    // 2차원 배열 동적 할당
    Cell** matrix = new Cell*[rows];
    for (int i = 0; i < rows; i++) {
        matrix[i] = new Cell[cols];
        for (int j = 0; j < cols; j++) {
            matrix[i][j] = Cell(i * cols + j + 1);
        }
    }

    printMatrix(matrix, rows, cols);

    // 메모리 해제
    for (int i = 0; i < rows; i++) {
        delete[] matrix[i];
    }
    delete[] matrix;

    return 0;
}
```

