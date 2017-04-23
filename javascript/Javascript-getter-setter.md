# 자바스크립트 getter setter

자바스크립트에서 ***private*한 항목을 `get, set` 하기 위해서 만드는 메소드**

## ES6 예제

### 선언
```js
constructor(url = "localhost", port = 3000) {
    this._url = url;
    this._port = port;
}
get url() {
    return this._url;
}
set url(url) {
    this._url = url;
}
```

### 사용
## es6, `get`, `set` 키워드 붙인 getter, setter 함수 사용방법
아래와 같이 사용하면 정상 동작 한다.
### 사용 방법
getter
```js
let cSocket = new ClientSocket();
cSocket.url;
```
setter
```js
let cSocket = new ClientSocket();
cSocket.url = 'url test'
```
App.js
```js
console.log('[TS_LOG] cSocket.url() : ' + cSocket.url);
let testUrl = cSocket.url = 'url test'
console.log('[TS_LOG] testUrl : ' + testUrl);
```
로그
```
오후 4:05:52: [TS_LOG] cSocket.url() : localhost

오후 4:05:52: [TS_LOG] testUrl : url test
```

## ES6 get set 메소드는 arrow function으로 만들면 안된다.

[참고](http://stackoverflow.com/questions/33827519/es6-getter-setter-with-arrow-function)

