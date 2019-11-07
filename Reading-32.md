# Hooks API

Hooks are functions that allow React state and lifecycle features to be used in function components. Allow for use of React without classes. 

Hook Rules:

* Only can be called at top level 
* Can only be used in functional components or custom hooks

## `useState`

Returns the current state and a function used to update state. It takes the initial state as an argument which is only used during the first render. 

`const [count, setCount] = useState()`

Unlike `this.state`:

* Doesn't merge old and new state
* State doesn't need to be an object

## `useEffect`

Adds side effect functionality such as API calls to functional components. Bundles `componentDidMount`, `componentDidUpdate`, and `componentWillUnmount` into one. Defaults to running after the first render and after each update.

```
useEffect(() => {
  document.title = `You clicked ${count} times`;
});
```

### Effects without Cleanup

Used to run more code after React has updated the DOM. React will call this function after DOM updates. It's used inside a component to give it access to local state and props.

### Effects with Cleanup

Keeps lifecycle logic together that would be split up in a class component. Returns a function to handle cleanup.
