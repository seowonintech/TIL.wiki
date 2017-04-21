# Object vs. Record in ImmutableJS

왜 우리는 Object 대신 Record를 써야하는가?

아래 참고자료를 보면서 **Record는 C에서 쓰는 Structure와 비슷한 용도로 사용하는 구나** 라고 생각이 들었다.

일반 Object 대비 Record의 장점
- They're self-documenting. (Record로 생성하는 멤버들은 한번 의미파악이 쉽게 naming을`(self-documenting)` 하면 계속 그렇게 사용될 수 밖에 없음)
- They enforce strict code quality. (처음에 생성할 때의 구조가 변경될 수 없다.)
- They combine the benefits of ImmutableJS' Map() with normal JS objects. (일반 Object에 `Map()`에 들어있는 강력한 내장 함수들도 사용할 수 있다)
- You can use `getIn` within maps and records. If a map contains records you can read record's values using `getIn`. (getIn이라는 함수를 사용할 수 있다. Record안에 포함된 다른 ImmutableJS 객체의 값을 직접 엑세스가 가능하다.)

```javascript
'use strict';

import { Record, Map } from 'immutable';

export const Post = new Record({
    id: undefined,
    title: '',
    content: '',
    author: undefined
    comments: new Map()
});
```

```javascript
const data = new Map({
  somePost: new Post({ title: 'some post' })
});

console.log(data.getIn(['somePost', 'title'])); // === 'some post';
```



[참고자료](https://tonyhb.gitbooks.io/redux-without-profanity/content/using_immutablejs_records.html)