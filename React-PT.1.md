# React

#### React Key Features

- Component-based philosophy (Write once - use everywhere)
- One-way Data Flow (Data flows from top to bottom)
- Virtual DOM (it is just a JS object) React automatically make changes to the actual DOM based on the changes in virtual one in the most optimized way
- Great Eco-System, large developer-community

#### Important Notes
- JSX is actually pure JavaScript expression
- JSX forms the Virtual DOM
- React library needs to be imported in the file which is using JSX syntax (so that JS can convert JSX expressions into pure code)
- Each item in a loop (such as map or foreach of array methods), ea. item has to have unique key so that React is able to manipulate the DOM efficiently
- Method render() is called automatically by React ea. time when props or state of the component are updated
- State is an object which describes the application/component. It is able to change.
- Props - immutable internally | State - mutable internally
- Smart components are ones with STATE
- Render child components by accessing props.children of the element

*Example Snippet*

```jsx
//Scroll component
import React from "react";

const Scroll = (props) => {
    return (
        props.children
    )
}

export default Scroll;

//App component (part of it - return in the render())
return (
  <div className="tc">
    <h1>RoboFriends</h1>
    <SearchBox 
      searchChange={this.onSearchChange} 
      searchField={this.state.searchField} 
    />
  
    //Here Scroll Component is wrapping up the CardList One
    //To render CardList, Scroll component has to rerurn the props.children (all elems in that tag)
    <Scroll>
      <CardList robots={filteredRobots} />
    </Scroll>
  </div>
)

```

- Example of React App structuring

https://hackernoon.com/fractal-a-react-app-structure-for-infinite-scale-4dab943092af