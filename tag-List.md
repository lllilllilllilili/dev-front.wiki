## input tag
HTML <input> name, value 속성은 명시에 두게 되면 Javascript에서 element를 참조하는데 사용될 수 있습니다. 
```html
<input name="name" value={username}> 
```

e.g)
input에서 name으로 지정된 부분을 `e.target.name` 으로 찾아갑니다.
```javascript
const onChange = (e) => {
    setTimeout(() => console.log(e), 500);
    const nextForm = {
      ...form, // 기존의 form 내용을 이 자리에 복사 한 뒤
      [e.target.name]: e.target.value, // 원하는 값을 덮어씌우기
    };
    setForm(nextForm);
  };
```
