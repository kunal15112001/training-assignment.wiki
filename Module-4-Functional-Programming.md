# **Functional Programming**
Functional programming is a programming paradigm where composing functions becomes the main driving force behind the development. It is a declarative type of programming style that focuses on what to solve rather than how to solve. It the use of pure functions, avoiding shared state, mutable data, and side-effects

Functional programming languages focus on declarations. Functions are also treated like first-class citizens—meaning they can pass as arguments, return from other functions.

The first high-level functional programming language, developed in the 1950s, was LISP. 

**Concepts of functional programming:**

* Pure functions
* Recursion
* Immutability
* Higher-order functions
* Function composition
* Lazy Evaluation

### Pure Functions

A pure function is a function which:

* when Given the same inputs, always returns the same output, and
* Has no side-effects

In functional programming, a pure function is a function that has no side effects and always produces the same output for the same input. It means that a pure function only relies on its input and doesn't modify any external state or variables. 

**Example**

```javaScript
sum(x, y)           // sum is function taking x and y as arguments
   return x + y    // sum is returning sum of x and y without changing them
}
```

The above function is a pure function as it takes two arguments and returns the sum of those arguments without modifying any external data.

**Example for Impure function**

```javaScript
let z;
function notPure() {
   z = z + 10;
}
```

The above function is not a pure function as it modifies an external variable z and has side effects.

In functional programming, pure functions are preferred because they are easier to reason about, test and maintain. They are also more composable, which means that we can combine them to create more complex functions without worrying about side effects or unexpected interactions with other parts of the program.

Pure Functions are preferred in functional programming because

* They are easier to reason about, test and maintain.
* Pure functions have no side effects and always produce the same output for the same input.
* Pure functions are more composable, allowing for the creation of complex functions without worrying about side effects or unexpected interactions with 
  other parts of the program.

### Recursion 
There are no “for” or “while” loop in functional languages. Iteration in functional languages is implemented through recursion. Recursive functions repeatedly call themselves, until it reaches the base case. It solves problems by breaking into Problems in Sub problems.

**example of the recursive function:**

```javaScript
fib(n)
    if (n <= 1)
        return 1;
    else
        return fib(n - 1) + fib(n - 2);
```

### Immutability
In functional programming, once a value is assigned to a variable, it cannot be changed. Instead, new values are created based on the old ones. 

```javaScript
const numeralArray1 = [1, 2, 3];
const numeralArray2 = numeralArray1.concat(4);

console.log(numeralArray1); // [1, 2, 3]
console.log(numeralArray2); // [1, 2, 3, 4]
```

In the above example, we create a new array (numeralArray2) by concatenating a new element to numeralArray1, instead of modifying numeralArray1 directly.

### Higher-order functions.
A higher-order function is a function that takes one or more functions as arguments or returns a function as its result. Higher-order functions are used to compose functions and enable function reuse.

**Without Higher-order function**

```javaScript
const array1 = [1, 2, 3];
const array2 = [];
for(let i = 0; i < array1.length; i++) {
  array2.push(array1[i] * 2);
}

// prints [ 2, 4, 6 ]
console.log(arr2);
```

**With Higher-order function map**

```javaScript
const array1 = [1, 2, 3];
const array2 = array1.map(function(item) {
  return item * 2;
});
console.log(array2);
```

### Function Composition
Function composition is a technique where multiple functions are combined to create a new function. Output of one function is passed as Input to the next function, and so on this result. This technique can be used to create complex functions by chaining together simpler functions.

```javaScript
function multiplyByTwo(x) {
  return x * 2;
}

function addThree(x) {
  return x + 3;
}

const multiplyByTwoandaddThree = function(x)
{
return addThree(multiplyByTwo(x));
}
console.log(mutiplyByTwoandaddThree(5));
```
output will be: 13

### Lazy Evaluation

Lazy evaluation is an evaluation strategy which holds the evaluation of an expression until its value is needed. It avoids repeated evaluation. 
In this expressions are evaluated only when they are actually required in program. This Optimize the program that may have expressions that are computationally expensive. It is also called as call-by-need.

Example:

```JavaScript
function lazyAdd(a, b) {
  return function() {
    console.log("Calculating..");
    return a + b;
  };
}
const result = lazyAdd(2, 3);
console.log(result()); // prints "Calculating.." and "5"
console.log(result()); // prints "Calculating.." and "5"

Define a function called lazyAdd that takes two arguments a and b and returns a function that adds them together. However, instead of immediately returning the sum of a and b, the returned function includes a console log statement to indicate that it is calculating the result.

When we call lazyAdd with the values 2 and 3, it returns a function that adds them together and logs a message. We then store this function in a variable called result.

When we first call result, the function calculates the sum of 2 and 3 and logs the message "Calculating..". It then returns the value 5. Since the function has already been evaluated and the result has been cached, calling it again simply returns the cached result without re computing it.

This demonstrates how lazy evaluation can be used to delay the evaluation of a function until it is actually needed, improving the efficiency of the code.