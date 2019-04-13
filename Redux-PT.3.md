# Redux Pt.3

#### Provider
*Provider* is a component which is located in the ```react-redux``` package and should wrap the *container* component to pass the store object down to the children ()accross all child components). Example usage is wrap the actual App component (our root).

```jsx
#/src/index.js
import React from "react";
import ReactDOM from "react-dom";
import App from "./App";

import store from "./store";

import { Provider, connect } from "react-redux";

ReactDOM.render(
    <Provider store = {store}>
        <App />
    </Provider>, document.getElementById("root"));
```

#### Connect

The ```connect()``` function which is exported from ```react-redux``` package allows to *connect* a component to the star and map the actual state (in the store) to props of the component and map the actions/action creators to the props as well.

###### Note: ```connect()``` is a HOF and returns another function which we need to call passing the actual component we intend to connect as a parameter. The actual syntax is the following:

```javascript
export default connect(
    mapStateToProps,
    mapDispatchToProps
)(App);
```

##### Map State To Props

So, ```mapStateToProps()``` is a function which accepts the state (it will be accepted from the actual Redux store) and maps the secific field in the Redux state to the prop of the component.

```javascript
const mapStateToProps = (state) => {
  return {
    /*searchField is a prop here. Later to get access to the value of
    search.searchField key in the Redux store, we can use
    this.props.searchField
    */
    searchField: state.search.searchField,
    someAnotherField: state.second.myKey
  }
}
```

##### Map Dispatch To Props
So, ```mapDispatchToProps()``` is a function which accepts the ```dispatch``` arg (is actual function to dispatch actions to Redux store) and maps ea. key to props and the function in value.

```javascript
const mapDispatchToProps = (dispatch) => {
    return {
        /*onSearchChange is actually event handler which accepts event
        and calls our action creator, passing the input value
        as a payload. We can access this instance in component via
        this.props.onSearchChange
        */
        onSearchChange: (e) => dispatch(AC_SET_SEARCH_FIELD(
            e.target.value
        )),
        mySimpleAction: dispatch(MY_ACTION)
    }
}
```