## Strict Mode
StrictMode는 애플리케이션 내의 잠재적인 문제를 알아내기 위한 도구입니다. 
Header와 Footer 컴포넌트는 Strict 모드 검사가 이루어지지 않습니다. 하지만, ComponentOne과 ComponentTwo는 각각의 자손까지 검사가 이루어집니다.
```javascript
import React from 'react';

function ExampleApplication() {
  return (
    <div>
      <Header />
      <React.StrictMode>
        <div>
          <ComponentOne />
          <ComponentTwo />
        </div>
      </React.StrictMode>
      <Footer />
    </div>
  );
}
```

## React Fragments
리액트에서는 하나의 컴포넌트가 여러 개의 엘리먼트를 반환합니다. 리액트를 사용하기 위한 문법으로 JSX를 사용할 때 return문 안에서는 반드시 하나의 최상위 태그가 존재해야 합니다. 이는 React가 하나의 컴포넌트만을 리턴할 수 있기 때문입니다. 
`Fragments`를 사용하는 이유는 의미없는 `div` 태그를 쓰는것보다 좋다고는 하는데...
```javascript
function Glossary(props) {
  return (
    <dl>
      {props.items.map(item => (
        // React는 `key`가 없으면 key warning을 발생합니다.
        <React.Fragment key={item.id}>
          <dt>{item.term}</dt>
          <dd>{item.description}</dd>
        </React.Fragment>
      ))}
    </dl>
  );
}
```
## useState
`useState`함수는 하나의 상태 값만 관리할 수 있습니다. 

## useEffect
`componentDidMount`와 `componentDidUpdate`를 합친 형태입니다. 즉, 리액트 컴포넌트가 렌더링될 때마다 특정 작업을 수행하도록 설정할 수 있는 Hook 입니다. 

특히, `Mount`되는 시점에서만 render 시키고 싶을 때는 아래와 같이 코드를 작성합니다.
```javascript
useEffect(()=>{
   console.log('마운트될 때만 실행됩니다.');
},[]);
```

또, 특정 값을 업데이트 해주고 싶을 때 아래와 같이 사용합니다.
```javascript 
useEffect(()=>{
   console.log(name);
}, [name]);
```
```javascript
useEffect(()=>{
   //현재 2번째 인자에 name이 들어가 있어 업데이트 시 변경되는 부분이 있지만, [] 을 주게 되면 업데이트가 이루어지지 않습니다.
   return() => {
      //unmount 되는 시점에서 반환됩니다.
   }
}, [name]);
```

