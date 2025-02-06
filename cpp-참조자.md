### 참조자
: 참조자는 별명을 붙이는 것과 같다.<br>
이미 있는 객체를 복사해서 사용하는 것이 아니라 이미 있는 객체를 가리키는 또 다른 포인터를 만드는 것이다.<br>
참조자의 값을 변경하면 원본의 값이 변경되며, 원본의 값을 변경해도 참조자의 값이 변경된다.

**1. 참조자 = 변절하지 않는 포인터**<br>
: 포인터와의 다른 점은 다른 대상을 참조하도록 변경되지 않는다는 것이다.

**2.참조자와 성능**<br>
: 덩치 큰 자료는 참조자(주소)를 전달하는 것이 효율적이다.

### r-value 참조
[TODO]

### Call by Value
함수가 객체를 복사하여 전달 받는 것.



(1) Return by Value


(2) Return by Pointer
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

(3) Return by Reference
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

