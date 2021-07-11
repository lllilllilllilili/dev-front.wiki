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
