# 질문사항
왜 VisibleTodoList.js에서 toggleTodo에는 dispatch를 적용하지 않았을까?
다른 action들에서는 모두 dispatch를 썼는데....

# 질문사항의 답변
> 아래 링크에서 설명을 잘 볼 수 있음.
> 아래 사이트에 생각보다 좋은 팁이 많음. 시간나면 꼭 읽어볼 필요가 있을 듯.  
> [mapDispatchToProps shorthand notation](https://lpasslack.gitbooks.io/react-applications-with-idiomatic-redux/docs/09-Using_mapDispatchToProps_Shorthand_Notation.html)
### 요약
mapDispatchToProps에서 연결하려는 함수와 actions에 있는 함수의 Parameter가 정확하게 일치하면 해당 방법으로 생략이 가능함.

> 저걸 살짝 틀어쓰면 github에 있는 코드가 되는 것임.

### Before
```javascript
const mapDispatchToProps = (dispatch) => ({
  onTodoClick(id) {
    dispatch(toggleTodo(id));
  },
});

const VisibleTodoList = withRouter(connect(
  mapStateToProps,
  mapDispatchToProps
)(TodoList));
```
### After
```javascript
const VisibleTodoList = withRouter(connect(
  mapStateToProps,
  { onTodoClick: toggleTodo }
)(TodoList));
```