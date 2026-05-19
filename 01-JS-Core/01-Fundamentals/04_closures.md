# JavaScript Closures — Complete Interview Preparation

Closures are one of the most important JavaScript interview topics.

Companies ask this because closures test whether you actually understand how JavaScript functions work internally.

---

# 1. First Understand Lexical Scope

Closures are impossible to understand without lexical scope.

---

# What is Lexical Scope?

A function can access variables from its parent scope.

Scope is determined by **where code is written**, not where it is called.

Example:

```js id="cfklgh"
function outer() {
  const name = "Harsh";

  function inner() {
    console.log(name);
  }

  inner();
}

outer();
```

Output:

```js id="yn3j4t"
Harsh
```

Why?

Because `inner()` is lexically inside `outer()`.

---

# Scope Chain

JavaScript searches variables like this:

```txt
Current Scope
   ↓
Parent Scope
   ↓
Global Scope
```

Example:

```js id="6zpj6l"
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

# 2. What is a Closure?

## Definition

A closure is:

> A function bundled together with its lexical environment.

OR simpler:

> A function remembers variables from its outer scope even after the outer function has finished execution.

---

# Basic Closure Example

```js id="l7q4fy"
function outer() {
  let count = 0;

  function inner() {
    count++;
    console.log(count);
  }

  return inner;
}

const counter = outer();

counter();
counter();
counter();
```

Output:

```js id="sp1nv5"
1
2
3
```

---

# Why Does This Work?

After `outer()` finishes, normally its variables should disappear.

But `inner()` still remembers `count`.

That remembered environment is called a **closure**.

---

# Visual Understanding

```txt
outer() executes
   |
   |-- count = 0
   |
   |-- returns inner function
            |
            |-- inner still remembers count
```

---

# Interview Line

> Closures allow functions to retain access to variables from their lexical scope even after the parent function has executed.

Very important line.

---

# 3. Real Internal Understanding

```js id="x2nh4q"
function test() {
  let x = 10;

  return function() {
    console.log(x);
  };
}

const fn = test();
```

When `test()` finishes:

Normally `x` should be destroyed.

But JS engine notices returned function depends on `x`.

So memory is preserved.

---

# 4. Private Variables Using Closures

Very common interview example.

```js id="6x2tln"
function createBankAccount() {
  let balance = 0;

  return {
    deposit(amount) {
      balance += amount;
      console.log(balance);
    },

    withdraw(amount) {
      balance -= amount;
      console.log(balance);
    }
  };
}

const account = createBankAccount();

account.deposit(100);
account.withdraw(30);
```

`balance` cannot be accessed directly.

```js id="wn16y6"
console.log(account.balance); // undefined
```

This creates data privacy.

---

# 5. Common Closure Use Cases

---

# A. Data Privacy

```js id="uq5eq0"
function counter() {
  let count = 0;

  return {
    increment() {
      count++;
    },

    getCount() {
      return count;
    }
  };
}
```

---

# B. Function Factories

Functions creating other functions.

```js id="59s94u"
function multiplyBy(x) {
  return function(y) {
    return x * y;
  };
}

const double = multiplyBy(2);

console.log(double(5));
```

Output:

```js id="ckc3hi"
10
```

---

# C. setTimeout Callbacks

```js id="8kjp7m"
function greet(name) {
  setTimeout(() => {
    console.log(`Hello ${name}`);
  }, 1000);
}

greet("Harsh");
```

Callback remembers `name`.

---

# D. Memoization

Closures help cache results.

```js id="h5q0sr"
function memoizedAdd() {
  let cache = {};

  return function(n) {
    if (cache[n]) {
      return cache[n];
    }

    cache[n] = n + 10;
    return cache[n];
  };
}
```

---

# E. React Hooks Internally

Hooks like `useState` rely heavily on closures.

Interviewers sometimes ask this.

---

# 6. Most Important Pitfall — Loop + Closure

Very famous interview question.

---

# Problem Example

```js id="gglx5g"
for (var i = 1; i <= 3; i++) {
  setTimeout(() => {
    console.log(i);
  }, 1000);
}
```

Output:

```js id="wwk5vq"
4
4
4
```

NOT:

```txt
1 2 3
```

---

# Why?

Because:

* `var` is function scoped
* All callbacks share same `i`
* Loop finishes first
* `i` becomes 4
* All closures print 4

---

# Solution 1 — Use `let`

```js id="kef9qn"
for (let i = 1; i <= 3; i++) {
  setTimeout(() => {
    console.log(i);
  }, 1000);
}
```

Output:

```txt
1
2
3
```

Because `let` creates new binding each iteration.

---

# Solution 2 — IIFE

Older interview solution.

```js id="v9pd3t"
for (var i = 1; i <= 3; i++) {
  (function(j) {
    setTimeout(() => {
      console.log(j);
    }, 1000);
  })(i);
}
```

---

# 7. Closure Memory Pitfall

Closures can accidentally keep memory alive.

Example:

```js id="m11n0n"
function hugeData() {
  let bigArray = new Array(1000000).fill("data");

  return function() {
    console.log(bigArray[0]);
  };
}
```

As long as returned function exists, `bigArray` remains in memory.

Can cause memory leaks.

---

# 8. Closures with Event Listeners

```js id="u6fuv8"
function attachEvent() {
  let count = 0;

  document.getElementById("btn")
    .addEventListener("click", () => {
      count++;
      console.log(count);
    });
}
```

Event listener remembers `count`.

---

# 9. Advanced Interview Question

## Question

What happens internally in closure?

### Answer

* Function keeps reference to outer lexical environment
* JS engine preserves needed variables in memory
* Garbage collector cannot remove them until closures are gone

---

# 10. Common Interview Questions

---

## Q1. What is closure?

### Answer

> A closure is a function that remembers variables from its lexical scope even after the outer function has finished execution.

---

## Q2. Why are closures useful?

### Answer

* Data hiding
* State management
* Function factories
* Callbacks
* Memoization

---

## Q3. Difference between scope and closure?

### Answer

* Scope defines variable accessibility
* Closure is function + preserved lexical environment

---

## Q4. Why does loop with `var` fail?

### Answer

Because all callbacks share same function-scoped variable.

---

## Q5. Can closures cause memory leaks?

### Answer

Yes, because closures preserve references in memory.

---

# 11. Real Interview-Level Example

```js id="6hv8a2"
function createCounter() {
  let count = 0;

  return {
    increment() {
      count++;
    },

    decrement() {
      count--;
    },

    value() {
      return count;
    }
  };
}

const counter = createCounter();

counter.increment();
counter.increment();

console.log(counter.value());
```

Output:

```js id="nq0l7x"
2
```

This question checks:

* Closures
* Lexical scope
* Encapsulation
* State persistence

---

# 12. Important Memory Trick

## Lexical Scope

> "I can access parent variables."

---

## Closure

> "I remember parent variables even after parent is gone."

---

# 13. What Interviewers Actually Expect

For fresher/frontend/full-stack roles, interviewers mainly expect:

* Proper closure definition
* Lexical scope understanding
* `var` loop pitfall
* Data hiding example
* Closure-based counter example
* Basic memory understanding

If you can explain closures confidently with examples, interviewers usually consider your JS fundamentals strong.
