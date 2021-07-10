## element
element.id 는 element의 id 속성을 참조하고, element.dataset.id는 element의 사용자 정의 속성인 data 속성 중 id를 참조합니다.

```html
<div id="user" data-id="1234567890" data-user="johndoe" data-date-of-birth>John Doe</div>
<script>
  const el = document.querySelector('#user');

  // el.id === 'user'
  // el.dataset.id === '1234567890'
  // el.dataset.user === 'johndoe'
  // el.dataset.dateOfBirth === ''
</script>
```

html 데이터 속성 관련 가이드 참고하시면 좋을 것 같습니다.
https://developer.mozilla.org/ko/docs/Web/API/HTMLOrForeignElement/dataset
https://developer.mozilla.org/ko/docs/Learn/HTML/Howto/Use_data_attributes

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
