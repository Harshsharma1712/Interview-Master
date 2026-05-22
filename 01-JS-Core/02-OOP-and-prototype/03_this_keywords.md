# `this` Keyword in JavaScript

`this` is one of the most important and confusing topics in JavaScript interviews.

The value of `this` is determined by:

> **How a function is called**, NOT where it is written.

---

# Core Rule

```txt id="9a0n2h"
this depends on calling context
```

NOT on where the function exists.

---

# 1. Default Binding

When a normal function is called standalone:

```js id="e8e4gx"
function show() {
  console.log(this);
}

show();
```

---

## In Browser

```txt id="d3v3cw"
window
```

---

## In Strict Mode

```js id="d13ix4"
"use strict";

function show() {
  console.log(this);
}

show();
```

Output:

```txt id="q1g9x8"
undefined
```

---

# Interview Point

Default binding happens when:

```txt id="2ef9af"
No object calls the function
```

---

# 2. Implicit Binding

When a function is called through an object:

```js id="s9d3zt"
const user = {
  name: "Harsh",

  greet() {
    console.log(this.name);
  }
};

user.greet();
```

Output:

```txt id="2klp4k"
Harsh
```

---

# Why?

Because:

```txt id="d0vwe5"
Object before dot becomes this
```

Here:

```txt id="c3yr4m"
user.greet()
```

So:

```txt id="l6lw9t"
this = user
```

---

# Important Interview Rule

```txt id="5vjlwm"
Who called the function?
```

That determines `this`.

---

# 3. Nested Object Trap

```js id="7uql8z"
const obj = {
  name: "Outer",

  inner: {
    name: "Inner",

    show() {
      console.log(this.name);
    }
  }
};

obj.inner.show();
```

Output:

```txt id="x56u7y"
Inner
```

Because:

```txt id="9wjlwm"
this = obj.inner
```

---

# 4. Losing `this`

Very common interview question.

```js id="4qv4jc"
const user = {
  name: "Harsh",

  greet() {
    console.log(this.name);
  }
};

const fn = user.greet;

fn();
```

Output:

```txt id="lcvv26"
undefined
```

(or `window.name` in browser non-strict mode)

---

# Why?

Because now function is called standalone:

```txt id="m2f0yt"
fn()
```

So default binding applies.

---

# 5. Explicit Binding

You can manually set `this`.

Using:

* `call()`
* `apply()`
* `bind()`

---

# `call()`

```js id="quqvs0"
function greet() {
  console.log(this.name);
}

const user = {
  name: "Harsh"
};

greet.call(user);
```

Output:

```txt id="n7g7kc"
Harsh
```

---

# Syntax

```js id="n0pqv8"
fn.call(thisArg, arg1, arg2)
```

---

# 6. `apply()`

Same as `call`, but arguments passed as array.

```js id="9zl4mn"
function sum(a, b) {
  console.log(this.name, a + b);
}

const obj = {
  name: "Calc"
};

sum.apply(obj, [2, 3]);
```

---

# Difference

| Method  | Arguments |
| ------- | --------- |
| `call`  | separated |
| `apply` | array     |

---

# 7. `bind()`

`bind()` does NOT execute immediately.

It returns a new function.

```js id="2jbdp4"
const user = {
  name: "Harsh"
};

function greet() {
  console.log(this.name);
}

const boundFn = greet.bind(user);

boundFn();
```

---

# Important Interview Point

```txt id="3mb9j8"
bind returns new function
```

while:

```txt id="92a7e2"
call/apply invoke immediately
```

---

# 8. `new` Binding

When using `new`, `this` points to the new object.

```js id="szxv3n"
function User(name) {
  this.name = name;
}

const u1 = new User("Harsh");

console.log(u1.name);
```

---

# Internal Working

```txt id="r69v3x"
new User()

↓

Creates empty object

↓

this = empty object

↓

Links prototype

↓

Returns object
```

---

# Interview Rule

```txt id="h48oxw"
new binding has high priority
```

---

# 9. Arrow Functions and `this`

Arrow functions DO NOT have their own `this`.

They inherit `this` from surrounding scope.

---

# Example

```js id="m1ikm2"
const user = {
  name: "Harsh",

  greet: () => {
    console.log(this.name);
  }
};

user.greet();
```

Output:

```txt id="8m03o8"
undefined
```

---

# Why?

Arrow functions take `this` from outer scope.

Here outer scope is global scope.

NOT `user`.

