<!-- TOC -->

- [2018 03 27 Frontend Study Log](#2018-03-27-frontend-study-log)
  - [질문](#질문)
    - [배열 setState할 때 newState 변수 사용하는 이유](#배열-setstate할-때-newstate-변수-사용하는-이유)
    - [React Private Method](#react-private-method)
    - [Class Variable Scope차이](#class-variable-scope차이)

<!-- /TOC -->

# 2018 03 27 Frontend Study Log

## 질문
1. [배열 setState할 때 newState 변수 사용하는 이유](#배열-setstate할-때-newstate-변수-사용하는-이유)
1. [React Private Method](#react-private-method)
1. [Class Variable Scope차이](#class-variable-scope차이)

### 배열 setState할 때 newState 변수 사용하는 이유

### React Private Method

### Class Variable Scope차이
```js
class Dog extends Component {
name = "yomi";

constructor(props) {
this.name = "yomi";
```

위 코드는 같다. 참조하는 방법은 `this.name`