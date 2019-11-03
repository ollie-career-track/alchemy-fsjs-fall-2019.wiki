# Component Composition 

## Component Lifecycle

Mounting => Updating => Unmounting

Lifecycle methods allow code to be run at specific points in a component's life

### Lifecycle Methods

`componentDidMount` method is usually where initial database calls or DOM manipulation will occur.

`componentDidUpdate` is used each time stat or props change. May contain more asynchronous calls or DOM manipulation.

`componentWillUnmount` is used to clean up connections like WebSockets. 

## Higher-Order Components 

A function that takes a component and returns a new component. They allow for abstraction of shared logic between components, reusable code, and cut down on bloat. 

## React Context

This is global state for components. Can be given to any component and they can share data without having to pass props down the DOM tree.

## Lists and Keys

Keys help React identify which items have changed, have been added, or removed when rendering multiple components with mapping.

```
function NumberList(props) {
  const numbers = props.numbers;
  const listItems = numbers.map((number) =>
    <li key={number.toString()}>
      {number}
    </li>
  );
  return (
    <ul>{listItems}</ul>
  );
}

const numbers = [1, 2, 3, 4, 5];
ReactDOM.render(
  <NumberList numbers={numbers} />,
  document.getElementById('root')
);
``` 