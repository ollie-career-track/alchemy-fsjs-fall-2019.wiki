# Component Based UI

React Components make it possible to build complex applications with small, reusable pieces of code. 

```
ReactDOM.render(
  <h1>Hello, world!</h1>,
  document.getElementById('root')
);
```

## JSX

JSX is a syntax extension to JavaScript. It creates React elements, hybrids of strings and HTML. They describe how the UI should appear and behave, including how events are handled, how state changes over time, and how data is prepared for display.

`const element = <h1>Hello, world!</h1>;`

### JSX Expressions 

Can be used in the following ways:

* in if statements
* in for loops
* as variable assignments
* as arguments
* as function returns

### Embedding Expressions

JavaScript expressions can be placed in curly braces: 

```
const name = 'TA';
const element = <h1>Hello, {name}</h1>;
```

Attributes are specified as strings or in curly braces, but not both at the same time:

`const element = <div tabIndex="0"></div>;`

`const element = <img src={user.avatarUrl}></img>;`

## Rendering Elements

React elements are plain objects that make up components. They describe what is onscreen. `ReactDOM.render()` is used to render elements to the screen: 

```
const element = <h1>Hello, world</h1>;
ReactDOM.render(element, document.getElementById('root')); 
```

### Updating Rendered Elements

Once an element is rendered, its attributes and children can't be changed. React compares element and children to previous version and only applies necessary updates to DOM to alter state. 