> 설치와 실행 부분은 Ubuntu 16.04 버전을 기준으로 작성하였다. 기본 사용법이기 때문에 관계형 데이터베이스에서 select, insert, update, delete문에 해당하는 문법만을 다루었다.

## ◎ 목차

- [설치 및 실행](#1-설치-및-실행)
    - [압축파일 다운로드](#방법1-압축파일-다운로드)
    - [터미널에서 설치](#방법2-sudo-명령어로-다운로드추천)

- [기본 명령어](#2-기본-명령어)
    - [db 생성](#1-db-생성)
    - [insert문](#2-컬렉션-생성-및-insert문)
    - [select문](#3-select문)
    - [update문](#4-update문)
    - [delete문](#5-delete문)
---

## 1. 설치 및 실행
- #### 방법1. 압축파일 다운로드
    Step1. https://www.mongodb.com/download-center?jmp=nav#community 에 접속하여 Ubuntu 16.04 버전의 community-server를 다운로드한다.

    Step2. /data/db 폴더 생성 : 압축을 푼 뒤 home 디렉토리에서 data 폴더를 만들어주고 그 안에 db 폴더를 생성한다.(이 폴더에 앞으로 모든 데이터가 저장된다.)

    Step3. 서버 실행 : bin 폴더로 이동하여 서버인 mongod를 실행한다.
    Step4. 클라이언트 실행 : bin 폴더에서 클라이언트인 mongo를 실행한다.

따라서 터미널에서 다음 명령어들을 다음을 순차적으로 진행하면 된다.

    ```C
    cd /
    sudo mkdir data
    sudo mkdir data/db
    cd
    cd 압축 푼 폴더 경로/bin
    sudo ./mongod    # 서버 실행(sudo를 붙이지 않으면 접근 불가)
    ./mongo    # 클라이언트 실행
    ```
---

- #### 방법2. sudo 명령어로 다운로드(추천)
    Step1. 다운로드
    ```C
    sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv 2930ADAE8CAF5059EE73BB4B58712A2291FA4AD5
    echo "deb [ arch=amd64,arm64 ] https://repo.mongodb.org/apt/ubuntu xenial/mongodb-org/3.6 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-3.6.list
    sudo apt-get update
    sudo apt-get install -y mongodb-org
    ```
    
    Step 2. 실행
    ```C
    // 서버 실행/중단/재실행
    sudo service mongod start
    sudo service mongod stop
    sudo service mongod restart
    
    // 클라이언트 실행
    mongo
    ```
    - 서버 명령어의 경우 실행이 되었다는 내용이 출력되지 않는다. 출력을 보려면 /var/log/mongodb/mongod.log 파일을 열면 됨
    - 데이터들은 /var/lib/mongodb 에 저장된다.
    - 방법1 처럼 /data/db를 만들어두면 터미널에서 mongod (서버) / mongo (클라이언트) 명령어만으로 클라이언트/서버 실행 가능

---

## 2. 기본 명령어
- 관계형데이터베이스는 데이터베이스 생성 후 어떤 구조(schema)를 갖도록 column들을 정의하여 table을 생성하고 그 안에 row들을 추가한다.
- 반면 NoSQL의 일종인 MongoDB에서는 데이터베이스를 생성한 후 collection이라는 구조 안에 BSON형식으로 document들을 저장한다. BSON형식은 JSON 형식의 축약형이라고 보면 된다. schema가 없기 때문에 각 도큐멘트들끼리 같은 속성(key)을 가질 필요가 없다.

### (1) db 생성

: db생성 절차가 필요없다. 그냥 쓰고 싶은 db이름을 가지고
```
use 이름
```
와 같이 쓰면 된다. 해당 db에 접속한 후 db 자신을 나타낼 땐 항상 db라는 이름을 쓴다.

현재 존재하는 db들의 목록을 확인하려면 다음과 같이 쓰면 된다.
```
show dbs;
```

---

### (2) 컬렉션 생성 및 insert문

: 컬렉션 생성 절차가 필요하지 않다. 어떤 컬렉션에 값을 추가하겠다고 입력해주는 순간 자동으로 생성된다. insert문이나 insertMany문으로 값을 추가한다.
```
db.컬렉션이름.insert({ key1 : integer_value1, key2 : "string_value1", ... })
db.컬렉션이름.insert([ 도큐멘트1, 도큐멘트2, ... ])
```

    예제) 컴퓨터공학과 친구들
    ```
    > use test;
    > db.friend.insertMany([
        {name : "Park", body : {height : 185, weight : 77 }},
        {name : "Yoon", body : {height : 168, weight : 53 }},
        {name : "Lee", sex : "Female", body : {height : 174, weight : 67 }}]);
    ```

---

### (3) select문

: MongoDB에서는 db.컬렉션.find() 문을 이용해 컬렉션을 출력한다. 잘 정돈된 형태를 보려면 db.컬렉션.find().pretty()를 이용한다.

```
> db.friend.find().pretty();
{
	"_id" : ObjectId("5a52013c5cc5dc7b433cfbbe"),
	"name" : "Park",
	"body" : {
		"height" : 185,
		"weight" : 77
	}
}
{
	"_id" : ObjectId("5a52013c5cc5dc7b433cfbbf"),
	"name" : "Yoon",
	"body" : {
		"height" : 168,
		"weight" : 53
	}
}
{
	"_id" : ObjectId("5a52013c5cc5dc7b433cfbc0"),
	"name" : "Lee",
	"sex" : "Female",
	"body" : {
		"height" : 174,
		"weight" : 67
	}
}
```
위와 같이 고유한 id값을 자동으로 생성해주므로 primary key같은 것이 필요없다.

find문 안에 찾을 내용을 입력하여 특정 도큐멘트를 찾을 수 있다.
```C
> db.friend.find({sex : "Female"});
{ "_id" : ObjectId("5a52013c5cc5dc7b433cfbc0"), "name" : "Lee", "sex" : "Female", "body" : { "height" : 174, "weight" : 67 } }

> db.friend.find({"body.height" : 185});
{ "_id" : ObjectId("5a52013c5cc5dc7b433cfbbe"), "name" : "Park", "body" : { "height" : 185, "weight" : 77 } }

// 도큐멘트 개수
> db.friend.find({sex : "Male"}).count();
1

// 여러 값으로 찾기($in)
> db.friend.find({name : {$in : ["Park", "Lee"]}});
{ "_id" : ObjectId("5a52013c5cc5dc7b433cfbbe"), "name" : "Park", "body" : { "height" : 185, "weight" : 77 } }
{ "_id" : ObjectId("5a52013c5cc5dc7b433cfbc0"), "name" : "Lee", "sex" : "Female", "body" : { "height" : 174, "weight" : 67 } }

// 값의 범위를 지정하여 찾기($lt : less than, $gt : greater than)
> db.friend.find({"body.height" : {$lt : 180}});
{ "_id" : ObjectId("5a52013c5cc5dc7b433cfbbf"), "name" : "Yoon", "body" : { "height" : 168, "weight" : 53 } }
{ "_id" : ObjectId("5a52013c5cc5dc7b433cfbc0"), "name" : "Lee", "sex" : "Female", "body" : { "height" : 174, "weight" : 67 } }

// 스트링 매칭 - 내용 중 일부로 찾기($item)
> db.friend.find({sex : /F/});
{ "_id" : ObjectId("5a52013c5cc5dc7b433cfbc0"), "name" : "Lee", "sex" : "Female", "body" : { "height" : 174, "weight" : 67 } }

// 정렬(Ascending : 1, Descending : -1), 연산 사용 - OR 연산
// 이름이 Park이거나 여성인 친구를 이름에 대한 오름차순으로 찾기
> db.friend.find({$or : [{sex : /F/}, {name : "Park"}]}).sort({name : 1});
{ "_id" : ObjectId("5a52013c5cc5dc7b433cfbc0"), "name" : "Lee", "sex" : "Female", "body" : { "height" : 174, "weight" : 67 } }
{ "_id" : ObjectId("5a52013c5cc5dc7b433cfbbe"), "name" : "Park", "sex" : "Male", "p_language" : [ "C언어", "C++", "Java" ] }
```

스트링 매칭에는 여러 가지 옵션을 줄 수 있다. 참고 : https://docs.mongodb.com/manual/reference/operator/query/regex/#op._S_regex

forEach문을 통해 for문을 구현할 수 있다. 또한 MongoDB의 명령문 내에서 Javascript의 문법을 사용할 수 있다!!!
```
db.friend.find().forEach(
... function(doc) {
...     print(doc.name + " is my friend.");
... });
Park is my friend.
Yoon is my friend.
Lee is my friend.
```

---
 
### (4) update문

: 어떤 key에 대한 value의 값을 변경하거나 추가하는 방법에는 다음과 같은 두 가지 방식이 있다.
- db.컬렉션.update(원래 도큐멘트, 바뀐 도큐멘트);
    ```C
    // sex key 추가
    > db.friend.update({name : "Park"}, {name : "Park", sex : "Male"});
    ```
- db.컬렉션.update(원래 도큐멘트, {$set : {새로운 key:새로운 value}});
    ```C
    // language key 추가
    > db.friend.update({name : "Park"}, {$set : {language : ["C언어", "C++", "Java"]}});
    ```
update문을 사용했는데 존재하지 않는 도큐멘트일 경우 기본적으로 아무것도 바뀌지 않는다. 하지만 upsert 옵션을 true로 줄 경우 update문에 쓴 내용으로 도큐멘트를 새로 삽입할 수 있다.
```C
> db.friend.update({name : "Kim"}, {$set : {sex : "Male"}}, {upsert : true});
```
find문으로 출력해보면 이름이 "Kim"이고 성별이 "Male"인 친구가 추가된 것을 확인할 수 있다.

key의 값을 바꾸려면 다음과 같이 $rename 옵션을 이용하면 된다. 

db.컬렉션.update(해당 도큐멘트, {$rename : {"기존 key", "바꿀 key"}});
```C
> db.friend.update({name : "Park"}, {$rename : {"language" : "p_language"}});
```

---

### (5) delete문

: 지우는 명령에는 remove문과 delete문이 있다.

- db.컬렉션.remove(지울 도큐멘트)
```C
db.friend.remove({name : "Kim"});
```
- db.컬렉션.deleteOne(지울 도큐멘트)```

```C
db.friend.deleteOne({name : "Kim"});
```
여러 도큐멘트를 한 번에 지우고 싶은 경우에는 다음과 같은 deleteMany문을 쓴다.

db.컬렉션.deleteMany([도큐멘트1, 도큐멘트2, ...])

 
예를들어 이름이 "Kim"인 사람들 중 일부만 지우고 싶다면 옵션을 주면 된다.

옵션 참고 : 
https://docs.mongodb.com/manual/reference/method/db.collection.remove/
https://docs.mongodb.com/manual/reference/method/db.collection.deleteMany/
 
```C
// justone 옵션을 이용하여 첫 번째로 검색되는 한명의 "Kim"만 삭제
db.friend.remove({name : "Kim"}, {justone : true});
```

---

참고 : https://docs.mongodb.com/