# Redux Review

## Object Spread Operator

A reducer should never mutate state, and `Object.assign()` prevents mutations to state. It creates a copy of an object with a new or updated value. The object spread syntax is an alternative that cuts down on verbosity and simplifies syntax within reducers.

## Data Flow 

In Redux, data flows in a single direction and follows the same lifecycle pattern. This makes application logic predictable, easy to understand, and contributes to data normalization.

### Redux Lifecycle Steps

1. `store.dispatch(action)`
1. `store` calls reducer function with dispatched action
1. `combineReducers` combines output of multiple reducers if applicable
1. `store` saves state returned by root reducer

## Combined Reducers 

Used to split a reducer into a series of smaller reducers that each manage an independent part of state. `combineReducers(reducers)` turns an objects values and turns them into a single reducer. It calls each child reducer and the result is put in state. 