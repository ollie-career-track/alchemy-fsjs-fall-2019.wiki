# React Testing & Deployment

## Function & Class Components 

```
function Welcome(props) {
  return <h1>Hello, {props.name}</h1>;
}
```

```
const Welcome = props => {
  return <h1>Hello, {props.name}</h1>;
};
```

```
class Welcome extends React.Component {
  render() {
    return <h1>Hello, {this.props.name}</h1>;
  }
}
```

## Components & Props

Components can be made of many smaller components. Components can't modify their own props. Components are instead rendered conditionally depending on application state.

## Conditional Rendering

Renders components based on application state. Components represent certain states and conditional statements are used to decide when these states are rendered or hidden. 

## Type Checking Props

`PropTypes` checks if data is valid. It can specify if a component requires a single child and other default properties.

## Snapshot Testing 

Makes sure UI doesn't change unexpectedly by: 

* Rendering a component
* Taking a snapshot of component
* Comparing it to reference snapshot

## Enzyme

### Shallow Rendering Enzyme:

Allows for testing of a component as a unit. Ensures tests aren't asserting behavior on child components.

### Shallow Mounting: 

Enzyme's render function generates HTML and analyzes it.

### Full Mounting 

Useful when you need to test components wrapped in higher functions or that are interacting with DOM APIs.
