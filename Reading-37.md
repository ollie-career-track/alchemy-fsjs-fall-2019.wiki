# Redux in Depth

## Core Concepts

Application state is stored in a single object to prevent state from changing randomly. To change state, an action object describing the change to state is dispatched. A reducer combines actions and state. This function returns state based on the previous state and action arguments. They describe state over time in response to actions. 

## Actions

Actions are payloads of info that send data from the App to the `store` and describe what happened to initiate a change. They are the only source of info for the store and are sent using `store.dispatch()`. Actions are plain JavaScript objects with a `type` that is type of the action performed.

## Reducers 

A reducer determines how an application's state changes in response to actions. It takes the previous state and an action and returns state. Because they are pure functions, non pure functions, API calls, and actions that mutate arguments can't be used within a reducer.


