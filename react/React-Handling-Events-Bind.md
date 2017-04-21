<!-- TOC -->

- [Handling Events](#handling-events)
    - [JSX에서는 함수가 문자열이 아닌 이벤트 핸들러로 전달된다.](#jsx에서는-함수가-문자열이-아닌-이벤트-핸들러로-전달된다)
    - [default action을 막기 위해서 `return false` 사용 할 수 없다](#default-action을-막기-위해서-return-false-사용-할-수-없다)
    - [**ES6 class로 컴포넌트를 정의할 때 이벤트 핸들러 패턴**](#es6-class로-컴포넌트를-정의할-때-이벤트-핸들러-패턴)
        - [Binding in the constructor Syntax](#binding-in-the-constructor-syntax)
        - [Default Syntax in Create React App](#default-syntax-in-create-react-app)
        - [Arrow function in the callback](#arrow-function-in-the-callback)
    - [결론](#결론)

<!-- /TOC -->
# Handling Events

[Facebook Handling Events]

- 리액트 이벤트 이름은 소문자가 아닌 camelCase로 작성

## JSX에서는 함수가 문자열이 아닌 이벤트 핸들러로 전달된다.
**HTML 예제**
```html
<button onclick="activateLasers()">
  Activate Lasers
</button>
```
**약간 다른 React 예제**
```jsx
<button onClick={activateLasers}>
  Activate Lasers
</button>
```

## default action을 막기 위해서 `return false` 사용 할 수 없다

명시적으로 preventDefault 사용해야함.
>[Official Redux Todos Example](https://github.com/reactjs/redux/tree/master/examples/todos) 예제에서도 form에 preventDefault쓰는 이유가 이부분

**HTML**
```html
<a href="#" onclick="console.log('The link was clicked.'); return false">
  Click me
</a>
```
**React**
```jsx
function ActionLink() {
  function handleClick(e) {
    e.preventDefault();
    console.log('The link was clicked.');
  }

  return (
    <a href="#" onClick={handleClick}>
      Click me
    </a>
  );
}
```

## **ES6 class로 컴포넌트를 정의할 때 이벤트 핸들러 패턴**

>You have to be careful about the meaning of `this` in JSX callbacks. In JavaScript, class methods are not [bound][MDN Function.prototype.bind()] by default. If you forget to bind `this.handleClick` and pass it to `onClick`, `this` will be `undefined` when the function is actually called.
>
>This is not React-specific behavior; it is a part of [how functions work in JavaScript][Understanding JavaScript Bind ()]. Generally, if you refer to a method without `()` after it, such as `onClick={this.handleClick}`, you should bind that method.
>
>If calling `bind` annoys you, there are two ways you can get around this. If you are using the experimental [property initializer syntax][Babel property initializer syntax], you can use property initializers to correctly bind callbacks: 

- Reference
    - [Facebook Handling Events]

### Binding in the constructor Syntax
```jsx
constructor(props) {
    super(props);
    this.state = {isToggleOn: true};

    // This binding is necessary to make `this` work in the callback
    this.handleClick = this.handleClick.bind(this);
  }
handleClick() {
    this.setState(prevState => ({
      isToggleOn: !prevState.isToggleOn
    }));
  }

render() {
    return (
        <button onClick={this.handleClick}>
            {this.state.isToggleOn ? 'ON' : 'OFF'}
        </button>
    );
}
```

### Default Syntax in Create React App
```jsx
handleClick = () => {
    console.log('this is:', this);
}

render() {
    return (
      <button onClick={this.handleClick}>
        Click me
      </button>
    );
  }
```

### Arrow function in the callback
```jsx
handleClick() {
    console.log('this is:', this);
  }

render() {
    // This syntax ensures `this` is bound within handleClick
    return (
      <button onClick={(e) => this.handleClick(e)}>
        Click me
      </button>
    );
  }
```

## 결론

- 페이스북에서 추천하는 이벤트 핸들링 방법은
    - constructor안에서 bind하거나
    - [property initializer syntax][Babel property initializer syntax]를 사용

**이렇게 사용하면 성능문제를 피할 수 있다.**

<!-- URL -->
[Facebook Handling Events]: https://facebook.github.io/react/docs/handling-events.html
[MDN Function.prototype.bind()]: https://developer.mozilla.org/en/docs/Web/JavaScript/Reference/Global_objects/Function/bind
[Understanding JavaScript Bind ()]: https://www.smashingmagazine.com/2014/01/understanding-javascript-function-prototype-bind/
[Babel property initializer syntax]: https://babeljs.io/docs/plugins/transform-class-properties/