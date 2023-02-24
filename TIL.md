## React Testing Library

### [Bug] pattern을 인지하지 못함

input 태그의 pattern 속성이 제대로 동작하지 않는 문제를 확인. pattern을 만족하지 못하는 경우에도 폼을 제출할 수 있음.

```js
<form className="guess-input-wrapper" onSubmit={handleSubmit} >
  <label htmlFor="guess-input">Enter guess:</label>
  <input
    id="guess-input"
    type="text"
    pattern="[a-zA-Z]{5,}"
    title="Must be longer than 5 characters"
    value={guess}
    onChange={handleChange}     
  />
</form>
``` 

다음과 같이 버튼을 추가하면 pattern을 보완할 수 있음.

```js
<button className="visually-hidden" type='submit' disabled={disabled}></button>
```

### toHaveClass를 사용해도 될까?
className에 대한 테스트는 깨지기 쉽습니다. 하지만 어떤 상태의 전환을 나타내는 경우 이 방법을 사용하는 것이 유용할 수 있습니다.
