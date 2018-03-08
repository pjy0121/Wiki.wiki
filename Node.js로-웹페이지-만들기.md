## 1. Node.js 시작하기
### (1) Prerequisites
먼저 npm(node package manager)을 이용해서 프로젝트에 도움이 되는 패키지들을 설치한다.

```npm install -g yo```    웹 애플리케이션 제너레이터 요맨<br>
```npm install -g express express-generator```    서버단 개발을 위한 프레임워크 express, express-generator<br>

### (2) 프로젝트 생성
이제 프로젝트의 루트 디렉토리를 만든 후 해당 디렉토리 안에서 다음 명령어를 입력하면<br>
express generator가 MVC 패턴에 맞는 프로젝트를 자동으로 생성해준다.<br>
--ejs를 빼면 템플릿 엔진은 default인 Jade가 된다. 다른 템플릿 엔진을 사용하려면 ``` express -h ```로 명령어를 확인해 추가한다.
```
express --ejs --css sass --git
```
이제 아래와 같은 디렉토리 구조가 생성되었을 것이다.
```
<폴더 구조 사진>
```
여기서 public에는 정적인(static) 파일들이, routes에는 라우터들이, views에는 템플릿 파일들이 저장될 것이다.<br>

이제 ```npm install``` 을 입력하면 dependency(패키지)들이 설치된다.<br>
이 dependency들은 웹페이지를 만들 때 사용자들이 공통적으로 필요로하는 것들을 express가 package.json에 알아서 추가해 준 것들이다.<br>
다음 명령어를 입력하면 서버가 열린다. DEBUG를 하는 이유는 연결된 포트 번호를 알려주기 때문이다.
```
npm start
```
브라우저에서 http://localhost:3000 으로 들어가보면 확인할 수 있다.

### (3) 프로젝트 구조 변경
프로젝트를 보다 MVC패턴을 따르는 형태로 만들기 위해<br>
server 폴더를 만들고 routes, views 폴더를 그 안에 넣어준다. 그리고 config라는 폴더를 추가해준다.<br>
views에는 템플릿 파일들이 들어가는데, 보통 한 페이지 전체를 차지할 뷰들은 pages 폴더에,<br>
재사용 가능하며 다른 뷰에 삽입할 수 있는 뷰들은 partials 폴더에 저장한다.
따라서 pages 폴더를 만들고 현재 views에 있는 파일들을 넣어주고 partials 폴더를 만든다.
```
<폴더 구조 사진2>
```
다음으로 app.js 파일을 열어 routes와 views 폴더를 참조하는 모든 경로를 server/routes, server/views/pages로 바꿔준다.

### (4) 앱 실행 설정
app.js 파일의 ```module.exports = app;``` 뒤에 다음 코드를 추가한다.
```node
app.set('port', process.env.PORT || 3000);    // 포트 세팅
var server = app.listen(app.get('port'), function() {
    console.log('Express server listening on port ' + server.address().port);    // 연결 출력
});
```
다음으로 package.js 파일의 "scripts"의 "start" 프로퍼티를 "node app.js"로 바꿔준다.<br>
이렇게 하면 프로젝트 실행과 동시에 ```node app.js```를 한 것과 같은 효과를 얻는다.

<br>

## 2. Twitter Bootstrap 적용
### (1) 프로젝트에 포함시키기
partials 폴더 안에 stylesheet.ejs 파일을 만들고 다음과 같은 코드를 추가해준다.<br>
(해당 코드들은 버전에 따라 차이가 있을 수 있으므로 http://getbootstrap.com/docs/4.0/getting-started/introduction/ 에서 확인)

```html
<link rel='stylesheet' href='/stylesheets/style.css' />
<!-- Bootstrap for CSS files -->
<link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/4.0.0/css/bootstrap.min.css" integrity="sha384-Gn5384xqQ1aoWXA+058RXPxPg6fy4IWvTNh0E263XmFcJlSAwiGgFAW/dAiS6JXm" crossorigin="anonymous">
```
같은 방식으로 javascript.ejs 파일을 만들고 다음과 같은 코드를 추가한다.
```html
<!-- Bootstrap for JS files -->
<script src="https://code.jquery.com/jquery-3.2.1.slim.min.js" integrity="sha384-KJ3o2DKtIkvYIK3UENzmM7KCkRr/rE9/Qpg6aAZGJwFDMVNA/GpGFF93hXpG5KkN" crossorigin="anonymous"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/popper.js/1.12.9/umd/popper.min.js" integrity="sha384-ApNbgh9B+Y1QKtv3Rn7W3mgPxhU9K/ScQsAP7hUibX39j7fakFPskvXusvfa0b4Q" crossorigin="anonymous"></script>
<script src="https://maxcdn.bootstrapcdn.com/bootstrap/4.0.0/js/bootstrap.min.js" integrity="sha384-JZR6Spejh4U02d8jOt6vLEHfe/JQGiRRSQQxSfFWpi1MquVdAyjUar5+76PVCmYl" crossorigin="anonymous"></script>
```

### (2) 페이지 틀 만들기
