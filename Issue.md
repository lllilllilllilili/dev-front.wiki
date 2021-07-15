## 과제3
### ForwardRef
forwardRef는 reference를 전달해주는 기능을 한다. 내부에 있는 DOM에 접근할 경우에는 크게 문제가 없지만 child component 내부에 있는 DOM에 접근하려면 forwardRef를 통해 전달할 수 있다. 하지만, `ref`를 참조하는 `FormControl` 입장에서는 부모가 자신에게 `ref Object`를 넘겼는지 알 수 없다. 만약 깜빡하고 App에서 `ref`를 넘기지 않았다면 버튼을 클릭했을 때 `input`이 있더라도 `ref`자체가 `null`로 넘어와 에러가 일어나게 된다. 
```javascript
const FormControl = React.forwardRef((props, ref) => {
 return (
  <div className="form-control">
    <input type="text" ref={ref} />
    <button
     onClick={() => {
      ref.current.focus();
     }}>
     focus
    </button>
  </div>
 );
})
const App = () => {
 const inputRef = React.useRef();
 return (
  <div className="App">
    <FormControl ref={inputRef} />
  </div>
 );
}
```

그렇다면 부모가 `ref`를 넘겼을 때는 `ref`로 아니면 자신이 스스로 `ref`를 만들어 생성해야하므로 우리는 다음과 같은 코드를 생각할 수 있다.
```javascript
const FormControl = React.forwardRef((props, ref) => {
 // store Ref
const tempRef = useRef();
const [inputRef, setInputRef] = useState(ref || tempRef);
 return (
  <div className="form-control">
    <input type="text" ref={inputRef} />
    <button
     onClick={() => {
      inputRef.current.focus();
     }}>
     focus
    </button>
  </div>
 );
})
```

### useImperativeHandle
`useImperativeHandle`를 쓰게 되면 아래와 같이 쓰게 된다. 즉, 부모에게 꼭 자식의 실제 `reference`를 보내지 않고 우리가 원하는 일종의 `proxy reference`를 보내는게 가능해진다. 
```javascript
const FormControl = React.forwardRef((props, ref) => {
 const inputRef = useRef(null || ref);
 // useImperativeHandle 은 reference를 맵핑한다.
 useImperativeHandle(ref, () => inputRef.current);
 return (
  <div className="form-control">
    <input type="text" ref={inputRef} />
    <button
     onClick={() => {
      inputRef.current.focus();
     }}>
     focus
    </button>
  </div>
 );
})
```

React 공식 홈페이지에서는 아래와 같이 설명하고 있다.

_**useImperativeHandle customizes the instance value that is exposed to parent components when using ref. As always, imperative code using refs should be avoided in most cases. useImperativeHandle should be used with forwardRef.**_

부모에게 자식의 메서드를 넘겨야 하는 상황이 발생 할때 `useImperativeHandle`는 유용하게 사용된다.

## 컴포넌트 로컬 변수
컴포넌트 로컬 변수를 사용해야 할 때도 `useRef`를 활용할 수 있습니다. 

여기서 로컬 변수는 렌더링과 상관없이 바뀔 수 있는 값을 의미합니다. 