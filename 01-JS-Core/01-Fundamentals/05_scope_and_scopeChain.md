# JavaScript Scope & Scope Chain — Interview Preparation

This is one of the most fundamental JavaScript topics.

Closures, hoisting, `this`, execution context — all depend on scope understanding.

---

# 1. What is Scope?

## Definition

Scope determines:

> Where variables can be accessed in the code.

OR simpler:

> Scope controls variable visibility and accessibility.

---

# Example

```js id="4h2plq"
let name = "Harsh";

function greet() {
  console.log(name);
}

greet();
```

`greet()` can access `name` because it exists in accessible scope.

---

# 2. Types of Scope in JavaScript

Mainly:

1. Global Scope
2. Function Scope
3. Block Scope

---

# 3. Global Scope

Variables declared outside all functions/blocks belong to global scope.

```js id="6u0sxg"
const appName = "MyApp";

function show() {
  console.log(appName);
}

show();
```

`appName` is accessible everywhere.

---

# Important Notes

In browser:

```js id="ny50cc"
var x = 10;
```

becomes property of `window`.

```js id="g2ttv8"
console.log(window.x);
```

But:

```js id="87v6up"
let y = 20;
const z = 30;
```

do NOT become window properties.

---

# Problem with Global Variables

Too many globals cause:

* Naming conflicts
* Hard debugging
* Memory pollution

Example:

```js id="u0zb9l"
var data = "user";
```

Another file:

```js id="f81ec2"
var data = "admin";
```

Now old value overwritten.

---

# 4. Function Scope

Variables declared inside function are only accessible inside that function.

---

# Example

```js id="s4y0r9"
function test() {
  let message = "Hello";

  console.log(message);
}

test();

console.log(message);
```

Output:

```txt id="4avdbz"
Hello
ReferenceError
```

Because `message` only exists inside function.

---

# `var` is Function Scoped

```js id="k0dct6"
function demo() {
  if (true) {
    var x = 10;
  }

  console.log(x);
}

demo();
```

Output:

```js id="lmd8qb"
10
```

Because `var` ignores block scope.

---

# 5. Block Scope

Introduced in ES6 with `let` and `const`.

A block means:

```js id="q8g3wh"
{
  // block
}
```

Examples:

* if
* for
* while
* switch

---

# Example

```js id="6v71an"
if (true) {
  let a = 10;
  const b = 20;
}

console.log(a);
console.log(b);
```

Output:

```txt id="7mgvku"
ReferenceError
```

Because `let` and `const` are block scoped.

---

# `var` vs `let` vs `const`

| Keyword | Scope Type      |
| ------- | --------------- |
| var     | Function scoped |
| let     | Block scoped    |
| const   | Block scoped    |

---

# Important Interview Example

```js id="f4txyk"
{
  var x = 1;
  let y = 2;
}

console.log(x);
console.log(y);
```

Output:

```txt id="jlwm4j"
1
ReferenceError
```

---

# 6. Nested Scope

Inner scope can access outer scope variables.

Outer scope cannot access inner scope variables.

---

# Example

```js id="u1oqmk"
function outer() {
  let outerVar = "Outer";

  function inner() {
    let innerVar = "Inner";

    console.log(outerVar);
    console.log(innerVar);
  }

  inner();

  console.log(innerVar);
}

outer();
```

Output:

```txt id="t3gxna"
Outer
Inner
ReferenceError
```

---

# 7. Scope Chain

## Definition

When JS cannot find variable in current scope, it searches parent scopes upward.

This searching process is called the **scope chain**.

---

# Visual Representation

```txt id="u59sxd"
Inner Scope
   ↓
Outer Scope
   ↓
Global Scope
```

---

# Example

```js id="1wzd5s"
const globalVar = "Global";

function outer() {
  const outerVar = "Outer";

  function inner() {
    const innerVar = "Inner";

    console.log(innerVar);
    console.log(outerVar);
    console.log(globalVar);
  }

  inner();
}

outer();
```

---

# How Lookup Happens

When JS sees:

