# Reading 02

## Inheritance

### Delegation

An object serves as a base for another object. Inheritors also get a reference to the prototype through the prototype chain. This isn't good for storing state change. A change that mutates an object or array will be inherited by all.

### Concatenative

The process of copying properties from one object to another without a reference between the two.

### Functional

Uses a factory function and adds properties with concatenative inheritance. This allows you to enforce private state and security. 

### Inheritance vs Composition

* Inheritance: design types around what they are
* Composition: design types around what they do

Inheritance is more restrictive while composition allows for simpler, more flexible code.

## Functional Programming 

Style of writing programs using a set of small functions and calling them one after another to achieve a result. FP libraries define specs of how classes behave.

### Functor 
A class, function, or datatype that stores a value and implements `map`

### Monad
A functor with more methods like `apply`, `applicative`, and `chain` and does something with stored data 

### "Maybe" Monad
Takes care of `null` or `undefined` values. Avoids issues by not running `map` when encountering these values

### Currying
Converts a function that takes multiple parameters into one that takes a single one at a time to aid with chaining

### "Either" Monad
A function that throws errors. It quits after encountering one and determines where it's occurred

## Context

Context is what `this` is referring to. The default context is `window`.

* `call();` changes the context of `this`
* `apply();` behaves the same way while instead taking an array as a second argument
* `bind();` returns a bound function that locks the context of `this`