---

# 10. Normal Function vs Arrow Function

---

## Normal Function

```js id="9df93s"
const obj = {
  name: "Harsh",

  show() {
    console.log(this.name);
  }
};
```

`this = obj`

---

## Arrow Function

```js id="81r3eq"
const obj = {
  name: "Harsh",

  show: () => {
    console.log(this.name);
  }
};
```

`this` comes from outer lexical scope.

---

# 11. Best Real Use of Arrow Functions

Inside callbacks.

---

## Problem with Normal Function

```js id="7k2m4s"
const user = {
  name: "Harsh",

  greet() {
    setTimeout(function () {
      console.log(this.name);
    }, 1000);
  }
};

user.greet();
```

Output:

```txt id="oj88ja"
undefined
```

Because callback has its own `this`.

---

# Solution with Arrow Function

```js id="55o1jg"
const user = {
  name: "Harsh",

  greet() {
    setTimeout(() => {
      console.log(this.name);
    }, 1000);
  }
};

user.greet();
```

Output:

```txt id="k97d8n"
Harsh
```

Arrow inherits surrounding `this`.

---

# 12. Priority Rules of `this`

JavaScript follows this priority:

```txt id="o7nks6"
1. new binding
2. explicit binding
3. implicit binding
4. default binding
```

---

# Example

```js id="kvhh9k"
function show() {
  console.log(this.name);
}

const obj = {
  name: "Harsh"
};

const bound = show.bind(obj);

bound();
```

Uses explicit binding.

---

# 13. Arrow Functions Ignore Binding

```js id="d3jlwm"
const obj = {
  name: "Harsh"
};

const arrow = () => {
  console.log(this.name);
};

arrow.call(obj);
```

Still won't use `obj`.

Because arrows cannot be rebound.

---

# Important Interview Point

```txt id="2eqo92"
call/apply/bind do NOT change this of arrow functions
```

---

# 14. Arrow Functions Cannot Be Constructors

Wrong:

```js id="r3y30i"
const User = (name) => {
  this.name = name;
};

new User("Harsh");
```

Error.

---

# Why?

Arrow functions do not have:

* own `this`
* `prototype`
* constructor behavior

---

# 15. Event Listener Trap

```js id="2cv4gx"
button.addEventListener("click", function () {
  console.log(this);
});
```

`this = button`

---

Arrow version:

```js id="w7wh91"
button.addEventListener("click", () => {
  console.log(this);
});
```

`this` inherited from outer scope.

---

# 16. Common Interview Output Questions

---

## Question 1

```js id="7kn0e7"
const obj = {
  name: "Harsh",

  show() {
    console.log(this.name);
  }
};

obj.show();
```

Output:

```txt id="5crb6g"
Harsh
```

---

## Question 2

```js id="7jl3f5"
function show() {
  console.log(this);
}

show();
```

Output:

* browser → `window`
* strict mode → `undefined`

---

## Question 3

```js id="6c90nv"
const obj = {
  name: "Harsh",

  show: () => {
    console.log(this.name);
  }
};

obj.show();
```

Output:

```txt id="djlwm7"
undefined
```

---

## Question 4

```js id="qujlwm"
function User(name) {
  this.name = name;
}

const u = new User("Harsh");

console.log(u.name);
```

Output:

```txt id="cbx6zt"
Harsh
```

---

# 17. Most Important Mental Model

---

## Normal Functions

```txt id="jlwmw0"
this determined at call time
```

---

## Arrow Functions

```txt id="mjlwm8"
this determined at creation time
```

(lexically inherited)

---

# 18. Quick Revision Table

| Binding Type | `this` Value               |
| ------------ | -------------------------- |
| Default      | global / undefined         |
| Implicit     | object before dot          |
| Explicit     | manually specified         |
| `new`        | newly created object       |
| Arrow        | inherited from outer scope |

---

# 19. Interview-Level Summary

---

## Default Binding

```js id="qgxjlwm"
show()
```

---

## Implicit Binding

```js id="4jlwmx"
obj.show()
```

---

## Explicit Binding

```js id="vjlwm7"
show.call(obj)
```

---

## New Binding

```js id="njlwm3"
new User()
```

---

## Arrow Function

```txt id="vjlwm1"
No own this
inherits outer this
```

---

# 20. One Extremely Important Interview Statement

```txt id="7jlwmf"
In JavaScript, this depends on HOW a function is called.
```

NOT where it is defined.
