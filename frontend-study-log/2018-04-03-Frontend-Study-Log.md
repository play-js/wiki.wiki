<!-- TOC -->

* [1. 오늘 한 것](#1-오늘-한-것)
* [2. 버그](#2-버그)
  * [2.1. Action 보내도 State 업데이트 안되는 현상.](#21-action-보내도-state-업데이트-안되는-현상)

<!-- /TOC -->

# 1. 오늘 한 것

* [Redux Saga Counter](https://github.com/play-js/redux-saga-playground)
  * 참고 : https://github.com/redux-saga/redux-saga-beginner-tutorial
* [Github Pages](https://github.com/facebook/create-react-app/blob/master/packages/react-scripts/template/README.md#github-pages)
* [Redux DevTools Extenstion](https://github.com/zalmoxisus/redux-devtools-extension#12-advanced-store-setup)

# 2. 버그

## 2.1. Action 보내도 State 업데이트 안되는 현상.

`store.subscribe`을 안해서 발생한 현상.
react-redux 의 `connect(mapStateToProps)`를 사용하다가 안사용해서 헷갈린 현상.

> `store.subscribe()`을 사용해서 해결

참고

* https://redux.js.org/api-reference/store#subscribe
* https://github.com/reactjs/react-redux/blob/master/docs/api.md#connectmapstatetoprops-mapdispatchtoprops-mergeprops-options

**코드**

```js
function render() {
  ReactDOM.render(
    <App
      onIncrement={() => action("INCREMENT")}
      onDecrement={() => action("DECREMENT")}
      value={store.getState()}
    />,
    document.getElementById("root")
  );
}

registerServiceWorker();
render();
store.subscribe(render);
```
