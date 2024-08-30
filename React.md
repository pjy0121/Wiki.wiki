* [리액트를 쓰는 이유](#리액트를-쓰는-이유)
* [컴포넌트 간 통신](#컴포넌트-간-통신)
   * [Context](#context)

* ⭕ Issues
   * [DOM이란?](#-dom-이란)
   * [context를 사용할 때 주의할 점](#-context를-사용할-때-주의할-점)


## React란?
"A JavaScript library for building user interfaces"

Meta에서 2013년에 오픈소스로 공개한 front-end javascript 라이브러리.
반응형 웹 애플리케이션(SPA)을 만드는 데 특화되어 있다.

### 리액트의 장점
>  (1) 재사용성이 높다 (컴포넌트)<br>
   (2) 빠르다 (Virtual DOM)<br>
   (3) 파워풀한 라이브러리와 디버깅 능력 (Redux 등)<br>
   (4) javascript와 HTML 파일을 따로 관리할 필요가 없다 (jsx)<br>
   (5) 활발한 업데이트, 커뮤니티 (Meta)<br>
   (6) React Native를 이용한 앱 개발이 가능하다

### 리액트의 단점
>  (1) 어렵다 (모르면 코드를 이해할 수조차 없다)<br>
   (2) SPA에 특화되어 있다

### 주요 특징
- Virtual DOM: 실제 DOM과 비교하여 변경된 부분만 업데이트해 성능을 최적화한다.
- 컴포넌트 기반 구조: UI를 독립적인 컴포넌트로 나누어 재사용성과 유지보수성을 높인다.
- 단방향 데이터 흐름: 데이터는 부모에서 자식으로만 흐른다. 데이터 흐름을 추적하고 디버깅하기 쉽다.

2. 리액트의 기본 개념
### Virtual DOM
⭕ DOM이란?
실제 DOM: 브라우저에서 실제로 렌더링되는 DOM 트리. 전체 DOM을 다시 렌더링하는 것은 비용이 크고 성능이 저하될 수 있다.
Virtual DOM: 메모리에 존재하는 가상의 DOM 트리. 리액트는 가상 DOM을 사용해 실제 DOM과 비교하고, 변경된 부분만 업데이트한다. 전체 DOM을 다시 렌더링하는 대신 변경된 부분만 업데이트하여 성능을 개선한다.

### 컴포넌트와 props
컴포넌트: UI를 구성하는 기본 단위. HTML과 JavaScript를 함께 사용하며 재사용 가능하다
Props: 부모 컴포넌트에서 자식 컴포넌트로 전달되는 readonly 데이터

```js
/* 컴포넌트 정의 및 export */
const Pokemon = (props) => {
  return <h1>Hello, {props.name}!</h1>;
}

export default Pokemon;

/* 사용 부분 */
<Pokemon name="Pikachu" />
```


### JSX
JSX: JavaScript XML. JavaScript 코드 내에서 HTML 태그를 사용할 수 있게 해준다. JSX는 컴파일러에 의해 JavaScript로 변환된다.

```
const element = <h1>Hello, world!</h1>;
```


### Redux

### React vs Javascript



## 리액트의 특징
### SPA(Single Page Application)

### state와 생명주기
상태가 변하면 해당 상태를 참조하는 모든 컴포넌트가 자동으로 갱신된다.

### hook

### 조건부 렌더링
(1) 엘리먼트 변수

(2) 인라인 렌더링

## 컴포넌트 간 통신

#### Context
컴포넌트 트리 전체에 데이터를 제공하기 위해 사용하는 구조. props를 전달하지 않고도 하위 컴포넌트에 데이터를 전달할 수 있는 방법으로, 여러 단계에 걸쳐 props를 전달해야 하는 상황에 주로 쓰인다.<br>
ex) 로그인 정보, UI 테마, Locale 정보 등

Context 값(value로 전달한 데이터)이 바뀔 때마다 이 값을 사용하는 consumer 컴포넌트들이 다시 렌더링된다. 즉, consumer들은 Context를 구독하고 있는 것이다.<br>
각각의 consumer는 가장 가까이에 있는 상위 레벨의 Provider로부터 값을 받아오게 되고, 없을 경우 context 생성 시 넣어준 default 값이 사용된다. Provider 컴포넌트를 중첩하여 여러 종류의 Context 데이터를 전달할 수도 있다.

- 사용 방법<br>
> (1) createContext로 context를 선언한다.<br>
> (2) 데이터를 전달하는 쪽에서 데이터를 담은 Provider 컴포넌트를 사용하여 컴포넌트 트리를 만든다.<br>
> (3) 자식 컴포넌트에서 useContext Hook 또는 Consumer 컴포넌트를 사용하여 값을 사용한다.

ex)
```js
import React, { createContext, useState } from 'react';

// Context 생성
const ThemeContext = createContext();
ThemeContext.displayName = 'Context - Theme';    // 개발자 도구에 표시되는 이름

function App() {
  const [theme, setTheme] = useState('light');

  // Provider 컴포넌트를 이용한 데이터 전달
  return (
    <ThemeContext.Provider value={theme}>
      <Toolbar />
    </ThemeContext.Provider>
  );
}

function Toolbar() {
  return (
    <div>
      <ThemedButton />
    </div>
  );
}

function ThemedButton() {
  // useContext Hook 사용 시
  const theme = React.useContext(ThemeContext);
  return <button style={{ background: theme === 'light' ? '#fff' : '#333' }}>Theme</button>;

  // Consumer 컴포넌트 사용 시
  <ThemeContext.Consumer>
    {(theme) => (
      <button style={{ background: theme === 'light' ? '#fff' : '#333' }}>
        Theme: {theme}
      </button>
    )}
  </ThemeContext.Consumer>
}
```

### ⭕ context를 사용할 때 주의할 점
Provider의 value에 값을 직접 넣지 말고 state로 관리하는 값을 넣는 것이 좋다.<br>
만약 값을 직접 넣을 경우 컴포넌트가 다시 렌더링될 때마다 값에 해당하는 객체가 새로 생성되어 하위 컴포넌트들이 불필요하게 다시 렌더링된다.

- Bad Case
   ```js
   ...

   return (
     <ThemeContext.Provider value={{color: 'light'}}>  {/* 렌더링 될 때마다 {color: 'light'} 라는 객체가 다시 생김 */}
       <Toolbar />
     </ThemeContext.Provider>
   );
   ```

- Good Case
   ```js
   ...

   const [theme, setTheme] = useState({color: 'light'});

   ...

   return (
     <ThemeContext.Provider value={theme}>    {/* state 값을 전달 */}
       <Toolbar />
     </ThemeContext.Provider>
   );
   ```

