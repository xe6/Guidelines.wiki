# Redux Pt.2

- Actions are plain objects. There is only one requirement for the action. It has to contain *type* key.

```javascript
const myAction = {
  type: "LOGIN"
}
```
^Note^ --->
===================
In real life, types of actions are defined as constants to avoid mistyping during usage of them. To refactor our example above, good practice is to store action types in a separate file as constants.
```javascript
#/src/actions/types.js

export const LOGIN = "LOGIN";
export const SOME_ANOTHER_ACTION = "SOME_ANOTHER_ACTION";

#/src/actions/index.js
import { LOGIN } from "./types";
export const myAction = {
  type: LOGIN
}
```

#### Action Creators
Usually we will need to obtain some data from the actual component which is sending the action. Such data should be stored in the action object. To form such an object, an *ACTION CREATOR* should be created.

##### Action Creator - Function which accepts some parameters from the component (or not) and shapes the action object based on them which is returned.

*Note --->* It is good place to call async requests to the server and shape the action object based on the server reponse.

```javascript
  #/src/actions/index.js
  import { MY_ACTION } from "./types"
  export const AC_RUN_IT = (parameters) => ({
    type: MY_ACTION,
    payload: {
      height: parameters.height,
      width: parameters.width
    }
  })
```

#### Reducers
Reducers are pure functions which return new state based on the accepted action object. Default syntax is the following:

```javascript
#/src/reducers/search.js
//Impoprting our action types which we intend to use in reducer
import { SET_SEARCH_FIELD } from "../actions/types";

//Defining initial state (will be set when store is null)
const initialState = {
    searchField: ""
}

//The actual reducer function which accepts state and action
const searchRobotsReducer = (state = initialState, action = {}) => {
    switch (action.type) { // <--- Check the action type and act accordingly
        case SET_SEARCH_FIELD:
            return { /* <--- When SET_SEARCH_FIELD action is accepted, 
                        return new state with new data from the action */
                ...state,
                searchField: action.payload
            }
    }
}

export default searchRobotsReducer;
```

#### Store
The actual store where the data is located. It should be initialized with ```createStore()``` function which is a part of ```redux``` package. It accepts 3 arguments:

1. Root Reducer function (which is a combination of all reducers which are to be used). Root reducer is created via ```combineReducers()``` function which is located in the ```redux``` package in the following way:

```javascript
#/src/reducers/index.js
import { combineReducers } from "redux";

import searchRobotsReducer from "./search";
import mySecondReducer from "./second";

const rootReducer = combineReducers({
    search: searchRobotsReducer,
    second: mySecondReducer
});

export default rootReducer;
```

2. Preloaded state *(optional)* This can be used to restore a previously serialized user session or init default state. If you produced reducer with ```combineReducers()```, this must be a plain object with the same shape as the keys passed to it. Example in our case for such a initial/persisted state would be the following:

```javascript
  const persistedState = {
    search: {
      searchField: "Nothing here yet"
    }
  }
```

3. Store middleware/enhancer *(optional)* is used for defining middleware for our Redux store (such as *Thunk, Saga, etc.*). To apply a middleware, ```applyMiddleware()``` function from ```redux``` package should be used.

```javascript
  //Importing the actual middleware
  import thunk from "redux-thunk";
  
  //*Here are another imports*
  
  //Creating store with middleware:
  const store = createStore(
    rootReducer,
    persistedState,
    applyMiddleware(thunk)
  );
```

#### Provider