```js id="h8vcby"
console.log(globalVar);
```

It searches:

```txt id="b4fyhl"
1. inner scope
2. outer scope
3. global scope
```

Finds variable in global scope.

---

# 8. Lexical Scope vs Scope Chain

Very common interview confusion.

---

# Lexical Scope

Determined by where functions are written.

---

# Scope Chain

Runtime lookup process for variables.

---

# Example

```js id="s0l2gn"
const a = 10;

function outer() {
  const b = 20;

  function inner() {
    console.log(a);
    console.log(b);
  }

  inner();
}

outer();
```

* Lexical scope allows `inner()` to access parents
* Scope chain performs actual lookup

---

# 9. Shadowing

Inner variable overrides outer variable.

---

# Example

```js id="l7gxvw"
let name = "Global";

function test() {
  let name = "Local";

  console.log(name);
}

test();
```

Output:

```js id="nl0s74"
Local
```

Local variable shadows global variable.

---

# 10. Illegal Shadowing

Important interview topic.

---

# Invalid Example

```js id="g1z89m"
let x = 10;

{
  var x = 20;
}
```

Error because:

* `let` is block scoped
* `var` tries to enter same function/global scope

---

# Valid Example

```js id="rv4pxd"
var x = 10;

{
  let x = 20;
}
```

Works.

---

# 11. Temporal Dead Zone (TDZ)

Very important for `let` and `const`.

---

# Example

```js id="qjv7rx"
console.log(a);

let a = 10;
```

Output:

```txt id="n0mz3r"
ReferenceError
```

---

# Why?

Variable exists in memory but cannot be accessed before declaration.

This zone is called TDZ.

---

# Important Difference

## `var`

```js id="v22a1k"
console.log(a);

var a = 10;
```

Output:

```js id="m0iw65"
undefined
```

---

## `let`

```js id="j4p72x"
console.log(a);

let a = 10;
```

Output:

```txt id="epzzjb"
ReferenceError
```

---

# 12. Scope in Loops

---

# `var`

```js id="zlb8zb"
for (var i = 0; i < 3; i++) {}

console.log(i);
```

Output:

```js id="0p5spm"
3
```

---

# `let`

```js id="dgt8tv"
for (let i = 0; i < 3; i++) {}

console.log(i);
```

Output:

```txt id="d3x7wy"
ReferenceError
```

---

# 13. Common Interview Questions

---

## Q1. What is scope in JavaScript?

### Answer

> Scope determines where variables are accessible in code.

---

## Q2. Difference between function scope and block scope?

### Answer

* Function scope → accessible inside function only
* Block scope → accessible inside block only

---

## Q3. Is `var` block scoped?

### Answer

No. `var` is function scoped.

---

## Q4. What is scope chain?

### Answer

> Process of searching variables from current scope to parent scopes.

---

## Q5. What is lexical scope?

### Answer

> Functions can access variables from where they are physically written.

---

## Q6. What is shadowing?

### Answer

Inner variable hiding outer variable.

---

## Q7. What is TDZ?

### Answer

> Temporal Dead Zone is the period where `let` and `const` variables exist but cannot be accessed before declaration.

---

# 14. Real Interview-Level Example

```js id="c6cq6v"
let a = 100;

function outer() {
  let b = 200;

  function inner() {
    let c = 300;

    console.log(a);
    console.log(b);
    console.log(c);
  }

  inner();
}

outer();
```

This checks:

* Global scope
* Nested scope
* Scope chain
* Lexical scope

---

# 15. Important Memory Trick

## Scope

> "Where can variable be accessed?"

---

## Scope Chain

> "Where JS searches for variable."

---

## Lexical Scope

> "Where function was written."

---

# 16. What Interviewers Actually Expect

For fresher/frontend/full-stack interviews, they usually expect:

* Difference between global/function/block scope
* `var` vs `let` scope behavior
* Scope chain understanding
* Shadowing
* TDZ basics
* Nested function scope understanding

If you explain scope chain and `var` vs `let` confidently, your JS fundamentals already look strong.
