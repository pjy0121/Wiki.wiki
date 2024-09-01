* [React란?](#react란)
  * [React의 장점](#react의-장점)
  * [React의 단점](#react의-단점)
  * [주요 특징](#주요-특징)

* [React의 기본 개념](#react의-기본-개념)
   * [SPA (Single Page Application)](#spa-single-page-application)
   * [Virtual DOM](#virtual-dom)
   * [컴포넌트와 props](#컴포넌트와-props)
   * [JSX (JavaScript Xml)](#jsx-javascript-xml)

* [React 프로그래밍](#react-프로그래밍)
   * [조건부 렌더링](#조건부-렌더링)

* [hook을 이용한 생명주기 관리](#hook을-이용한-생명주기-관리)
   * [state와 useState hook](#state와-usestate-hook)
   * [useEffect hook](#useeffect-hook)

* [React의 성능 최적화](#react의-성능-최적화)
   * [React.memo](#reactmemo)
   * [useMemo hook](#usememo-hook)
   * [useCallback hook](#usecallback-hook)

* [컴포넌트 간 통신](#컴포넌트-간-통신)
   * [Context](#context)
   * [Redux](#redux)

* ⭕ Issues
   * [javascript와 DOM](#-javascript와-dom)
   * [Virtual DOM보다 Svelte](#-virtual-dom보다-svelte)
   * [context를 사용할 때 주의할 점](#-context를-사용할-때-주의할-점)


## React란?
"A JavaScript library for building user interfaces"

Meta에서 2013년에 오픈소스로 공개한 front-end javascript 라이브러리.<br>
반응형 웹 애플리케이션(SPA)을 만드는 데 특화되어 있다.

**Most used web frameworks among developers worldwide, as of 2024**<br>
![image](https://github.com/user-attachments/assets/0b9b600f-e215-468c-8343-2bdc992bcd21)<br>
(출처 : https://www.statista.com/markets/418/topic/484/software/#overview)

### React의 장점
- 재사용성이 높다 (컴포넌트)<br>
- 빠르다 (Virtual DOM)<br>
- 파워풀한 라이브러리와 디버깅 능력 (Redux 등)<br>
- javascript와 HTML 파일을 따로 관리할 필요가 없다 (jsx)<br>
- 활발한 업데이트, 커뮤니티 (Meta)<br>
- React Native를 이용한 앱 개발이 가능하다

### React의 단점
- 어렵다 (모르면 코드를 이해할 수조차 없다)<br>
- SPA에 특화되어 있다

### 주요 특징
- Virtual DOM : 실제 DOM과 비교하여 변경된 부분만 업데이트해 성능을 최적화한다.
- 컴포넌트 기반 구조 : UI를 독립적인 컴포넌트로 나누어 재사용성과 유지보수성을 높인다.
- 단방향 데이터 흐름 : 데이터는 부모에서 자식으로만 흐른다. 데이터 흐름을 추적하고 디버깅하기 쉽다.


## React의 기본 개념

### SPA (Single Page Application)
: 단일 HTML 페이지로 구성된 애플리케이션. 페이지를 새로고침하지 않고 로드하는 정보를 바꿔가며 다양한 화면을 제공할 수 있다. 서버에서 HTML 페이지를 받아오지 않고 화면 렌더링을 로컬에서 즉시 생성하므로 사용자와의 상호작용에 빠르게 반응하며, 페이지 로딩 속도가 빨라진다.

### ⭕ javascript와 DOM

   #### (1) 동적인 기능의 필요성
   웹 페이지는 본래 정적 문서로, 사용자가 페이지를 요청할 때마다 서버에서 새로운 HTML 문서를 받아와서 보여주는 방식이었다.<br>
   그러나 사용자와의 상호작용이나 실시간 업데이트를 처리하기 위해 동적인 기능이 필요해졌다.

   #### (2) javascript와 DOM의 등장
   - javascript : 웹 페이지의 동적인 동작을 구현하고자 클라이언트 측에서 실행되는 프로그래밍 언어.<br>이를 이용해 페이지의 콘텐츠를 실시간으로 업데이트하거나 사용자와의 상호작용에 반응할 수 있다.
   - DOM(Document Object Model) : 웹 페이지(HTML/XML 문서)를 트리 구조로 표현하여 프로그래밍 언어로 조작 가능하도록 해주는 프로그래밍 인터페이스.<br>웹 브라우저가 문서의 요소들(태그, 속성, 텍스트 등)을 객체의 트리 구조로 표현하고, javascript로 이 객체들을 조작하여 웹 페이지를 변경한다.

   **DOM 트리**<br>
   ![image](https://github.com/user-attachments/assets/33ec4934-c5eb-455f-8a28-a664583a31e6)<br>
   (출처 : https://www.chameleongame.com/2024/01/html-dom.html)

   #### (3) DOM의 표준화
   초기 웹 브라우저들은 자신들만의 DOM을 통해 웹 페이지를 해석하고 조작했지만,<br>
   웹 기술의 발전에 따라 W3C와 WHATWG에서 공동으로 [DOM 표준](https://dom.spec.whatwg.org/)을 지속적으로 업데이트 하고 있다.<br>

### Virtual DOM
- 실제 DOM : 브라우저에서 실제로 렌더링되는 DOM 트리. 전체 DOM을 다시 렌더링하는 것은 비용이 크고 성능이 저하될 수 있다.
- Virtual DOM : 메모리에 존재하는 가상의 DOM 트리. React는 가상의 DOM을 실제 DOM과 비교하고 변경된 부분만 업데이트하여 렌더링 영역을 줄이는 방식으로 성능을 개선한다.

**Virtual DOM**<br>
![image](https://github.com/user-attachments/assets/9943b6f5-5386-4022-9d6e-c28f4a4ee1e4)<br>
(출처 : https://www.simplilearn.com/ice9/free_resources_article_thumb/Virtual_DOM.PNG)

### ⭕ Virtual DOM보다 Svelte
   Svelte에서는 컴파일 타임에 어플리케이션의 컴포넌트와 상태를 분석하여 DOM 변경을 최소화하는 코드를 생성하고 런타임에는 DOM을 직접 업데이트하는 방식으로 Virtual DOM(혹은 Angular의 incremental DOM 등)을 쓰는 것보다 빠르게 웹 페이지를 업데이트하는 방법을 사용함.<br>
   (참고 : [Virtual DOM is pure overhead](https://svelte.dev/blog/virtual-dom-is-pure-overhead#Where_does_the_overhead_come_from))

### 컴포넌트와 props
- 컴포넌트 : React에서 UI를 구성하는 기본 단위. 컴포넌트를 이용하여 사용자 정의 태그를 만들어 재사용 할 수 있다.
- props : 부모 컴포넌트에서 자식 컴포넌트로 전달되는 readonly 데이터. props가 변경되면 React는 기본적으로 해당 컴포넌트와 그 자식 컴포넌트들을 다시 렌더링한다.

```js
import React from 'react';

/* 컴포넌트 정의 및 export */
const Pokemon = (props) => {
  return <h1>Hello, {props.name}</h1>;
};

// 또는 다음과 같이 표현 가능
const Pokemon = ({ name }) => {
  return <h1>Hello, {name}</h1>;
};

export default Pokemon;

/* 사용 부분 */
<Pokemon name="Pikachu" />
```

### JSX (JavaScript Xml)
: javascript 코드 내에서 사용할 수 있는 HTML 태그로, 컴파일러에 의해 javascript로 변환된다.

```js
const Pokemon = (props) => {
  return <h1 className="greeting">Hello, {props.name}</h1>;
};

// jsx 없이도 같은 기능 수행 가능함
const Pokemon = (props) => {
    return React.createElement('h1', { className: 'greeting' }, 'Hello, ', props.name);
};
```

## React 프로그래밍

### 조건부 렌더링
: 특정 조건에 따라 컴포넌트를 렌더링하거나 숨기는 것

```js
true && expression     // 결과가 expression의 값이 됨(jsx일 경우 렌더링됨)
false && expression    // 결과가 반드시 false가 되므로 expression이 평가되지 않음
true || expression     // 결과가 반드시 true가 되므로 expression이 평가되지 않음
false || expression    // 결과가 expression의 값이 됨(jsx일 경우 렌더링됨)
```

다음 두 가지 방식을 가장 많이 사용한다.
```js
{ condition && 렌더링될 컴포넌트 }    // condition이 true일 경우 렌더링됨
{ condition || 렌더링될 컴포넌트 }    // condition이 false일 경우 렌더링됨
```

ex)
```js
import React from 'react';
import PowerUpUI from './PowerUpUI';

const Pokemon = (props) => {
  const { level, name } = props;

  // level이 0 이하일 때는 아무 것도 렌더링하지 않음
  if (level <= 0) return null;

  return (
    <div>
      {/* props.name의 존재 여부에 따른 조건부 렌더링 */}
      {name ? (
        <h1>Hello, {name}</h1>
      ) : (
        <p>???</p>
      )}

      {/* level이 5 이상일 때 PowerUpUI를 렌더링 */}
      {level >= 5 && <PowerUpUI />}
    </div>
  );
};

export default Pokemon;
```

## hook을 이용한 생명주기 관리
- hook : 함수형 컴포넌트에서 상태와 생명주기(Life Cycle) 관리 기능을 사용할 수 있게 해주는 API.<br>
의존성 배열이 있는 hook들은 배열에 명시된 값들이 변할 때만 동작하며, 의존성 배열이 빈 배열([])일 경우 컴포넌트 마운트 시에만, 의존성 배열을 생략할 경우 컴포넌트 마운트 시점과 매 렌더링 시 모두 동작한다.

### state와 useState hook
- state : 컴포넌트 내부에서 관리되는 데이터. state가 변경되면 React는 해당 컴포넌트와 그 자식 컴포넌트들을 다시 렌더링한다.
- useState hook : 함수형 컴포넌트에서 상태를 관리할 수 있게 해주는 hook으로, 상태 변수와 이를 갱신하는 함수를 반환한다.

```js
import React, { useState } from 'react';

const Pokemon = () => {
  const [exp, setExp] = useState(0);    // 상태와 set 함수 반환 (초기값은 0)

  return (
    <div>
      <h1>exp : {exp}</h1>
      <button onClick={() => setExp(exp + 1)}>Feed</button>
    </div>
  );
};

export default Pokemon;
```

### useEffect hook
: 의존성 배열에 명시된 값들이 변경된 후에 실행될 사이드 이펙트를 관리하는 hook.<br>
clean up 함수를 통해 컴포넌트가 언마운트될 때 실행되는 코드를 지정할 수도 있다.

**[의존성 배열에 따른 동작]**<br>
의존성 배열 | 동작
|:-----:|:--------:|
빈 배열([]) | 컴포넌트가 처음 마운트될 때만 실행되며, 컴포넌트가 업데이트되거나 다시 렌더링될 때는 실행되지 않는다. data fetch, 타이머 설정 등에 주로 사용된다.
[dependencies] | 의존성 배열에 담은 변수들이 변경될 때마다 실행된다. state 갱신 함수나 변하지 않는 참조를 의존성 배열에 넣으면 불필요한 호출이 생길 수 있으므로 피하는 게 좋다.
생략할 경우 | 컴포넌트 마운트 시점과 매 렌더링 후에 실행됨. 즉 state가 변하거나 props가 변하면 항상 실행된다.

```js
import React, { useState, useEffect } from 'react';

const Pokemon = () => {
  const [exp, setExp] = useState(0);

  // 컴포넌트 마운트 이후 1초에 1씩 증가
  useEffect(() => {
    const interval = setInterval(() => {
      setExp(prevExp => prevExp + 1);
    }, 1000);
    return () => clearInterval(interval);    // clean up 함수(컴포넌트 언마운트 시 초기화)
  }, []);    // 의존성 배열이 []이므로 처음 마운트 시에만 실행됨

  return <h1>exp : {exp}</h1>;
};

export default Pokemon;
```


## React의 성능 최적화

### React.memo
: 함수형 컴포넌트의 성능을 최적화하기 위해 사용되는 컴포넌트. 컴포넌트가 받는 props가 변경되지 않으면 렌더링을 생략한다.<br>
기본적으로 얕은 비교(shallow comparison)를 수행하며, 첫 번째 인자로 메모이제이션할 컴포넌트를, 두 번째 인자로 사용자 정의 비교 함수를 받는다.

ex)
```js
import React from 'react';

const PokemonInventory = React.memo(
  ({ pokemons }) => {
    return (
      <div>
        <h2>Pokemon Inventory</h2>
        {pokemons?.length > 0 ? (
          <ul>
            {pokemons?.map((pokemon, index) => (
              <li key={index}>{pokemon.name}</li>
            ))}
          </ul>
        ) : (
          <p>Empty</p>
        )}
      </div>
    );
  },
  (prevProps, nextProps) => {   // 사용자 정의 비교 함수
    return prevProps.pokemons?.length === nextProps.pokemons?.length;
  }
);

export default PokemonInventory;
```

### useMemo hook
: 의존성 배열에 명시된 값들이 변경될 때만 연산(콜백 함수)을 수행하여 성능을 최적화하는 hook

**[의존성 배열에 따른 동작]**<br>
의존성 배열 | 동작
|:-----:|:--------:|
빈 배열([]) | 컴포넌트가 처음 마운트될 때만 연산을 수행하고, 이 값을 메모이제이션한다. 이후 컴포넌트가 다시 렌더링되더라도 콜백 함수는 다시 실행되지 않으며, 이전에 메모이제이션된 값을 반환한다. 즉, 최초에 한 번만 복잡한 계산을 한 뒤 값을 유지하고 싶을 때 사용한다.
[dependencies] | 의존성 배열에 담은 변수들이 변경될 때마다 실행된다.
<s>생략할 경우</s> | 컴포넌트가 렌더링될 때마다 콜백 함수를 실행하여 새로운 값을 계산하므로 메모이제이션의 이점을 누릴 수 없다.

ex)
```js
import React, { useMemo } from 'react';

const PokemonInventory = React.memo(
  ({ pokemons }) => {
    // level의 총합 메모이제이션
    const totalLevel = useMemo(() => {
      return pokemons.reduce((sum, pokemon) => sum + pokemon.level, 0);
    }, [pokemons]); // pokemons 배열이 변경될 때만 연산

    return (
      <div>
        <h2>Pokemon Inventory</h2>
        <p>Total Level : {totalLevel}</p>    {/* level 총합 표시 부분 */}
        {pokemons.length === 0 ? (
          <p>Empty</p>
        ) : (
          <ul>
            {pokemons.map((pokemon, index) => (
              <li key={index}>{pokemon.name}</li>
            ))}
          </ul>
        )}
      </div>
    );
  },
  (prevProps, nextProps) => {
    return prevProps.pokemons.length === nextProps.pokemons.length;
  }
);

export default PokemonInventory;
```

### useCallback hook
: 함수를 메모이제이션하여 동일한 참조를 유지하게 하는 hook. 의존성 배열에 명시된 값들이 변경될 때만 함수를 재생성한다.

**[의존성 배열에 따른 동작]**<br>
의존성 배열 | 동작
|:-----:|:--------:|
빈 배열([]) | 컴포넌트가 처음 마운트될 때만 콜백 함수를 생성한다. 이후에는 동일한 함수 참조를 반환한다.
[dependencies] | 의존성 배열에 담은 변수들이 변경될 때마다 실행된다.
<s>생략할 경우</s> | 컴포넌트가 렌더링될 때마다 새로운 함수 참조가 생성되므로 메모이제이션의 이점을 누릴 수 없다.

```js
import React, { useCallback } from 'react';

const Pokemon = ({ onEvolve }) => {
  // onEvolve prop이 바뀌지 않는 한 동일한 참조를 return
  const onEvolveButtonClicked = useCallback(() => {
    onEvolve();
  }, [onEvolve]);

  return <button onClick={onEvolveButtonClicked}>Evolve</button>;
};

export default Pokemon;
```

### Code Splitting
애플리케이션의 자바스크립트 코드가 너무 크면 초기 로딩 시간이 길어진다. 애플리케이션의 코드를 여러 개의 청크로 나누는 Code Splitting을 하면 필요한 부분만 로드하여 초기 로딩 시간이 줄어들고 실제 필요한 부분만 빠르게 로드할 수 있다.

다음 기능들을 이용하여 지연 로딩을 구현할 수 있다.
- React.lazy: 동적으로 컴포넌트를 로드한다. import() 함수로 컴포넌트를 비동기적으로 가져온다.
- Suspense: 로딩 중에 보여줄 fallback UI를 지정한다. LazyComponent가 로드될 때까지 "Loading..." 메시지가 표시된다.

ex)
```js
import React, { Suspense, lazy } from 'react';

// Lazy loading of the component
const LazyComponent = lazy(() => import('./LazyComponent'));

function App() {
  return (
    <Suspense fallback={<div>Loading...</div>}>
      <LazyComponent />
    </Suspense>
  );
}
```

## 컴포넌트 간 통신

### Context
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

### Redux
: 전역 상태 관리 라이브러리. 상태를 하나의 중앙 저장소에서 관리하고, 액션을 통해 상태를 변경한다.

```js
// store.js
import { createStore } from 'redux';

function reducer(state = { count: 0 }, action) {
  switch (action.type) {
    case 'INCREMENT':
      return { count: state.count + 1 };
    default:
      return state;
  }
}

const store = createStore(reducer);    // store 생성
export default store;

// Counter.js
import React from 'react';
import { useSelector, useDispatch } from 'react-redux';

function Counter() {
  const count = useSelector(state => state.count);    // store로부터 상태를 가져옴
  const dispatch = useDispatch();

  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={() => dispatch({ type: 'INCREMENT' })}>Increment</button>    // action을 store로 dispatch
    </div>
  );
}
```
