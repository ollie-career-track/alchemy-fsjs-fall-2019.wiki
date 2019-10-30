# Props & State

## React `setState()`

Components have state and state can be anything that changes. They render UI based on state. When state changes, so does the UI. `setState()` is used to update state after its initial setup. Reconciliation is the process React uses to update the DOM by changing a component based on state change.

* Initial state: 

``` 
state = {
  searchTerm: ''
}
```

* Updating an initial state with `setState()`:

``` 
setState({ searchTerm: event.target.value })
```

## Functional VS Class Components

Functional components do not have state and can't use lifecycle hooks because those are properties classes extend from the React `Component` class.

### Benefits of Functional Components:

* Easier to read & test
* Less code
* Easier to separate container and presentational components due to lack of state

### Syntax

* Functional Component:

```
function Welcome(props) {
  return <h1>Hello, {props.name}</h1>;
}
```

* Class Component: 

```
class Welcome extends React.Component {
  render() {
    return <h1>Hello, {this.props.name}</h1>;
  }
}
```

## Handling Events

Event handlers are methods on a class. These functions must be bound to `this`. Prevent default must be called explicitly. React events are written in camelCase instead of in lowercase. Functions are passed as event handlers instead of strings: 

```
<button onClick={activateLasers}>
  Activate Lasers
</button>
```
