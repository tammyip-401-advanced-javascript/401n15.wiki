# Functional Programming
- means programming with a distinction between pure code and impure code. 
- Pure code has no side effects. It means the same results every time you run it. 
- Impure code contains (and often relies on) side effects, so running it twice is different from running it once.

Functional programming is about modeling your solution as pure functions.

- Pure functions return a value solely based on what was passed into it. It always returns the same result if the same values are passed into it, and it doesn’t modify values outside of its scope.
(An “impure” function (relies on external state, produces a “side effect”))

Higher order functions: In Javascript, functions are treated as objects, therefore we can pass functions around as we would any other value. A higher order function is simply a function that operates on other functions. They can take in a function as input, or return one as output.

The main tenets of functional programming:

- Pure Functions
- Higher Order Functions (Examples: map, filter, reduce)
- Immutable State


