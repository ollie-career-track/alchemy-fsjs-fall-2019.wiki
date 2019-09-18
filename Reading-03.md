# Reading 03

## Jest Mocks

Mocking is the act of isolating a test subject by replacing its dependencies with objects. Jest mocking replaces dependencies with a mock function. It replaces something outside of your control with something you can control while also maintaining all its necessary features.

### Features

* Capture calls
* Set return values
* Change implementation
* Dependency injection

### Mocking Modules & Functions

* Mock Function: `jest.fn();`

Reassigns a function to a mock function. This mock will be called instead of the original function. This is less common because it only affects a single function.

* Mock a Module: `jest.mock();`

Automatically sets all exports of a module to mock functions. This makes it difficult to access the original use of the module exports.

* Spy or Mock a Function: `jest.spyOn();`

Watches for when a method is called and preserves original implementation of a module.

## Async/Await

### Asynchronous Functions

Async functions operate with the event loop and use a `Promise` to return a result.

### `Await`

Pauses the execution of an async function, waits for a promise's resolution, and then resumes the function.

## Error First Callbacks

Callbacks need a reliable protocol to function correctly. Callbacks are passed as arguments in other functions and run once the rest of the code has been executed. Functions hand control back and forth between each other within the application. This async operation keeps processes fast and error first callbacks accommodate every type of project.

### Error First Callback Structure

1. The first argument is an error object
1. The second argument is for successful response data

* Error Propagation

Callback functions know exactly how an error should be handled.

* Control Flow

Callbacks can run parallel, queued, serially, or in other combinations to accomplish tasks.



