# Application State 

## Reducer

A pure function that takes previous state and an action as parameters and returns the next state. Produces no side effects and doesn't rely on external state. Initial state and switch statements handle actions.

### Testing Reducers

Test initial state and each switch/case to see if `action.payload` produces expected result. It's important to test reducers because they contain the business logic for applications.

* Boilerplate tests first to outline what will be tested
* Add tests and mock data
* Test one by one until complete