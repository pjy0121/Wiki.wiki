# Swift 기초 문법 정리
소스코드 안의 @는 콘솔 출력 결과를 나타냄

## ◎ 목차
[1. 변수와 상수](#1-변수와-상수)

[2. 자료구조](#2-자료구조)
- [Tuple](#1-tuple--콤마로-구분된-순서쌍)
- [Array](#2-array--순서를-가진-값들의-배열)
- [Set](#3-set--순서가-없고-중복값을-허용하지-않는-집합)
- [Dictionary](#4-dictionary--key와-value의-쌍으로-데이터를-저장하는-사전구조)

[3. 흐름제어](#3-흐름제어flow-control)

[4. Optional](#4-optional)

[6. 기타](#6-기타)
- [typealias](#typealias--사용자-정의-데이터-타입)

---

## 1. 변수와 상수
- let으로 상수 저장, 변경 불가
- var로 변수 저장
- Swift는 엄격한 타이핑(typing) 언어이기 때문에 묵시적 형변환이 존재하지 않는다.

```Swift
let constant1 = 100
// constant1 = 200    // 에러
let constant2:Int = 100

var variable1 = 200
// variable1 = 200.5    // 에러
var variable2:Double = 10.5

var string1:String = String(Double(variable1)/1000)    // string1 == "0.2"
// String string1 같은 선언은 불가능
```

---

## 2. 자료구조
: Swift의 자료구조에는 Tuple과 컬렉션 타입(Collection Types - Array, Set, Dictionary)이 있다.
### (1) Tuple : 콤마로 구분된 순서쌍
- Array처럼 인덱스로 값을 얻을 수 있다.
- 각 인덱스의 데이터 타입이 달라도 상관 없다.
- 각 인덱스에 이름을 부여해 이름으로 값을 얻을 수 있다.

```Swift
let time1 = (1, 5, 13)   // 1시 5분 13초
let time2:(h:Int, m:Int, s:Int) = (2, 3, 15)   // 2시 3분 15초

print(time1)    // @ (1, 5, 13)
print(time1.0, time2.s)    // @ 1 15
```

- Tuple을 중첩할 수도 있다.

```Swift
let duration = (time1, time2)
print duration    // @ ((1, 5, 13), (2, 3, 6))

let (start, end) = duration
let endHour = end.h
```

### (2) Array : 순서를 가진 값들의 배열
- 선언 시 반드시 초기화 해줘야 한다. 값이 없을 경우 빈 Array로 초기화
- 다음과 같은 두 가지 선언 방식이 있다.

```Swift
var array1:[Int] = [1, 2, 3]
var array2:Array<Int> = []
```

- 다른 배열을 더해주거나 append 함수를 통해 기존 배열에 원소를 추가할 수 있다.
- insert 함수를 이용해 특정 인덱스에 원소를 추가할 수 있다.

```Swift
var employees:[String] = ["사장", "부장", "차장"]

employees += ["과장", "대리"]
employees.append("사원")
employees.insert("상무", at : 1)
let intern = "인턴"
employees += [intern]

print(employees)    // @ ["사장", "상무", "부장", "차장", "과장", "대리", "사원", "인턴"]
print(employees[7])    // @ 인턴
```

### (3) Set : 순서가 없고 중복값을 허용하지 않는 집합
- Array와 거의 비슷하나 중복값을 허용하지 않는다.
- Array와 상호 변환이 가능하다.

```Swift
var subjects = ["운영체제", "데이터베이스", "미적분", "미적분"]    // Array
print(subjects)    // @ ["운영체제", "데이터베이스", "미적분", "미적분"]
var grade3 = Set(subjects)    // Set
print(grade3)    // @ ["운영체제", "데이터베이스", "미적분"]

var grade4:Set = ["컴퓨터구조", "인공지능", "데이터베이스", "운영체제"]
```

- 교집합, 차집합, 합집합, 여집합, 등의 집합 연산을 수행하기 편리하다.

```Swift
// 교집합 : 4학년에 재수강한 과목들
print(grade4.intersection(grade3))    // @ ["운영체제", "데이터베이스"]
// 차집합 : 4학년에 새로 들은 과목들
print(grade4.subtracting(grade3))    // @ ["컴퓨터구조", "인공지능"]
// 합집합 : 모든 수강 과목
print(grade4.union(grade3))    // @ ["운영체제", "컴퓨터구조", "데이터베이스", "인공지능", "미적분"]
// 여집합(XOR) : 재수강이 아닌 과목들
print(grade4.symmetricDifference(grade3))    // @ ["컴퓨터구조", "인공지능", "미적분"]
```

### (4) Dictionary : Key와 Value의 쌍으로 데이터를 저장하는 사전구조
- Python의 Dictionary와 거의 동일하다.
- 덧셈 연산자로 값을 추가하는 것이 아니라 새로운 Key에 Value를 대입함으로써 추가한다.

```Swift
var animals:[String : Int] = ["cat" : 4, "dog" : 4, "human" : 2, "spider" : 8]

animals["ant"] = 6    // 값 추가
print(animals["human"]!)    // @ 2
// !는 Optional을 제거하기 위함(후반부에 설명)
```

- Key들과 Value들을 Array형태로 저장할 수 있다.

``` Swift
// Array 형태로 저장
let animalNames = [String](animals.keys)
let legs = [Int](animals.values)
print(animalNames)    // @ ["ant", "cat", "dog", "human"]
```

---

## 3. 흐름제어(Flow Control)
- if문, switch문, for문
- C언어와 매우 흡사하기 때문에 Tuple과 Array, Dictionary를 활용한 예제로 대체한다.

```Swift
var animals:[String : Int] = ["cat" : 4, "dog" : 4, "human" : 2, "spider" : 8]
animals["ant"] = 6    // 값 추가

var infos:[(String, Int, String)] = []    // 동물들의 정보를 담을 Array

for(animal, legs) in animals    // Tuple 형태로 참조
{
  let animalInfo:String
  
  switch legs
  {
    case 2:
    animalInfo = "사람"
    case 4:
    animalInfo = "동물"
    case 6...8:    // 범위 표현
    animalInfo = "곤충"
    case _ where legs > 10:    // where를 사용하여 부등호 표현 가능
    animalInfo = "지네"
    /* 위와 동일. 필요 없는 부분을 _로 대체할 수 있다.
    case let manylegs where manylegs > 10:
    animalInfo = "지네"
    */
    default:
    animalInfo = "미확인 생물체"
  }
  infos += [(animal, legs, animalInfo)]
}

print(infos)
// @ [("human", 2, "사람"), ("spider", 8, "곤충"), ("ant", 6, "곤충"), ("cat", 4, "동물"), ("dog", 4, "동물")]
```

---


## 4. Optional
: 프로그램의 안정성을 위해 nil값을 가질 수 있는 변수들을 특별하게 관리한다.
- 컬렉션 타입을 포함한 Swift 내의 모든 타입의 변수는 값을 가지지 않을 수 있고 이 경우 nil 값을 가진다.
- nil 값을 부여하기 위해서는 Optional 변수로 선언되어야 한다.
- Optional 변수를 선언할 때는 변수의 타입 뒤에 ? 를 붙여준다.

```Swift
let name = "장동권"
var age:Int? = nil    // Optional 정수로 선언
// var age = nil        // 에러
// var age:Int = nil    // 에러
var hobby:[String]? = nil    // Optional 문자열 Array 선언
```

```Swift
age = 34

print(\(hobby)
---

### typealias : 사용자 정의 데이터 타입
- C언어의 typedef와 유사하다.
- Tuple 활용에 편리하다.

```Swift
// Tuple형 타입 선언
typealias Time = (h:Int, m:Int, s:Int)
typealias Duration = (start:Time, end:Time)

let sleep:Duration = ((1, 5, 36), (9, 23, 33))
let sleepHour = sleep.end.h - sleep.start.h

print("I slept for \(sleepHour) hours.")    // @ I slept for 8 hours.
// print("I slept for", sleepHour, "hours.") 와 동일
```