# React Pt. 2

#### Error boundry

Simple example of handling errors in React components.
Componenr where we intend to catch error has to be wrapped with error boundry component.

If inner component does not throw any errors - simply render this.props.children in the outer (boundry) component.

In case there is an error, -> render specific output designed for the error.

Lifecycle hook:
```jsx
componentDidCatch(err, info) {
        this.setState({
            hasError: true
        })
    }
    render() {
        //In case there is an error, render error message
        if (this.state.hasError) {
            return <h1>Oops... Something went wrong</h1>
        }

        //Simply render the child component(s)
        return this.props.children
    }
```

###### Important:
*Mind that error will still be shown in _DEVELOPMENT_ mode while in production it will be caugth and rendered based on the logic*
