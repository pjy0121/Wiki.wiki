### 1. 프로젝트에 포함시키기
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

### 2. 페이지 틀 만들기
