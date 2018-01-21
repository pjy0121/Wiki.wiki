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

[4. 함수](#4-함수function)

[5. Optional](#5-optional)
- [Force Unwrapping](#1-force-unwrapping사용-시-)
- [Implicitly Unwrapped Optional](#2-implicitly-unwrapped-optional선언-시-)
- [Optional Binding](#3-optional-bindingif-let-if-var)
- [Optional Chaining](#4-optional-chaining사용-시-)

[6. 구조체와 클래스](#6-구조체와-클래스structure--class)
- [차이점](#1-차이점)
- [초기화](#2-초기화initialization)
- [상속](#3-상속inheritance)

[10. 기타](#10-기타)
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

C언어와 매우 흡사하기 때문에 Tuple과 Array, Dictionary를 활용한 예제로 대체한다.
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

## 4. 함수(Function)

- 함수의 선언
```Swift
func 함수이름(매개변수1:Type, 매개변수2:Type, ...) -> return Type {
    내용
}
```

ex1) return type이 있는 함수
```Swift
// 평균, 분산, 표준편차 구하기
typealias Statistics = (mean:Double, variance:Double, std_dev:Double)

func calculator(distribution:[Double]) -> Statistics {
    var mean = 0.0, variance = 0.0, std_dev = 0.0

    for value in distribution {
        mean += value
    }
    mean = mean / Double(distribution.count)

    for value in distribution {
        variance += (value - mean) * (value - mean)
    }
    variance = variance / Double(distribution.count)
    std_dev = variance.squareRoot()

    return (mean, variance, std_dev)
}

let distribution1 = [1.3, 2.0, 2.3, 6.2, 3.6, 4.1, 1.7, 3.8]
var record1:Statistics = calculator(distribution1)
print(record1)    // @ (3.125, 2.2993750000000004, 1.5163690184120752)
```

ex2) return type이 없는(void인) 함수<br>
: -> Void 를 써줘도 되고 생략해도 된다.
```Swift
// 덧셈
func add(op1:Int, op2:Int) {
    let result = op1 + op2
    print("결과 : ", result)
}

add(1, 2)    // @ 결과 : 3
```

---

## 5. Optional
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

Optional 변수를 선언했지만 다음과 같이 사용하려면 에러가 난다.
```Swift
age = 34
hobby = ["독서", "게임"]
print("\(age)세 \(name)씨는 \(hobby.count)개의 취미를 가지고 있다.")    // 에러
```
age는 nil값을 가질 수 있으나 34라는 값을 가지고 있으므로 Optional(34) 라고 출력되지만<br>
hobby가 nil값을 가질 수 있으므로 hobby.count는 아예 존재하지 않을 수 있다. 따라서 에러가 난다.

따라서 Optional 변수를 사용하기 위해서는 다음의 3가지 방법을 이용해야 한다.

### (1) Force Unwrapping(사용 시 !)

: 해당 Optional 변수에 값이 존재함을 확신할 수 있을 때 사용한다. 해당 Optional 변수 뒤에 !를 붙여 사용한다.

!를 썼는데 값이 존재하지 않으면 크래쉬가 나고 값이 존재함을 확신시켜주기 위해서 if문을 이용하곤 한다.<br>
위의 예제는 다음과 같이 수정할 수 있다.
```Swift
// Force Unwrapping
if age != nil && hobby != nil {
    print("\(age!)세 \(name)씨는 \(hobby!.count)개의 취미를 가지고 있다.")    // @ 34세 장동권씨는 2개의 취미를 가지고 있다.
}
```
!를 많이 사용하면 프로그램의 안정성이 낮으므로 최대한 사용을 자제하는 것이 좋다.


### (2) Implicitly Unwrapped Optional(선언 시 !)

: 선언 시에만 nil값을 갖고 그 다음부터는 항상 값을 가질 것이 확실한 Optional 변수를 선언할 때 변수 타입 뒤에 ?가 아닌 !를 붙여줌으로써 Optional 변수가 아닌 것처럼 사용할 수 있다.

앞의 예제에서 age와 hobby는 프로그램 시작 시부터 들어갈 값을 알고 있는 변수들이므로 다음과 같이 선언할 수 있다.
```Swift
// implicitly Unwrapped Optional
let name = "장동권"
var age:Int! = nil
var hobby:[String]! = nil

age = 34
hobby = ["독서", "게임"]

print("\(age)세 \(name)씨는 \(hobby.count)개의 취미를 가지고 있다.")    // @ 34세 장동권씨는 2개의 취미를 가지고 있다.
```


### (3) Optional Binding(if let, if var)

: Optional 변수를 Optional이 아닌 변수나 상수에 일시적으로 복사하여 Optional이 아닌 상태로 만들어서 사용한다.

if let이나 if var를 사용하면 해당 Optional 변수에 값이 존재할 때만 새로운 변수나 상수에 복사된다.<br>
위의 예제는 다음과 같이 수정할 수 있다.
```Swift
// Optional Binding
if let theAge = age, theHobby = hobby {
    print("\(theAge)세 \(name)씨는 \(theHobby.count)개의 취미를 가지고 있다.")    // @ 34세 장동권씨는 2개의 취미를 가지고 있다.
}
```


### (4) Optional Chaining(사용 시 ?)

: if let(혹은 if var)문을 여러 번 중첩시켜야 할 때 사용하거나 하위 개념에 대한 접근을 위해 특정 Optional 변수의 값을 확신해줘야 하는 상황에 사용한다.

예를 들어, 위의 예제에서 hobby.count를 바로 Optional Binding해주려고 하면 에러가 난다.
위의 예제의 일부를 다음과 같이 쓸 수 있다.
```Swift
if let theHobby = hobby {
    if let theHobbyCount:Int = theHobby.count {
        print("\(theHobbyCount)개의 취미")    // @ 2개의 취미
    }
}
```

이를 Optional Chaining을 사용하여 다음과 같이 바꿀 수 있다.
```Swift
// Optional Chaining
if let theHobbyCount = hobby?.count {
    print("\(theHobbyCount)개의 취미")    // @ 2개의 취미
}
```

또한 극단적인 중첩문의 예로 다음과 같은 상황을 가정해보자.(뒤에서 나오는 class 개념을 이용)<br>
```Swift
// 학생 클래스
class Student {
    var name:String!    // 이름은 instance 생성 시 초기화해 줄 것(Implicitly Unwrapped Optional)
    var age:Int?
    var body:(weight:Double?, height:Double?)?
    var university:(college:(major:(year:Int?, name:String?)?, name:String?)?, name:String)?
}

// 서울대학교 공과대학 컴퓨터공학과 4학년에 재학 중인 학생 gam
var gam:Student = Student()
gam.name = "감동원"
gam.age = 23
gam.body = (177.3, 70.6)
gam.university = (((4, "컴퓨터공학과"), "공과대학"), "서울대학교")
```

이 학생이 몇 학년인지를 알아보기 위해 Optional Binding을 이용한다면 다음과 같이 될 것이다.
```Swift
// 중첩 Optional Binding
if let university = gam.university {
    if let college = university.college {
        if let major = college.major {
            if let year = major.year {
                print("\(gam.name)학생은 \(year)학년이다.")    // @ 감동원학생은 4학년이다.
            }
        }
    }
}
```

하지만 코드가 너무 길어지고 if let이 지나치게 많이 사용된다.<br>
이 경우 Optional Chaining을 사용하여 간결하게 나타낼 수 있다.
```Swift
// Optional Chaining
if let year = gam.university?.college?.major?.year {
    print("\(gam.name)학생은 \(year)학년이다.")    // @ 감동원학생은 4학년이다.
}
```

---

## 6. 구조체와 클래스(Structure & Class)
### (1) 차이점
- 구조체(Structure) : 구조체의 instance는 call by value로 동작한다.<br>
    즉, 해당 instance를 복사한 다른 곳에서 값을 바꿔도 원래 값은 바뀌지 않는다.
- 클래스(Class) : 클래스의 instance(= object)는 call by reference로 동작한다.<br>
    즉, 해당 instance를 참조하는 다른 곳에서 값을 바꾸면 값이 바뀐다.

### (2) 초기화(Initialization)
: C++이나 Java 등과 마찬가지로 기본 생성자는 자동으로 생성되며, 다른 생성자를 만들어 줄 경우 기본 생성자가 생성되지 않는다.<br>
하지만 property(속성, 프로퍼티)에 따라 오버로딩할 수 있으므로 동일한 매개변수 Type을 갖는 생성자를 여러 개 만들 수 있다.
생성자(혹은 초기화 구문)는 init() 메소드로 생성하며 이는 초기화 공간이기 때문에 구조체 안에서도 사용 가능하다.

- 구조체 정의
```Swift
struct GirlGroup {
    var teamName:String
    let entertainment:String
    var debut:String?
    var members:Int?
}
```

구조체를 정의할 때는 Optional이 아닌 멤버변수도 선언 시에 초기화해줄 수 있지만 클래스를 정의할 때는 Optional도 아니고 초기값도 주지 않은 멤버변수가 있을 경우 에러가 난다. 따라서 초기값을 주거나 생성자를 만들어준다.
> ↑ 개인적으로 Swift를 사용하면서 가장 불편한 점

- 클래스의 정의
```Swift
class BoyGroup {
    var teamName:String
    let entertainment:String
    var debut:String?
    var members:Int?
    
    init(teamName:String, entertainment:String) {
        self.teamName = teamName
        self.entertainment = entertainment
    }

    // convenience init 메소드로 앞서 생성한 생성자를 호출할 수 있다.
    convenience init(_ teamName:String, _ entertainment:String, _ members:Int) {
        self.init(teamName: teamName, entertainment: entertainment)
        self.members = members
    }
}
```
두 번째 생성자처럼 _를 앞에 붙여주면 다음과 같이 프로퍼티를 써주지 않고 순서에 맞춰 값을 넣어 인스턴스를 생성할 수 있다.
```Swift
let eco = BoyGroup("엑소", "SM 엔터테인먼트", 12)
```

- 인스턴스 선언 : 각 프로퍼티들을 명시해주더라도 선언 순서와 선후 관계를 맞춰야한다.

구조체 인스턴스는 let으로 선언 시 안의 값을 변경할 수 없지만 클래스 인스턴스는 가능하다.
```Swift
// 구조체
let twice = GirlGroup(teamName: "트와이스", entertainment: "JYP 엔터테인먼트", debut: nil, members: 9)
// twice.debut = "15.10.20"    // 에러

// 클래스
let bts = BoyGroup(teamName: "방탄소년단", entertainment: "빅히트 엔터테인먼트")
bts.members = 7
```

위에서 이야기했듯이, 다른 변수에 instance를 넣어줄 때<br>
구조체의 인스턴스인 twice의 경우 call by value, 즉, 할당되는 시점에 상태로 '복사'가 이루어지며,<br>
클래스의 인스턴스인 bts의 경우 call by reference이기 때문에 같은 주소를 공유하는 '참조'가 된다.<br>
다음 예를 보자.
```Swift
var myFavoriteGroup:(girl:GirlGroup, boy:BoyGroup) = (twice, bts)
myFavoriteGroup.girl.teamName = "트와언냐들"
myFavoriteGroup.boy.teamName = "방탄오빠들"

print(twice.teamName)    // @ "트와이스"
print(bts.teamName)    // @ "방탄오빠들"
```
girl에서 변경한 값은 twice에 반영되지 않았고<br>
boy에서 변경한 값은 bts에 반영되는 것을 볼 수 있다. 즉, 복사가 아니라 참조인 것이다.

> Object(클래스의 인스턴스)는 참조된다고 기억하면 쉽다.

### (3) 상속(Inheritance)


---

## 7.  

---

## 10. 기타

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

var datas:[String:String] = ["니코마코스 윤리학":"아리스토텔레스", "데일카네기 인간관계론":"데일 카네기"]

func sortTitleAscending(dict:[String:String]) -> [String:String] {
    return dict.keys.sort(<)
}

func sortTitleDescending(dict:[String:String]) -> [String:String] {
    return dict.keys.sort(>)
}

func sortDescriptionAscending(dict:[String:String]) -> [String:String] {
    return dict.values.sort(<)
}

func sortDescriptionDescending(dict:[String:String]) -> [String:String] {
    return dict.values.sort(>)
}

func selectSorting(selectedSorting:String) -> ([String:String]) -> [String:String] {
    switch selectedSorting {
    case "제목 내림차순": return sortTitleDescending
    case "내용 오름차순": return sortDescriptionDescending
    case "내용 내림차순": return sortDescriptionAscending
    default: return sortTitleAscending
    }
}

let selectedSorting = "제목 내림차순"
datas = selectSorting(selectedSorting)(datas)