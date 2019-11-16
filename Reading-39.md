# Redux Middleware & Hooks

## Middleware

Middleware is a third party extension point between dispatching an action and the moment an action reaches the reducer. Use cases include logging, crash reports, async API communication, and routing.

## Hooks

Hooks are an alternative to using `connect()`. Allow a component to connect to the store and dispatch actions without being wrapped in connect. 

* `useSelector()`

Allows for the extraction of data from store state. It is equivalent to `mapStateToProps()` 

* `useDispatch()`

Returns a reference to `dispatch` function from the store. Used to dispatch actions and equivalent to `mapDispatchToProps`

