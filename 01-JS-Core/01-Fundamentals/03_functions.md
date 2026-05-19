# JavaScript Functions & Arrow Functions — Interview Preparation

This is one of the most asked JavaScript core topics in frontend and full-stack interviews.

---

# 1. Function Declaration

A normal named function.

```js
function greet(name) {
  return `Hello ${name}`;
}

console.log(greet("Harsh"));
```

## Features

* Hoisted completely
* Can be called before declaration
* Has its own `this`
* Has `arguments` object
* Can be used as constructor with `new`

Example:

```js
sayHi();

function sayHi() {
  console.log("Hi");
}
```

Works because of hoisting.

---

# 2. Function Expression

Function stored inside a variable.

```js
const greet = function(name) {
  return `Hello ${name}`;
};
```

## Features

* Not fully hoisted
* Cannot call before initialization
* Can be anonymous or named

Example:

```js
console.log(add(2, 3)); // Error

const add = function(a, b) {
  return a + b;
};
```

---

# 3. Arrow Function

Shorter syntax introduced in ES6.

```js
const greet = (name) => {
  return `Hello ${name}`;
};
```

Short form:

```js
const greet = name => `Hello ${name}`;
```

---

# 4. Major Differences Between Normal Functions and Arrow Functions

## A. `this` Behavior (MOST IMPORTANT)

### Normal Function

`this` depends on how function is called.

```js
const user = {
  name: "Harsh",
  greet: function() {
    console.log(this.name);
  }
};

user.greet();
```

Output:

```js
Harsh
```

---

### Arrow Function

Arrow functions do NOT have their own `this`.

They inherit `this` from surrounding scope (lexical this).

```js
const user = {
  name: "Harsh",
  greet: () => {
    console.log(this.name);
  }
};

user.greet();
```

Output in browser:

```js
undefined
```

Because arrow function takes `this` from outer scope, not from object.

---

# Interview Line

> Arrow functions use lexical `this`, while normal functions get dynamic `this` based on invocation.

This line is very important for interviews.

---

# 5. `arguments` Object

## Normal Function

```js
function test() {
  console.log(arguments);
}

test(1, 2, 3);
```

Works.

---

## Arrow Function

```js
const test = () => {
  console.log(arguments);
};
```

Error because arrow functions do not have `arguments`.

Use rest operator instead:

```js
const test = (...args) => {
  console.log(args);
};
```

---

# 6. Constructor Usage

## Normal Function

```js
function User(name) {
  this.name = name;
}

const u = new User("Harsh");
```

Works.

---

## Arrow Function

```js
const User = (name) => {
  this.name = name;
};

const u = new User("Harsh");
```

Error:

```js
User is not a constructor
```

Arrow functions cannot be used with `new`.

---

# 7. Hoisting Difference

## Function Declaration

Fully hoisted.

```js
hello();

function hello() {
  console.log("Hello");
}
```

Works.

---

## Arrow Function / Function Expression

```js
hello();

const hello = () => {
  console.log("Hello");
};
```

Error.

Because only variable declaration is hoisted, not initialization.

---

# 8. Implicit Return in Arrow Functions

## Normal

```js
function square(n) {
  return n * n;
}
```

## Arrow

```js
const square = n => n * n;
```

If using `{}` then return is required.

```js
const square = n => {
  return n * n;
};
```

---

# 9. Object Return in Arrow Function

Wrong:

```js
const getUser = () => { name: "Harsh" };
```

Because `{}` treated as function body.

Correct:

```js
const getUser = () => ({ name: "Harsh" });
```

---

# 10. Callback Usage

Arrow functions are heavily used in callbacks.

```js
const nums = [1, 2, 3];

const doubled = nums.map(n => n * 2);

console.log(doubled);
```

---

# 11. When NOT to Use Arrow Functions

## Avoid in Object Methods

```js
const user = {
  name: "Harsh",
  greet: () => {
    console.log(this.name);
  }
};
```

Use normal function instead.

---

## Avoid in Constructors

```js
const User = () => {};
```

Cannot use with `new`.

---

# 12. Common Interview Questions

---

## Q1. Difference between function declaration and function expression?

### Answer

* Declaration is fully hoisted
* Expression is not fully hoisted
* Declaration has function name directly
* Expression stores function inside variable

---

## Q2. Why arrow functions were introduced?

### Answer

Mainly to:

* Shorten syntax
* Solve `this` binding problems

---

## Q3. Why arrow function fails inside object methods?

### Answer

Because arrow functions do not create their own `this`. They inherit from parent lexical scope.

---

## Q4. Can arrow functions be constructors?

### Answer

No. They do not have `prototype` and cannot be used with `new`.

---

## Q5. Difference between regular function `this` and arrow function `this`?

### Answer

* Regular function → dynamic `this`
* Arrow function → lexical `this`

---

# 13. Real Interview-Level Example

```js
const person = {
  name: "Harsh",

  regular: function() {
    console.log("Regular:", this.name);
  },

  arrow: () => {
    console.log("Arrow:", this.name);
  }
};

person.regular();
person.arrow();
```

Output:

```js
Regular: Harsh
Arrow: undefined
```

---

# 14. Important Memory Trick

## Regular Function

> "Who called me?"

`this` depends on caller.

---

## Arrow Function

> "Where was I created?"

`this` depends on surrounding scope.

---

# 15. What Interviewers Actually Expect

For fresher/frontend roles they mainly expect:

* Hoisting understanding
* `this` behavior
* Arrow function syntax
* Callback usage
* Difference between declaration/expression
* Why arrow functions are not good for methods

If you master these properly, you are already ahead of many candidates.
