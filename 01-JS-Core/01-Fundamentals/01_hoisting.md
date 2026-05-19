# `var`, `let`, `const` and Hoisting — Interview Preparation

This topic is one of the most asked JavaScript interview areas because it tests whether you actually understand how JavaScript executes code internally.

---

# 1. What is Hoisting?

Hoisting means:

> During the execution context creation phase, JavaScript moves declarations to memory before code execution.

But **behavior differs** for:

* `var`
* `let`
* `const`
* functions

---

# 2. `var`

## Characteristics

* Function scoped
* Can be redeclared
* Can be reassigned
* Hoisted and initialized with `undefined`

Example:

```js
console.log(a); // undefined

var a = 10;

console.log(a); // 10
```

### What actually happens internally?

JavaScript behaves like:

```js
var a; // hoisted

console.log(a); // undefined

a = 10;
```

---

# 3. `let`

## Characteristics

* Block scoped
* Cannot be redeclared in same scope
* Can be reassigned
* Hoisted BUT not initialized

Example:

```js
console.log(a); // ReferenceError

let a = 10;
```

This happens because of the **Temporal Dead Zone (TDZ)**.

---

# 4. `const`

## Characteristics

* Block scoped
* Cannot be redeclared
* Cannot be reassigned
* Must be initialized during declaration
* Hoisted BUT inside TDZ until initialization

Example:

```js
const a = 10;

a = 20; // TypeError
```

---

# 5. Scope in JavaScript

There are mainly 3 types:

---

## A. Global Scope

Accessible everywhere.

```js
var a = 10;

function test() {
  console.log(a);
}

test();
```

---

## B. Function Scope

`var` is function scoped.

```js
function test() {
  var a = 10;
}

console.log(a); // Error
```

---

## C. Block Scope

`let` and `const` are block scoped.

```js
{
  let a = 10;
  const b = 20;
}

console.log(a); // Error
console.log(b); // Error
```

Blocks:

* `{}`
* `if`
* `for`
* `while`
* `switch`

---

# 6. Difference Between `var`, `let`, and `const`

| Feature                     | var         | let   | const |
| --------------------------- | ----------- | ----- | ----- |
| Scope                       | Function    | Block | Block |
| Redeclare                   | Yes         | No    | No    |
| Reassign                    | Yes         | Yes   | No    |
| Hoisted                     | Yes         | Yes   | Yes   |
| Initialized During Hoisting | `undefined` | No    | No    |
| TDZ                         | No          | Yes   | Yes   |

---

# 7. Temporal Dead Zone (TDZ)

The time between:

* entering scope
* and variable initialization

is called TDZ.

Example:

```js
{
  // TDZ starts

  console.log(a); // ReferenceError

  let a = 10;

  // TDZ ends
}
```

---

# 8. Why `let` and `const` were introduced?

Problems with `var`:

---

## A. Accidental Global Variables

```js
function test() {
  x = 10;
}

test();

console.log(x); // global variable created
```

---

## B. No Block Scope

```js
if (true) {
  var a = 10;
}

console.log(a); // 10
```

This causes bugs.

---

## C. Loop Closure Problems

```js
for (var i = 0; i < 3; i++) {
  setTimeout(() => {
    console.log(i);
  }, 100);
}
```

Output:

```txt
3
3
3
```

Because same `i` is shared.

With `let`:

```js
for (let i = 0; i < 3; i++) {
  setTimeout(() => {
    console.log(i);
  }, 100);
}
```

Output:

```txt
0
1
2
```

---

# 9. Hoisting Behavior Comparison

## `var`

```js
console.log(a);

var a = 5;
```

Output:

```txt
undefined
```

---

## `let`

```js
console.log(a);

let a = 5;
```

Output:

```txt
ReferenceError
```

---

## `const`

```js
console.log(a);

const a = 5;
```

Output:

```txt
ReferenceError
```

---

# 10. Important Interview Trick Questions

---

## Q1

```js
var a = 1;

function test() {
  console.log(a);

  var a = 2;
}

test();
```

Output?

### Answer

```txt
undefined
```

Because inside function:

```js
function test() {
  var a;
  console.log(a);
  a = 2;
}
```

---

## Q2

```js
let a = 10;

{
  console.log(a);

  let a = 20;
}
```

Output?

### Answer

```txt
ReferenceError
```

Inner `a` shadows outer `a` and stays in TDZ.

---

## Q3

```js
const obj = {
  name: "Harsh"
};

obj.name = "JS";
```

Allowed?

### Answer

YES.

Because `const` prevents reassignment of reference, not object mutation.

---

# 11. Shadowing

When inner scope variable hides outer scope variable.

```js
let a = 10;

function test() {
  let a = 20;

  console.log(a);
}

test();
```

Output:

```txt
20
```

---

# 12. Illegal Shadowing

```js
let a = 10;

{
  var a = 20;
}
```

This gives error because:

* `var` is function/global scoped
* conflicts with outer `let`

---

# 13. Best Practices

## Use:

* `const` by default
* `let` when value changes
* avoid `var`

Modern production code rarely uses `var`.

---

# 14. Real Interview Explanation (Important)

If interviewer asks:

> “Are `let` and `const` hoisted?”

Correct answer:

> Yes, they are hoisted, but they remain in the Temporal Dead Zone until initialization, unlike `var` which gets initialized with `undefined`.

This is the professional answer interviewers expect.

---

# 15. Most Important Things to Remember

## `var`

* function scoped
* hoisted with `undefined`

## `let`

* block scoped
* TDZ exists

## `const`

* block scoped
* TDZ exists
* no reassignment

## Hoisting

* declarations moved to memory
* initialization behavior differs

---

# Practice Questions

Try predicting outputs without running code.

---

## 1

```js
console.log(a);

var a = 5;
```

---

## 2

```js
console.log(a);

let a = 5;
```

---

## 3

```js
{
  var a = 10;
}

console.log(a);
```

---

## 4

```js
{
  let a = 10;
}

console.log(a);
```

---

## 5

```js
for (var i = 0; i < 3; i++) {
  setTimeout(() => console.log(i), 0);
}
```

---

## 6

```js
for (let i = 0; i < 3; i++) {
  setTimeout(() => console.log(i), 0);
}
```

---

# One-Line Revision Notes

* `var` → function scope + hoisted with `undefined`
* `let` → block scope + TDZ
* `const` → block scope + no reassignment
* TDZ → access before initialization
* `let/const` are hoisted but uninitialized
* `var` can cause scope bugs
* prefer `const` in modern JS