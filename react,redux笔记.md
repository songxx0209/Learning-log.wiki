中间件redux-thunk的作用:    
>1: Action 是由store.dispatch方法发送的,而store.dispatch方法正常情况下，参数只能是对象，不能是函数. 所以需要使用中间件redux-thunk
```
import { createStore, applyMiddleware } from 'redux';
import thunk from 'redux-thunk';
import reducer from './reducers';

// Note: this API requires redux@>=3.1.0
const store = createStore(
  reducer,
  applyMiddleware(thunk)
);
```    
>上面代码使用redux-thunk中间件，改造store.dispatch，使得后者可以接受函数作为参数
