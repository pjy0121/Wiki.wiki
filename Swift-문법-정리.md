# Swift 기초 문법 정리
소스코드 안의 @는 콘솔 출력 결과를 나타냄

## ◎ 목차
[1. 변수와 상수](#1-변수와-상수)

[2. 자료구조](#2-자료구조)
- [Tuple](#1-tuple--순서쌍-혹은-콤마로-구분된-리스트)
- [Array](#2-array--순서를-가진-값들의-배열)
- [Set](#2-array--순서를-가진-값들의-배열)
- [Dictionary](#2-array--순서를-가진-값들의-배열)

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
### (1) Tuple : 순서쌍 혹은 콤마로 구분된 리스트
- 리스트처럼 인덱스로 값을 얻을 수 있다.
- 각 인덱스의 데이터 타입이 달라도 상관 없다.
- 각 인덱스에 이름을 부여해 이름으로 값을 얻을 수 있다.

```Swift
let time1 = (1, 5, 13)   // 1시 5분 13초
let time2:(h:Int, m:Int, s:Int) = (2, 3, 15)   // 2시 3분 15초

print(time1)    // @ (1, 5, 13)
print(time1.0, time2.s)    // @ 1 15
```

- 튜플을 중첩할 수도 있다.

```Swift
let duration = (time1, time2)
print duration    // @ ((1, 5, 13), (2, 3, 6))

let (start, end) = duration
let endHour = end.h
```

### (2) Array : 순서를 가진 값들의 배열
- 선언 시 반드시 초기화 해줘야 한다. 값이 없을 경우 빈 리스트로 초기화
- 다음과 같은 두 가지 선언 방식이 있다.

```Swift
var array1:[Int] = [1, 2, 3]
var array2:Array<Int> = []
```

- 다른 배열을 더해주거나 append 함수를 통해 기존 배열에 값을 추가할 수 있다.

```Swift
var employees:[String] = ["사장", "상무", "부장", "차장"]

employees += ["과장", "대리"]
employees.append("사원")
let intern = "인턴"
employees += [intern]

print(employees)    // @ ["사장", "상무", "부장", "차장", "과장", "대리", "사원", "인턴"]
print(employees[7])    // @ 인턴
```

### (3) Set

### (4) Dictionary

---

### typealias : 사용자 정의 데이터 타입

```Swift
// 튜플형 타입 선언
typealias Time = (h:Int, m:Int, s:Int)
typealias Duration = (start:Time, end:Time)

let sleep:Duration = ((1, 5, 36), (9, 23, 33))
let sleepHour = sleep.end.h - sleep.start.h

print("I slept for \(sleepHour) hours.")    // @ I slept for 8 hours.
// print("I slept for", sleepHour, "hours.") 와 동일
```