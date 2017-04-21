# Todo List를 처음 시작하면서 만난 장애물
## kang

```javascript
import { combineReducers } from 'react-redux';
import * as ActionTypes from '../actions/ActionTypes';

const todos = (state = {}, action) => {
    switch ( action.type ) {
        case ActionTypes.ADD_TODO:
            return {
                // ...state,
                // {
                //     [],
                // },
                // ...state,
                [
                    ...state.todos,
                    {
                        id,
                        text
                    }
                ]
                [{},{},{}]
            };
        case ActionTypes.REMOVE_TODO:
            return filter(t => {});
        default:
            return state;
    }
}

const todoApp = combineReducers({
    todos
});

export default todoApp;
```

## Hyeon

```javascript
import { combineReducers } from 'react-redux';
import * as ActionTypes from '../actions/ActionTypes';

const todos = (state = {}, action) => {
    switch ( action.type ) {
        case ActionTypes.ADD_TODO:
            return {
                // ...state,
                // {
                //     [],
                // },
                // ...state,
                ...state,
                [
                    {
                        id: state.id++,
                        text: action.text
                    }
                ]
                [{},{}], [{}]
            };
        case ActionTypes.REMOVE_TODO:
            return filter(t => {});
        default:
            return state;
    }
}

const todoApp = combineReducers({
    todos
});

export default todoApp;
```