# **Functional Programming**
Functional programming (often abbreviated FP) is the process of building software by composing pure functions, mutable data, and side-effects. Functional programming is declarative rather than imperative, and application state flows through pure functions. Contrast with object oriented programming, where application state is usually shared and colocated with methods in objects.

Functional programming languages focus on declarations.Functions are also treated like first-class citizens—meaning they can pass as arguments, return from other functions, and attach to names.

**Best Practices for Functional Programming**
* Pure functions
* Function composition
* Avoid shared state
* Avoid mutating state
* Avoid side effects

## Pure Functions

A pure function is a function which:

* when Given the same inputs, always returns the same output, and
* Has no side-effects

Pure functions have lots of properties that are important in functional programming, including referential transparency (you can replace a function call with its resulting value without changing the meaning of the program).

in other words

In functional programming, a pure function is a function that has no side effects and always produces the same output for the same input. It means that a pure function only relies on its input and doesn't modify any external state or variables.

**Example**

```
function add(a, b) {
  return a + b;
}
```

In functional programming, pure functions are preferred because they are easier to reason about, test and maintain. They are also more composable, which means that we can combine them to create more complex functions without worrying about side effects or unexpected interactions with other parts of the program.

Pure Functions are preferred in functional programming because

* They are easier to reason about, test and maintain.**
* Pure functions have no side effects and always produce the same output for the same input.**
*Pure functions are more composable, allowing for the creation of complex functions without worrying about side effects or unexpected interactions with other parts of the program.**

## Avoiding Shared state
Shared state is any variable, object, or memory space that exists in a shared scope, or as the property of an object being passed between scopes. A shared scope can include global scope or closure scopes. Often, in object oriented programming, objects are shared between scopes by adding properties to other objects.

The problem with shared state is that in order to understand the effects of a function, you have to know the entire history of every shared variable that the function uses or affects.

## Immutability
This means that once a value is assigned to a variable, it cannot be changed. Instead, new values are created based on the old ones. 

## Pure functions
These are functions that do not have any side effects and always return the same output given the same input. Pure functions are easy to test and reason about because they have no hidden dependencies or state.

