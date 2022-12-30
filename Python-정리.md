- c언어와 비교해 다른 점들을 위주로 기술하였음
- '#' 이후의 문장은 코드에 대한 주석
- '#' 이후의 " " 안에 있는 문장은 실제 출력되는 형태

***

## ◎ 목차
* [Part A. 기본적으로 알아야할 것](#part-a-기본적으로-알아야할-것)
   * [1. print 방식](#1-print-방식)
   * [2. 기본 methods or functions](#2-기본-methods-or-functions)
   * [3. 비교 연산자](#3-비교-연산자)
   * [4. 함수 정의](#4-함수-정의)
   * [5. 예외처리](#5-예외처리)
   * [6. Underscore의 의미](#6-underscore의-의미)

* [Part B. Data Structures](#part-b-data-structures)
   * [1. Lists](#1-lists)
   * [2. Sets](#2-sets)
   * [3. Dictionaries](#3-dictionaries)
   * [4. Tuples](#4-tuples)
   * [5. Comprehension](#5-comprehension)

* [Part C. Loop문](#part-c-loop문)

* [Part D. 자주쓰는 라이브러리와 함수들](#part-d-자주쓰는-라이브러리와-함수들)
   * [1. Lambda function](#1-lambda-function)
   * [2. split( ) 함수](#2-split--함수)
   * [3. input( ), raw_input( ) 함수](#3-input--raw_input--함수)

* [Part E. Numpy Library](#part-e-numpy-library)
   * [1. Arrays](#1-arrays)

* [Part F. 파일 입출력](#part-f-파일-입출력)

* [Part G. 객체지향 언어로서의 Python(1) - class와 instance](#part-g-객체지향-언어로서의-python1---class와-instance)
   * [1. 클래스 생성, 변수 선언](#1-클래스-생성-변수-선언)
   * [2. 메소드 선언](#2-메소드-선언)
   * [3. __ init__ 메소드 (생성자)](#3-__-init__-메소드-생성자)
   * [4. instance 생성](#4-instance-생성)
   * [5. 가변인자](#5-가변인자)

* [Part H. 객체지향 언어로서의 Python(2) - 상속, Method Overriding, 캡슐화, 다형성](#part-h-객체지향-언어로서의-python2---상속-method-overriding-캡슐화-다형성)

* [Part I. 객체지향 언어로서의 Python(3) - iterator와 generator](#part-i-객체지향-언어로서의-python3---iterator와-generator)
   * [1. iterable과 iterator](#1-iterable과-iterator)
   * [2. generator와 yield](#2-generator와-yield)
   * [3. generator를 사용하는 이유](#3-generator를-사용하는-이유)

* [머신러닝 / 딥러닝과 관련된 라이브러리](#-머신러닝--딥러닝과-관련된-라이브러리)

* [참고 사이트](#-참고-사이트)

***

## Part A. 기본적으로 알아야할 것
### 1. print 방식
```python
x = 5
print x, x*2  x**x   # "5 6 5^5" - 연속적으로 print 가능
print type(x)     # "<type 'int'>"

t = True
print not t     # "False"
print type(t)       # "<type 'bool'>" 

python = 'python' 
grammar = "grammar"       # 문자열은 ' ' 안에 들어가든 " " 안에 들어가든 무관
print type(python)     # "<type 'str'>"
print len(grammar)     # "6" - 문자열의 길이
print language + ' ' + grammar      # "python grammar" - 띄어쓰기는 이렇게
print '%d %s %s %s' % (1, language, "and", grammar)   # "1 python and grammar" - % 를 이용해 이런 방식도 가능
```

### 2. 기본 methods or functions
```python
print python.capitalize()      # p -> P
print python.upper()    # python -> PYTHON
print python.rjust(10)    # "     python" - c언어의 %10d와 비슷
print python.center(10)    # "  python  " - 가운데 정렬
print python.replace('th', 'x')    # "pyxon" - replace
print '       python     '.strip()   # "python" - 공백없애기
```
### 3. 비교 연산자
Python에서의 비교 연산자는 2개가 있다.
- == 연산자
: 객체의 값(value)을 비교

- is 연산자
: 객체의 주소(reference) 비교

결국 값이 같은 객체의 is연산은 False가 나온다.
```python
a = 31241
b = 31240+1
print a == b   # "True"
print a is b     # "False"

c = range(5)
d = range(5)
print c == d   # "True"
print c is d     # "False"

e = {1 : "cat", 2 : "lion"}
f = {1 : "cat", 2 : "lion"}
print e == f   # "True"
print e is f     # "False"
```

하지만 다음과 같은 경우도 발생한다.
```python
a = 6
b = 5+1
print a == b   # "True"
print a is b     # "True" 
```
자주 사용하는 1, 2, 3 같은 짧은 객체들은 상수처럼 일정한 주소를 참조하기 때문에 변수 a와 b는 같은 곳을 참조하게 되어 두 연산의 결과가 같아진다.

### 4. 함수 정의
: def 키워드로 사용자 정의 함수를 만들 수 있다. 
: def 키워드를 이용해 프로그램 내에서 같은 함수를 언제든 재정의할 수 있다.
: C언어와 다르게 입출력 datatype을 써줄 필요가 없다

**ex1) 나눗셈 함수**
```python
def divide(x, y):
      if y == 0:        # if문에 소괄호를 안치는 것에 유의, 뒤에 콜론 반드시 필요
            return 'NaN'
     else:
            return x/y

##################################
x = 15.0
print divide(x, 0)    # "NaN"
print divide(x, 4)    # "3.75"
```

**ex2) 대문자 변환 함수**
```python
def capitalizing(name, upper = False):      # upper가 True일 때만 대문자로 변환하고 싶음
      if upper:
            print 'HELLO, %s' % name.upper()
     else:
            print 'Hello, %s' % name

##################################
capitalizing('Bob')     # "Hello, Bob"
capitalizing('Paul', True)     # "HELLO, PAUL"
```

: 또한 Python에서의 함수 정의는 실행가능한 문장 중 하나라서 중첩이나 조건부 함수정의도 가능하다.
따라서 다음과 같은 함수정의가 가능하다.
```python
if divide(x, y) > 1:
    def sub():
        print "TT"
else:
    def sub():
        pass
```
※ 여기서 pass는 빈 모듈, 빈 클래스, 빈 메소드를 만들어야할 경우에 "아무것도 하지 않는다" 라는 의미로 써주는 것임

### 5. 예외처리
: 프로그램을 실행했는데 예외가 발생했다면, 그것이 어떤 에러인지를 사용자가 알 필요가 있다. 따라서 발생할 것이라 예상되는 예외를 직접 처리할 수가 있다. 시스템 상에서 에러 메시지가 나오지 않고 사용자가 입력해 준 에러사항이 출력된다.
기본 문법은 다음과 같다. ( )사이는 생략해도 되는 부분

```python
try:
    예외가 발생할 실행문
except 발생오류(as 오류 메세지 변수):
    (발생한 오류 출력문)
(else:
    예외가 발생하지 않을 경우 수행할 문장)
(finally:
    예외와 관계없이 무조건 수행할 문장)
```

```python
try:
    a = 10
    b = "5"
    for i in range(0, 4):
        print a / i    # ZeroDivisionError 가 나올 것임
    print a / b    # TypeError 가 나올 것임
except (ZeroDivisionError, TypeError) as e:    # 발생할 수 있는 다수의 에러 사항을 줄 수도 있다.
    print (e)
else:
    print "Proper Division"    # 예외가 없을 경우 출력
finally:
    print "End"    # 예외가 있든 없든 끝났다는 표시로 출력해줌

## 출력 ##
# integer division or modulo by zero    - ZeroDivisionError 사항
# End
```

ZeroDivisionError, TypeError, 등은 이미 Python 내부에 정해져있는 오류사항이다.
위에서 만약 range(1, 4)로 바꿔주면 TypeError만 나서 아래와 같은 결과가 출력될 것이다.

```python
## 출력 ##
# 10
# 5
# 3
# unsupported operand type(s) for /: 'int' and 'str'   - TypeError 사항
# End
```

※ 참고로 String 객체 b로 int형 객체 a를 나눠주기 위해서는 아래의 방법을 쓰면 되고
```python
print a / int(b)
```
이때의 결과값을 출력해보면 다음과 같다.
```python
## 출력 ##
# 10
# 5
# 3
# Proper Division    - else문 이후의 정상 출력
# End
```

### 6. Underscore의 의미
: Python에서 ' _ '는 단순히 단어 사이를 연결하는 것 이외에 많은 의미가 있다.

## 내용추가 예정

***

## Part B. Data Structures
Python에는 크게 아래 4가지 기본 자료구조가 있다.

Lists | Sets | Dictionaries | Tuples
----- | ----- | ----- | -----
[1, 2, 3, 4] | { 1, 2, 3, 4 } | { 'person' : 1, 'cat' : 2 } | (1, 2)
배열 | 집합 | 사전구조 | 순서쌍

### 1. Lists
: c언어의 배열과 동일한 개념.
크기를 지정하지 않아도 된다는 것이 큰 장점
```python
list = [1, 12, 23, 24, 45]
print list, list[3], list[-1]     # "[1, 12, 23, 34, 45] 34 45" - -1번 index는 마지막 index를 의미

list[2] = 'different type'    # 각 원소에 다른 데이터 타입을 대입할 수도 있음
list.append(56)    # 맨 뒤에 데이터 삽입
print list       # "[1, 12, 'different type', 34, 45, 56]
print list.pop()      # "56" 맨 뒤의 데이터를 쉽게 제거할 수 있음
```

※ range : 연속되는 정수의 list

range(start=0, stop, step=1) 를 이용해 아주 간단하게 일정 간격(step)의 list를 만들 수 있음

```python
nums = range(7)   # 7개 정수의 list 생성
print nums     # "[0, 1, 2, 3, 4, 5, 6]
print nums[2:5]    # "[2, 3, 4]" 일부만 볼 수도 있음(여기선 index 2~4)
print nums[ :-1]    # "[0, 1, 2, 3, 4, 5, 6]" 앞쪽을 비워두면 처음부터, 뒷쪽을 비워두면 끝까지

nums[3:5] = [10, 20, 30, 40]     # 한번에 여러 원소값을 변경할 수 있음
```

※ xrange : 수정 불가능한 iteration 타입
range와 똑같지만 생성되는 타입은 list가 아니라 xrange 타입이기 때문에 list에서 가능한 다양한 연산들(함수들) 사용 불가
=> range는 지정 범위가 넓을수록 메모리 할당량이 많아지지만, xrange는 지정힌 크기와 상관없이
 메모리 할당량이 일정하고 자신이 속한 데이터값을 한번에 메모리에 로딩하는 것이 아니라 해당 값에 접근할 때 하나씩 로딩
(generator의 yield와 동일한 방식)

```python
a = range(5)
for i in a:
    print i,
print type(a)
# 출력
# 0 1 2 3 4 <type 'list'>
```
```python
b = xrange(5)
for i in b:
    print i
print type(b)
# 출력
# 0 1 2 3 4 <type 'xrange'>
```

### 2. Sets
: 순서가 없는 list. 수학에서의 집합과 같은 개념.
집합에서처럼 중복되는 원소는 고려하지 않는다.

```python
language = {'C', 'C#', 'python', 'C++'}
print len(language)    # "4"
print 'Java' in language    # "False"
language.add('Java')   # 데이터 삽입 - list와는 다르게 랜덤한 위치에 들어감
language.remove('Java')    # 삭제

print language    # "set(['Python', 'C#', 'C', 'C++'])" - 순서대로 들어가지 않는다

set1 = {4, 3, 2, 1}      # 만약 이런식으로 set을 생성해도
print set1        # 출력결과는 1, 2, 3, 4 순으로 나온다
set1 = {4, 3, 2, 1, 4}      # 이렇게 생성을 하면
print set1     # 출력결과는 1, 2, 3, 4 만 나온다
```

### 3. Dictionaries
: 사전구조. hashing처럼 key를 이용해 value를 찾아낼 수 있음
사전에 존재하는지 아닌지를 확인하는 법도 아주 간단하다.

```python
d = {'Math' : 'easy', 'Englist' : 'boring', 'Korean' : 'funny'}     # A : B => d[A] == B
print type(d)     # "<type 'dict'>"
print d['Math']     # "easy"

d['Science'] = 'amazing'     # 새로운 원소 추가
del d['science']      # 삭제

print d.get('Math', 'Not exist')     # "easy"
print d.get('Science', 'Not exist')      # "Not exist" - 사전에 없음
print 'Math' in d    # "True"
print 'Science' in d    # "False"
```

### 4. Tuples
: (x, y) 형태의 순서쌍
```python
d = { (x, x+1) : x for x in range(10) }

t = (5, 6)
print type(t)    # "<type 'tuple'>"

print d[t]    # "5" - x에 해당하는 값 출력
print d[(1, 2)]    # "1" - d[(1, 3)] 을 출력하면 error
```

### 5. Comprehension
어떤 iterable의 각 원소들에 특정 조건으로 필터링한 list, set, dictionary를 쉽게 만들 수 있다.<br>
list comprehension : [element for element in iterable],<br>
set comprehension : {element for element in iterable},<br>
dict comprehension : {key:value for key, value in iterable}<br>

```python
list1 = [x ** 2 for x in range(1, 5)]
print(list1)    # "[1, 4, 9, 16]"

list2 = [(x, y) for x in range(1, 7) if x > 3 for y in range(1, 4) if x + y == 7]
print(list2)    # "{(4, 3), (5, 2), (6, 1)}"

# 위 comprehension을 block 형태로 풀어 쓴 형태
list3 = []
for x in range(1, 7):
    if x > 3:
        for y in range(1, 4):
            if x + y == 7:
                list3.append((x, y))
print(list3)    # "{(4, 3), (5, 2), (6, 1)}"
```

# matrix를 이용하여 matrix의 전치행렬(transpose) 구하기
# transpose : [[1, 5, 9], [2, 6, 10], [3, 7, 11], [4, 8, 12]]
matrix = [
    [1, 2, 3, 4],
    [5, 6, 7, 8],
    [9, 10, 11, 12]
]

[x for x in inner for inner in matrix]

***

## Part C. Loop문
: while문은 사실 상 C언어와 다를 것이 없으므로 생략하고 for문만 다룸

**기본 방식 1.**
```python
nums = range(5)    # nums : [0, 1, 2, 3, 4]
squares = []
for x in nums:
     squares.append(x ** 2)     # squares : [0, 1, 4, 9, 16]
```
**기본 방식 2.**
```python
squares = [x ** 2 for x in nums]
```
이렇게 쉽게 list를 초기화하는 방식을 List Comprehension 이라고 한다.

**활용**
:  뒤에 조건식을 넣을 수 있음(odd_squares). else문도 넣을 수 있지만 쓰지 않는 것이 좋다.
: enumerate() 함수로 index에대해 dictionary의 key값과 List, Set의  원소값에 접근할 수 있음
: iteritems() 메소드로 dictionary의 key, value에 접근할 수 있음

```python
odd_squares = [x ** 2 for x in nums if x % 2 != 0] 
print odd_squares     # "[1, 9]"

for idx, x in enumerate(squares):
     print '%d. %d' % (idx+1, x)     # "1. 0     2. 1     3. 4     4. 9     5. 16"

languages = {'C', 'C#', 'Python', 'Java'}
for idx, language in enumerate(languages):
     print idx+1, '.', x     # "1 . Python      2 . C#      3 . C       4 . Java"

d = { 'Math' : 'easy', 'English' : 'boring', 'Korean' : funny }
for idx, subject in enumerate(d)
     print '%d. %s' % (idx+1, subject)     # "1. Korean      2. Math        3. English"
for subject, characteristic in  d.iteritems() :
     print '%s is %s' % (subject, characteristic)    # "Korean is funny     Math is easy     English is boring"
```

***

## Part D. 자주쓰는 라이브러리와 함수들
: 자주 사용하는 함수들이나 class들을 모아 재사용하기 위해 하나의 클래스나 함수로 묶어놓은 것을
library 혹은 module이라고 한다.

### 1. Lambda function
: 축약함수. def을 통해 함수를 정의하지 않고 코드 한줄 안에서 일회용 함수를 만들어서 쓸 수 있도록
해주므로 함수를 parameter로 가지는 다른 함수의 인자로 사용하기에 좋다.
또한 Python에서는 map( ), filter( ), reduce( ) 등의 다양한 Lambda operators를 지원한다.

- Lambda 함수
```python
print (lambda x : x**x)(3)     # "27"
print (lambda x, y : x**y)(3, 4)     # "81" - 이렇듯 아주 간단하게 power함수를 만들 수 있다
```
- map( ) 함수 : input데이터를 동일함수에 반복적으로 적용시키고 각각의 결과를 반환
```python
# map(함수, iterable데이터 - list, string, tuple, 등)
L1 = list(map(lambda x: x**2, range(5)))    # list()를 안써줘도 List형태로 만들어지긴 함
print L, L[3]     # "[0, 1, 4, 9, 16]  9"
```
- filter( ) 함수 : input데이터를 동일함수에 반복적으로 적용시키고 output중에서 의미없는 데이터를
걸러내기 위한 함수. True인 것들만 반환
```python
# filter(함수, iterable데이터) 
L2 = tuple(filter(lambda x : x**2 % 2, range(5)))
print L2    # "(1, 3)" - 홀수인 것만 걸러서 tuple타입으로 만듬
```
- reduce( ) 함수 : input데이터를 함수에 적용시키고 그 결과를 다시 동일함수에 적용시키는 방식으로
모든 데이터들 간의 연산을 수행하는 함수
```python
from functools import reduce
```
※ 내장되어있는 라이브러리나 모듈을 불러오는 방법은 크게 두가지가 있다.
- import 라이브러리 : 전체 라이브러리를 차용
- from 라이브러리 import 변수/함수 : 라이브러리의 일부만 차용

```python
# reduce(함수, iterable데이터)
L3 = reduce(lambda x, y : x+y, L1)    # 위에서 썼던 L1 =  [0, 1, 4, 9, 16]
print L3    # "30"
# 첫번째로 x에 0, y에 1이 들어가서 0+1 수행, 그 결과인 1이 다시 x가 되고 다음 원소인 4가 y가 되는
# 식으로 반복. 즉, 0+1+4+9+16을 해서 총합이 구해짐
```
### 2. split( ) 함수
: C언어의 strtok( )와 동일한 개념으로 사용방법은 훨씬 간단하다. 문자열을 토큰단위로 분리하여
 return해준다. default는 공백(띄어쓰기)로 분리한다.
```python
intro = "Hi my name is Park"
print intro.split()    # "[ 'Hi', 'my', 'name', 'is', 'Park' ]"
```
위와 같이 list형태로 저장되기 때문에 다음과 같은 방식도 가능하다.
```python
pl = "C/C++/C#/Java/Python"
split_pl = language.split('/')
print split_pl[2: ]     # "[ 'C#', 'Java', 'Python' ]"
```

### 3. input( ), raw_input( ) 함수
: C언어의 scanf( ) 함수와 같이 사용자로부터 값(혹은 문자열)을 입력받을 수 있다.

```python
data = input()    # type "321"
print data    # print "321"
```

raw_input( ) 함수를 이용해 문자열을 입력받을 수 있고 split( ) 함수와 함께 사용해 list를 만들 수 있다.
주의할 점은 정수를 입력해도 문자열로 저장된다는 점이다.
```python
datas = raw_input().split()    # type "Hi~ 1000 - 100 = ?"
print datas    # "[ 'Hi~', '1000', '-', '100', '=', '?' ]"
print int(b[1]) - int(b[3])    # "900"  - 이런식으로 연산을 할 수 있음
```

***

## Part E. Numpy Library
: 다차원 배열을 매우 편리하게 사용할 수 있게 해준다.
### 1. Arrays
```python
import numpy as np

a = np.array( [[1, 2, 3, 4], [4, 5, 6, 7], [7, 8, 9, 10]])    # 처음과 끝에 대괄호를 붙이는 것에 유의
print type(a)     # "<type 'numpy.ndarray'>"
print a.dtype    # "int64" - 안에 들어간 datatype
print a.shape    # "(3, 4)" - shape는 tuple형식으로 나옴(3행 4열)
```

- **methods**

```python
b = np.zeros((2, 2))    # 값이 모두 0인 2행 2열 배열 생성
c = np.ones((3, 2))     # 값이 모두 1인 3행 2열 배열 생성
d = np.full((2, 3), 5)   # 값이 모두 5인 2행 3열 배열 생성
e = np.eye(3)            # nxn번째 원소는 1, 나머지는 0인 3행 3열 배열 생성
f = np.random.random((2, 3))    # 2행 3열의 random한 값이 들어간 배열 생성
```
- **slicing**
: 원래 배열의 일부분을 잘라 새로운 배열로 만들 수 있음
: 부분배열의 값을 변경하면 원래 배열의 해당 부분도 값이 변경됨

```python
original = np.array( [[1, 2, 3, 4], [5, ,6, 7, 8], [9, 10, 11, 12]] )
print original
# [[1   2   3   4]       여기서 내가 원하는 부분은 1행 1열 ~ 2행 2열
#  [5   6   7   8]        즉,     [[ 6    7]
#  [9  10  11  12]]                [10   11]]
sliced = original[1: , 1:3]

sliced[0, 1] = 33
print original[1, 2]     # "33" - 부분배열의 값 변경 시 원래 배열의 값도 변경됨

sliced2 = original[[0, 1, 2], [0, 0, 2]]
print sliced2, sliced2.shape        # "[1 5 11]" (3, ) - original배열의 [(0, 0), (0, 1), (2, 2)]
print np.array([[original[0, 0], original[1, 0], original[2, 2]])    # "[1 5 11]"
```

※ 주의해야할 것
(아래 두 문장은 같은 문장이다.)
```python
print original[[0, 1], [0, 3]]    # "[1 8]" - "[2 4]" 가 아닌 것에 유의!
print np.array([original[0, 0], original[1, 3]])    # "[1 8]"
```

- **Rank**
: 배열 차원의 숫자를 Numpy에선 Rank라고 함
: Rank의 숫자는 대괄호의 중복횟수

```python
# 위에서 처음에 선언했던 original 배열의 첫번째 줄(0행)
row1_1 = original[0,  :  ]    # Rank 1
print row1_1, row1_1.shape    # "[1 2 3 4] (4, ) - 크기 4인 1차원 배열
row1_2 = original[0:1,  :  ]  # Rank2
print row1_2, row1_2.shape    # "[[1 2 3 4]]" (1, 4) - 1행 4열

# original 배열의 첫번째 행(0열)
col1_1 = original[  : , 0]    # Rank 1
print col1_1   # "[ 1 5 9]"
print col1_1.shape   # "(3, )" - 크기 3인 1차원 배열
col1_2 = original[  : , 0:1]    # Rank2
print col1_2
# "[[1]
#   [5]
#   [9]]"
print col1_2.shape   # "(3, 1)" - 3행 1열
```
## 내용 추가 예정

***

## Part F. 파일 입출력
## 내용 추가 예정

***

## Part G. 객체지향 언어로서의 Python(1) - class와 instance
: Python은 객체지향언어이며 Java와 동일하게 각 객체(object)들의 공통적인 속성을 나타내는 class와 그의 하위 요소인 instance의 개념을 가지고 있다. 각각의 instance들을 생성하면 class내부에서 선언한 변수들을 갖고 메소드들을 사용할 수 있는 객체가 생성된다. 

class를 생성하는 방법은 그냥 class를 써주고 이름: 을 써주면 된다.
Java와 거의 동일하게 field에 해당하는 변수들을 만들어주고 각각에는 private, protected같은 권한도 동일하게 부여할 수 있다.(캡슐화 가능)
Python에서 주의해야할 점은 들여쓰기(띄어쓰기로 대체가능, 보통 4번의 띄어쓰기를 함)로 모든 내부내용을 관리하기 때문에 같은 class내에서는 같은 들여쓰기가 되어야한다는 점이다.
(이는 반복문이나 제어문에서도 마찬가지다.)

다른 언어에서는 이 들여쓰기를 하라는 표시(여기부터는 하위영역으로 간주한다는 표시)를 { } 내부로 표현을 하지만 Python에서는 : 으로 표시한다.

### 1. 클래스 생성, 변수 선언
```python
class Pokemon:
    name = "Pikachu"
    attribute = "Electricity"     # 아무것도 붙이지 않으면 public
    __level = 1     # __를 붙이면 private, _를 붙이면 protected
    __offense = 20
    __defense = 20
    __exp = 0
```
위와 같이 Pokemon이라는 클래스를 만들고 포켓몬이 기본적으로 가질 수 있는 속성들 - 이름, 속성, 레벨, 공격력, 방어력, 경험치 를 변수로 만들어놓았다. 
외부에서 맘대로 변화를 시키면 안되는 레벨, 공격력, 방어력, 경험치는 private권한으로 만들었다.

### 2. 메소드 선언
```python
    def __level_up(self):     # Java와 같이 self가 들어간다.
        print self.__level, "Level!!"
        self.__offense += 5   # Java와 다른 점은 여기에 this가 아니라 self를 사용한다는 점이다.
        self.__defense += 3
        self.status( )

    def status(self):
        print "<", self.name, ">"
        print "attribute =", self.attribute
        print "offense =", self.__offense
        print "defense =", self.__defense
```
level_up이라는 메소드를 만들었다. 이 메소드는 private하기 때문에 클래스 외부에서 호출할 수 없다.
한가지 불편한 점을 느꼈다면 private으로 선언해준 변수나 메소드는 사용할 때마다 __를 붙여 private이란 것을 알려줘야한다는 것이다.
레벨업을 하면 공격력, 방어력이 오르고 status( ) 메소드를 실행시킨 후에 몇 레벨인지를 출력한다.
status 메소드는 나머지 속성들을 출력시켜준다.

그런데, 모든 포켓몬의 이름이 처음에 변수에 초기화했던 "Pikachu"일 수는 없고 모든 포켓몬의 속성이 "Electricity"인 것도 아니다. 따라서 포켓몬마다 다른 값을 줘야한다.
그를 위해 '생성자'라는 것이 필요한데, Java에서는 클래스이름( )으로 생성자를 선언해줬지만 Python에서는 __ init__(self) 이라는 메소드로 대신한다. __ del__(self)라는 소멸자도 있다. 객체가 소멸될 때 자동으로 실행된다.
### 3. __ init__ 메소드 (생성자)
```python
    def __init__(self, name, attribute):     # 처음 parameter는 self, 그 뒤에 생성자에 필요한 속성들을 써줌
        self.attribute = attribute
        self.name = name
        print "Hello, I'm", name     # 첫 인사
    
    def feed(self):      # 밥을 주는 메소드
        print self.name, "yum yum"    # 누가 밥을 먹고 있다는 것을 출력해줌
        self.__exp += 50
        if(self.__exp >= 100):
            self.__level_up( )
            self.__exp -= 100
```
__init__이라는 메소드에 포켓몬의 속성과 이름을 받아서 초기값을 바꿔준 후 포켓몬 객체가 생성되었다는 표시로 첫 인사를 남기게 하였다.
그 다음 feed라는 메소드는 밥을 줘서 포켓몬을 성장시키는 메소드인데, 밥을 주면 경험치가 오르고 경험치가 100이 되면 레벨업을 하는 방식이다.

즉, exp가 100에 도달하면 feed( ) -> __level_up( ) -> status( ) 식으로 메소드가 호출된다.
이제 실제로 instance들을 만들어보자.
주의할 점은 같은 파일 안에서 객체를 생성한다면 class와 같은 들여쓰기를 해서는 안된다는 점이다.

### 4. instance 생성
```python
Pikachu = Pokemon("Pikachu", "Electricity")
Lizard = Pokemon("Lizard", "fire")
Pikachu.feed( )
Pikachu.feed( )

# 출력
# Hello. I'm Pikachu
# Hello. I'm Lizard
# Pikachu yum yum
# Pikachu yum yum
# < Pikachu >
# 2 Level!!
# attribute = Electrictity
# offense = 25
# defense = 23
```
위와 같은 식으로 Pikachu와 Lizard라는 포켓몬 두마리를 instance로 만들어 메소드들을 사용해보았다.
Python의 객체지향적인 부분에서 상당히 불편한 점은 메소드 오버로딩이 없어서 __ init__ 함수를 한번 밖에 정의하지 못한다는 것이다. 다만 매개변수의 개수가 정해져있지 않다면 튜플/리스트 형태로 저장되는 가변인수를 매개변수로 주는 방식을 사용한다.

그 방식으로 아까의 __ init__ 함수를 재정의해보면 다음과 같다.

### 5. 가변인자
```python
    def __init__(self, *args)
        self.attribute = args[1]
        self.name = args[0]
        print "Hello. I'm", args[0]
```
여기서 args는 tuple이나 list형태로 쓸 수 있다.

만약 생성자를 따로 만들어주지 않으면 다음과 같은 묵시적 생성자가 자동으로 만들어진다.
```python
def __init__(self):
    pass
```

***

## Part H. 객체지향 언어로서의 Python(2) - 상속, Method, Overriding, 캡슐화, 다형성
:  Java에서와 마찬가지로 Python에서는 상속이 가능하며 자식 class에서 메소드를 재정의(overriding)해서 사용할 수 있고, 캡슐화(set, get 메소드 사용)를 통하여 내부 정보를 변경하는 것을 방지한다. 또한 하나의 표현을 사용하여 여러개의 다른 개체들이 공통적으로 가진 특성을 정의하는 다형성을 가지고 있다.
예로, 아래 나오는 코드에선 독수리가 우는 것과 개가 짖는 것을 동일한 crying()메소드로 표현하였다.

Java와 다른 점이 있다면, Python에서는 이중상속을 지원한다. 즉, 두 부모에게 상속받는 것이 가능하다.
(이는 A-> B -> C의 상속이 아니라 A -> C, B -> C의 상속을 말하는 것이다.)

다음 코드는 내가 키우고 있는 3마리의 애완동물의 정보를 담고 있는 내용이다.
Googoo는 독수리, Happy와 Koko는 강아지인데, 그 중 Koko는 비글이다.
펫의 정보는 종, (성)이름, 울음소리, 성격, 스피드로 구성되어있다.

```python
class Animal:
    # 생성자
    def __init__(self, kind, name, cry):
        self.name = name
        self.cry = cry    # 울음소리
        self.__speed = 0
    # 메소드
    def crying(self):
        print self.cry
    def set_speed(self, speed):
        self.__speed = speed
    def get_speed(self):
        return self.__speed
# 이렇게 set, get 메소드를 통하여 캡슐화를 해서 다른 곳에서 직접 speed 값의 원본은 변경할 수 없으나 값을 설정하고 불러오는 것은 가능하다.

class Dog(Animal):     # 상속 - 클래스이름(상위 클래스이름):\
    def __init__(self, kind, name, cry, characteristic):
        Animal.__init__(self, kind, name, cry)
        self.characteristic = characteristic
    def crying(self):    # 메소드 오버라이딩(Method Overriding)
        print self.name, ":", self.cry
    def run(self):
        print "Go Go Go"

class Family:
    __first_name = "Park"
    def get_first_name(self):
        return self.__first_name

class Beagle(family, Dog):    # 이중상속
    def __init__(self, *args):
        Dog.__init__(self, *args)
    def run(self):
        print "Run Run Run"
    def info(self):
        print self.get_first_name(), self.name, self.cry, self.characteristic, self.get_speed()
```

위에서 정의한 클래스들의 상속관계는 다음과 같다.
[Animal] → [Dog] → [Beagle] ← [Family]

클래스들을 정의했으니 실제로 객체들을 만들어 사용해보도록 하겠다.

```python
pet1 = Animal("Eagle", "Googoo", "Kraaaa")
pet1.crying()    # "Kraaaa"

pet2 = Dog("Dog", "Happy", "WalWal", "mild")
pet2.crying()    # "Happy : WalWal" - Method Overriding
pet2.set_speed(5)
print pet2.get_speed()    # "50"
pet2.run()    # "Go Go Go"
```

Dog class의 instance인 pet2는 Animal로부터 상속을 받아 set_speed(), get_speed() 메소드를 사용할 수 있고 crying() 메소드를 Dog 클래스 내에서 재정의했기 때문에 pet1.crying()의 형태와는 다른 형태의 결과가 출력된다.

```python
pet3 = Beagle("Dog", "Koko", "mungmung", "wild")
print pet3.get_speed()    # "0"
pet3.set_speed(70)
pet3.info()    # "Park Koko mungmung wild 70"
pet3.run()    # "Run Run Run"
```

Beagle class의 instance인 pet3는 이중상속을 받았기 때문에 Dog클래스가 Animal클래스의 자식 클래스이기 때문에 Animal에 있는 속성들, Dog클래스에 있는 울음소리(cry), run() 메소드, 등에 Family클래스에 있는 성(first_name)에 대한 정보까지 모두 가지고 있다.
이 정보들을 info()메소드를 통하여 출력하였다.
run()메소드는 Beagle클래스 내에서 재정의했기 때문에 "Go Go Go"가 아닌 "Run Run Run"으로 출력된다.

***

## Part I. 객체지향 언어로서의 Python(3) - iterator와 generator
### 1. iterable과 iterator
- **iterable**
 : 구성원(member)을 하나씩 차례로 반환할 수 있는 객체
＊ 순서를 가진 객체(Sequence type object)
 : list, string, tuple

＊ 순서가 없는 객체(Non-Sequence type object)
 : dict,  file, __ iter__( ), __ getitem__( ) method로 정의한 객체

- **iterator**
 : 객체의 value set 전체를 통과하여 next( )메소드로 데이터의 순차적 호출이 가능한 객체. 마지막 데이터 이후 next( )를 실행할 경우 StopIteration exception 발생!
: 모든 iterator 객체는 iterable 객체지만 모든 iterable가 iterator인 것은 아니다. ex) list

```python
x = range(3)
print type(x)    # "<type 'list'>"
next(x)     # TypeError : list object is not an iterator 발생!!
```
즉, iterable 객체인 list로 next( )메소드를 호출하면 에러가 발생한다.
이를 해결하려면 list를 iterator로 바꿔줘야 한다.

```python
y = iter(x)
print type(y)    # "<type 'listiterator'>"
next(y)    # "0"
next(y)    # "1"
next(y)    # "2"
next(y)    # 에러발생, "StopIteration" 출력
```
=> iter( ) 내장함수를  이용하여 iterable을 iterator로 변환 가능
(iterable 객체가 iter( )에 인수로 전달되면 객체의 iterator(반복자) 반환)

### 2. generator와 yield
#### (1) generator
: iterator를 반환하는 함수(iterator 생성기). 반환된 iterator는 generator iterator라고 불린다.
#### (2) yield문
: generator를 멈추는(freeze) 구문. return과 같은 역할이지만 return이 함수를 끝내는 것이라면 yield는 함수를 멈추는 기능을 한다. generator 함수를 정의할 때만 사용된다. 즉, 함수 정의에서 yield문을 사용하면 generator 함수를 작성하는 것으로 볼 수 있다.

generator 함수가 실행 중 yield문을 만날 경우, 해당 함수는 종료되지 않고 그 상태로 유지되고 yield 문의 반환값을 next( )메소드를 호출한 쪽으로 전달한다. 따라서 로컬 변수 등의 함수 내의 데이터는 메모리에 그대로 값이 남아있다.

```python
def normal(N):    # 그냥 일반적인 함수
    for i in range(N):
        return i ** 2
```
이런 식으로 함수가 작성된다면 N에 어떤 수가 들어가서 호출이 된다고 해도 return 값은 0 하나 뿐일 것이다. 즉, for문을 통해 0부터 4까지의 i ** 2 값을 모두 출력하려면 코드를 아래와 같이 짜야한다.

```python
def normal(i):
    return i ** 2

for i in range(5):
    print normal(i)    # "0   1   4   9   16"
```

하지만 yield를 사용한다면(함수를 generator로 만든다면) 아래와 같이 짜면 된다.
```python
def generator(N):
    for i in range(N):
        yield i ** 2

for i in generator(5):
    print i    # "0   1   4   9   16"
```
즉 return은 함수 호출 한번에 단 한개의 값을 반환하지만, yield를 사용하면 함수 호출 한번에 해당 iterator 객체의 전체 원소를 반환할 수 있다.

그래서
```python
x = generator(5)
```
와 같이 변수에 저장해준다면 x는 0, 1, 4, 9, 16의 값을 가진 iterator가 되는 것이다.
따라서 next( )메소드를 쓸 수가 있다.

```python
print x is iter(x)    # "True"
print next(x)    # "0"
print next(x)    # "1"
print next(x)    # "4"
...
```
#### (3) generator expression
: Python에서는 generator를 한 줄로 간편하게 사용하기 위해 generator expression이라는 구문을 두고 있다. 이는 위에서 언급했던 배열을 간편하게 사용하기 위해 있는 list comprehension과 매우 흡사한 구문이다. 

- **list comprehension**

```python
x = range(10)
y = [i ** 2 in for i in x if i % 2]
print y     # "[1, 9, 25, 49, 81]"
```
여기서 [ ]를 ( )로 바꿔주면 된다.
- **generator expression**

```python
z = (i ** 2 in for i in x if i % 2)
print z     # "<generator object <genexpr> at 0x7f0fcacae730>"
print next(z)    # "1"
print next(z)    # "9"
print next(z)    # "25"
...
```

### 3. generator를 사용하는 이유
#### (1) 메모리 사용량 감소
: list(혹은 list comprehension)을 이용해 각 데이터에 접근할 경우보다 메모리 사용이 현저하게 줄어든다.
list는 list의 원소 전부를 메모리에 한번에 적재하기 때문에 list 크기가 커질수록 메모리를 많이 차지하게 된다. 하지만 generator(혹은 generator expression)으로 데이터에 접근할 경우엔 next( )메소드를 통해 값에 접근할 때마다 메모리에 필요한 값을 적재한다. 따라서 불필요한 메모리 공간을 차지하지 않는다.

#### (2) 계산 시간 고려
: sleep메소드를 사용하여 계산 결과값이 필요할 때까지 계산을 늦출 수 있다.
```python
import time
def sleep_func(x):    # 1초 뒤에 결과를 반환하는 함수
    print "wait!"
    time.sleep(1)    # 1초 쉼
    return x

list1 = [ sleep_func(x) for x in range(3) ]
for i in list1:
    print i

## 출력 ##
# wait!
# wait!
# wait!
# 0
# 1
# 2
```
list를 사용해서 계산을 늦출 경우 위의 결과값과 같이 3초를 연달아 쉰 후에 0, 1, 2의 값을 연속으로 출력한다.

```python
generator1 = ( sleep_func(x) for x in range(3) )
for i in generator1:
    print i

## 출력 ##
# wait!
# 0
# wait!
# 1
# wait!
# 2
```
generator를 사용해서 계산을 늦출 경우 1초 쉬고 하나씩 출력한다. 
이런 방식으로 계산이 필요할 때까지 계산을 늦출 수 있다.

이 코드를 generator expression을 사용하지 않고 작성하면 다음과 같다.
```python
import time
def sleep_func(x):
    for i in range(x):
        print "wait!"
        time.sleep(1)
        yield i

x = sleep_func(3)
print next(x)
print next(x)
print next(x)
```

***

### ◎ 머신러닝 / 딥러닝과 관련된 라이브러리
1. Scikit-learn : Python 표준 머신러닝 라이브러리. 머신러닝을 위한 다양한 알고리즘 제공
2. Numpy : 배열, 벡터 / 행렬의 연산, 다양한 수식계산 제공 
3. Scipy : 희소 행렬, 적분, 통계, 등등의 고차원적 수식계산 제공
4. Matplotlib : 산포도, 그래프, 히스토그램을 그려줌
5. Pandas : 대규모 데이터 처리. 몇 가지 전형적 데이터 형식을 신속하게 로드, 가공 처리
6. TensorFlow : Google의 딥러닝용 엔진/라이브러리

***

### ◎ 참고 사이트
- https://wikidocs.net/book/2 (한글)
- http://cs231n.github.io/ (영어)
- http://bluese05.tistory.com/category/Programming/Python (한글)

***
