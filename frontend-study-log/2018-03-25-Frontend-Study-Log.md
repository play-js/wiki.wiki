<!-- TOC -->

- [1. 질문](#1-질문)
  - [1.1. 배열 setState할 때 newState 변수 사용하는 이유](#11-배열-setstate할-때-newstate-변수-사용하는-이유)
    - [1.1.1. constructor에서 class 멤버변수 사용](#111-constructor에서-class-멤버변수-사용)
    - [1.1.2. method에서 변수 사용](#112-method에서-변수-사용)
  - [1.2. React Private Method](#12-react-private-method)
  - [1.3. Class Local Variable](#13-class-local-variable)

<!-- /TOC -->

# 1. 질문
- [1.1. 배열 setState할 때 newState 변수 사용하는 이유](#11-배열-setstate할-때-newstate-변수-사용하는-이유)
  - [1.1.1. constructor에서 class 멤버변수 사용](#111-constructor에서-class-멤버변수-사용)
  - [1.1.2. method에서 변수 사용](#112-method에서-변수-사용)
- [1.2. React Private Method](#12-react-private-method)
- [1.3. Class Local Variable](#13-class-local-variable)

## 1.1. 배열 setState할 때 newState 변수 사용하는 이유
**결론부터 말씀 드리면 아래 결과는 같습니다.**

>제가 Redux에서 스프레드 연산자를 이용해서 Immutable 하게 state를 변경하던것과 헷갈렸습니다. 혼란드려서 죄송합니다.

`...this.state`을 왜 메서드 안에서 하려던 것인지는 [Redux Immutable Data](https://redux.js.org/faq/immutable-data)를 참고하시면 될 것 같습니다.

### 1.1.1. constructor에서 class 멤버변수 사용
```js
  constructor(props) {
    super(props);
    
    this.newArray = [];
  }
  handleClick = () => {
    this.newArray.push("data");
    this.setState({ array: this.newArray });
  }
```

### 1.1.2. method에서 변수 사용
```js
  handleClick = () => {
    let newArray = [...this.state.array];
    
    newArray.push("data");
    this.setState({ array: newArray });
  }
```

## 1.2. React Private Method
기존 자바스크립트 클로져패턴으로 비슷하게 구현이 가능할 것 같지만 privatefunc 자체 접근을 막을 수 없다는 단점이 있습니다. 더 좋은 방법이 있다면 수정해주세요 :)

TodoList.js

```js
privatefunc = () => {
  let publicValue = "public";

  let func = () => {
    let privateValue = "private"; // 접근 불가
    console.log(privateValue)
  }

  return func();
}
```

App.js

```js
import TodoList from "./components/TodoList";

var md = new TodoList();
md.privatefunc();
md.privatefunc.func = () => console.log(1);
md.privatefunc();
```

console.log
```
TodoList.js:25 private
TodoList.js:25 private
```

## 1.3. Class Local Variable
```js
class Dog extends Component {
name = "yomi";

constructor(props) {
this.name = "yomi";
```

위 코드는 같습니다. 참조하는 방법은 `this.name`