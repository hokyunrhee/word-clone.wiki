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

### [Mocking ES Modules](https://jestjs.io/docs/manual-mocks#using-with-es-module-imports)

테스트하는 코드가 의존하고 있는 모듈을 모의 모듈로 대체하기 위해서는
모듈 사용 이전에 모듈을 모의해야 합니다. 그렇기 때문에 Jest는 `jest.mock` 호출을 imports 이전으로 끌어올립니다.

> 대부분의 경우는 test suite 이전에 모듈을 mocking하는 것으로 충분합니다. 만약 test suite 내부에서 `jest.mock`호출하여 모듈을 모의한다면 모듈 import는 반드시 모의 이후이어야 합니다.

예시

```js
jest.mock("next/router", () => ({
  useRouter: jest.fn(),
}))

import { useRouter } from "next/router"

describe("Test suite", () => {
  it("should", () => {
    const push = jest.fn()

    // code

    expect(push).toHaveBeenCalledWith("/path")
  })
})
```

## CSS

### flex items을 동일한 크기로 만드는 방법

flex items의 기본 크기를 0으로 만들면 된다.

```html
<div class="flex-container">
  <div class="flex-item">item</div>
  <div class="flex-item">item</div>
  <div class="flex-item">item</div>
  <div class="flex-item">item</div>
</div>
```

```css
.flex-container {
  display: flex;
}

.flex-item {
  flex: 1 1 0;
}
```
그 동안 `width: 100%` 등의 다른 방법을 사용했었는데, 더 좋은 방법이 있었다. 참고로 flex의 기본 값은 `0 1 auto`이며 차례대로 grow, shrink, basis이다.

## Javascript

### Array.prototype.every()

빈 배열은 항상 `true`를 반환한다.

[링크](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/every#description)

### Array.prototype.reduce()

초기값이 주어진 경우 빈 배열은 callback 함수를 호출하지 않고 초기값을 반환한다. 초기값이 주어지지 않았다면 error가 발생한다.

[링크](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/reduce#edge_cases)

## HTML

### HTMLElement.dataset

`dataset`은 읽기 전용 속성으로 요소의 사용자 지정 데이터 속성(data-*)에 대한 읽기/쓰기가 가능하다.

까맣게 까먹고 `HTMLElement.getAttribute()`를 사용하고는 했는데 그럴 필요가 없었다.