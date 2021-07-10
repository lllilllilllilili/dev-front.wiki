[`following by Airbnb`](https://airbnb.io/javascript/react/)

## Naming

Extension : React Component를 작성하는데 `.jsx` 를 사용한다.

File Name : PascalCase를 작성합니다. E.g) `ReservationCard.jsx`

Reference Naming : React Component 명 작성할 때는 PascalCase, instance 만들 때는 camelCase로 작성한다. 

eslint : [`react/jsx-pascal-case`](https://github.com/yannickcr/eslint-plugin-react/blob/master/docs/rules/jsx-pascal-case.md)

```javascript
// bad
import reservationCard from './ReservationCard';

// good
import ReservationCard from './ReservationCard';

// bad
const ReservationItem = <ReservationCard />;

// good
const reservationItem = <ReservationCard />;
```

Component Naming : filename을 component name으로 사용합니다.
```javascript
// bad
import Footer from './Footer/Footer';

// bad
import Footer from './Footer/index';

// good
import Footer from './Footer';
```

Higher-order(고차함수) Component Naming : Functional Programming에서 많이 사용하는 고차함수 (즉, Higher-Order Function)을 사용하여 전달하고 싶은 component의 이름을 `displayName`에 전달한다. 

예를 들어서 higher-order component인 `withFoo()` 가 있다고 할 때 `Bar` component를 전달하고 싶으면 `displayName`은 `withFoo(Bar)`가 된다.

왜 이렇게 사용하는 것일까? HOF `(Higher-order function)`으로 사용되는 함수형 프로그래밍은 유연하고 반복을 줄일 수 있는 코드를 작성할 수 있다. 핵심이 되는 `displayName`으로 개발자들이 에러가 발생할 때 메시지로 활용할 수 있으며 이 값을 확인해봄으로써 어떤일이 일어나고 있는지 명확히 할 수 있다는 장점이 있다. 

```javascript
// bad
export default function withFoo(WrappedComponent) {
  return function WithFoo(props) {
    return <WrappedComponent {...props} foo />;
  }
}

// good
export default function withFoo(WrappedComponent) {
  function WithFoo(props) {
    return <WrappedComponent {...props} foo />;
  }

  const wrappedComponentName = WrappedComponent.displayName
    || WrappedComponent.name
    || 'Component';

  WithFoo.displayName = `withFoo(${wrappedComponentName})`;
  return WithFoo;
}
```

Props Naming : DOM component prop 이름을 되도록 피하세요. 가장 흔하게 사용할 수 있는 `style`, `className`을 app의 subnet으로 전달할 때 가독성이 떨어질 수 있고 버그가 일어날 수 도 있습니다. 

```javascript
// bad
<MyComponent style="fancy" />

// bad
<MyComponent className="fancy" />

// good
<MyComponent variant="fancy" />
```