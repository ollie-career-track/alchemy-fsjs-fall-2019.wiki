# Event Driven Applications

## Node.js Event Emitter

Objects called emitters emit events that cause listener objects to be called. They are part of the `EventEmitter` class.`eventEmitter.on()` attaches functions to named events emitted by object.

Functions attached to an event are called synchronously by default. The values returned are then discarded. `setImmediate()` and `process.nextTick` can make functions execute asynchronously.

## Event-Driven Programming 

Object-oriented programming makes it so all behavior of an individual object is handled within the code of the unit. To prevent applications from growing too complex, and the need for objects to reach into others to execute functions, objects can emit events and listening objects will process them.


