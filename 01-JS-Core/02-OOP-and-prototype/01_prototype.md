## Prototypal Inheritance in JavaScript

JavaScript does **not** use classical inheritance like Java or C++.

Instead, objects inherit directly from other objects using a **prototype chain**.

Every object in JavaScript has an internal hidden link to another object called its **prototype**.

That’s the core idea of **prototypal inheritance**.

---

# 1. Understanding the Prototype Chain

Example:

```js
const animal = {
  eats: true
};

const dog = {
  bark: true
};

dog.__proto__ = animal;

console.log(dog.bark); // true
console.log(dog.eats); // true
```

### What happens internally?

JavaScript checks:

1. Does `dog` have `eats`?
   → No

2. Then it checks `dog.__proto__`
   → finds `animal`

3. `animal.eats`
   → true

This lookup process is called the:

# Prototype Chain

---

# Visual Representation

```txt
dog
 ↓
animal
 ↓
Object.prototype
 ↓
null
```

---

# 2. What is `__proto__`?

`__proto__` is a reference to the object's prototype.

```js
const obj = {};

console.log(obj.__proto__ === Object.prototype);
// true
```

It allows you to access the prototype object.

---

## Important Interview Point

`__proto__` is mostly considered legacy.

Prefer:

```js
Object.getPrototypeOf(obj)
Object.setPrototypeOf(obj, proto)
```

instead of directly using `__proto__`.

---

# 3. What is `prototype`?

This confuses almost everyone in interviews.

## Difference Between `prototype` and `__proto__`

| Thing       | Exists On | Purpose                               |
| ----------- | --------- | ------------------------------------- |
| `prototype` | Functions | Used when creating objects with `new` |
| `__proto__` | Objects   | Reference to parent prototype         |

---

# 4. Function Prototype

Every function automatically gets a `prototype` property.

```js
function User() {}

console.log(User.prototype);
```

Output:

```js
{
  constructor: User
}
```

---

# 5. How `new` Works

```js
function User(name) {
  this.name = name;
}

User.prototype.sayHi = function () {
  console.log("Hi");
};

const u1 = new User("Harsh");
```

Internally:

```txt
u1.__proto__ === User.prototype
```

So:

```js
u1.sayHi();
```

works because JS searches:

```txt
u1
 ↓
User.prototype
```

and finds `sayHi`.

---

# Visual Flow

```txt
u1
 ↓
User.prototype
 ↓
Object.prototype
 ↓
null
```

---

# 6. Real Interview-Level Understanding

## Example

```js
function Animal() {}

Animal.prototype.eat = function () {
  console.log("Eating");
};

const dog = new Animal();

dog.eat();
```

### Lookup Flow

JavaScript searches:

1. `dog.eat`
2. `dog.__proto__.eat`
3. Finds it in `Animal.prototype`

---

# 7. `Object.create()`

This is the cleanest way to create prototypal inheritance.

```js
const animal = {
  eats: true
};

const dog = Object.create(animal);

console.log(dog.eats); // true
```

---

## What does `Object.create()` do?

It creates a new object whose prototype is the provided object.

Equivalent idea:

```txt
dog.__proto__ = animal
```

---

# Visual

```txt
dog
 ↓
animal
 ↓
Object.prototype
```

---

# 8. Powerful Interview Example

```js
const person = {
  greet() {
    console.log(`Hello ${this.name}`);
  }
};

const user = Object.create(person);

user.name = "Harsh";

user.greet();
```

Output:

```txt
Hello Harsh
```

Why?

* `greet` not found in `user`
* JS checks prototype (`person`)
* Finds `greet`
* `this` becomes `user`

---

# 9. Prototype Chain Lookup Rules

When accessing:

```js
obj.someProp
```

JavaScript searches:

```txt
obj
↓
obj.__proto__
↓
parent.__proto__
↓
Object.prototype
↓
null
```

If not found:

```js
undefined
```

---

# 10. Important Built-in Prototype Chains

## Arrays

```js
const arr = [];

console.log(arr.__proto__ === Array.prototype);
```

Array methods come from:

```txt
arr
 ↓
Array.prototype
 ↓
Object.prototype
```

That’s why:

```js
arr.map()
arr.filter()
arr.push()
```

work.

---

# 11. Interview Trap Questions

---

## Q1: Difference between `prototype` and `__proto__`?

### Answer

* `prototype`
  → property of functions
  → used by `new`

* `__proto__`
  → property of objects
  → points to prototype object

---

## Q2: Does every object have `prototype`?

No.

```js
const obj = {};

console.log(obj.prototype); // undefined
```

Only functions have `prototype`.

---

## Q3: Does every object have `__proto__`?

Almost yes.

```js
const obj = {};

console.log(obj.__proto__);
```

---

## Q4: What is the end of prototype chain?

```txt
null
```

```js
Object.prototype.__proto__ // null
```

---

# 12. Modern Class Syntax Internally Uses Prototypes

```js
class User {
  sayHi() {
    console.log("Hi");
  }
}
```

Internally:

```js
User.prototype.sayHi = function() {}
```

Classes are syntactic sugar over prototypes.

---

# 13. Very Important Interview Concept

## Shared Methods

Why use prototypes?

Because methods are shared.

Bad:

```js
function User(name) {
  this.name = name;

  this.sayHi = function () {
    console.log("Hi");
  };
}
```

Every object gets a new copy of `sayHi`.

Better:

```js
User.prototype.sayHi = function () {
  console.log("Hi");
};
```

Now all objects share one method.

Memory efficient.

---

# 14. Manual Prototype Setting

```js
const animal = {
  eats: true
};

const dog = {};

Object.setPrototypeOf(dog, animal);

console.log(dog.eats);
```

---

# 15. Full Mental Model

```txt
Functions have:
  prototype

Objects have:
  __proto__

new keyword:
  connects object.__proto__ to Function.prototype
```

---

# 16. Most Important Interview Code

```js
function Person(name) {
  this.name = name;
}

Person.prototype.sayHello = function () {
  console.log(`Hello ${this.name}`);
};

const p1 = new Person("Harsh");

p1.sayHello();
```

---

# Internal Flow

```txt
p1 = {
  name: "Harsh"
}

p1.__proto__ = Person.prototype
```

Then lookup:

```txt
p1
 ↓
Person.prototype
 ↓
Object.prototype
 ↓
null
```

---

# 17. Frequently Asked Interview Questions

### Beginner

* What is prototypal inheritance?
* What is prototype chain?
* Difference between `prototype` and `__proto__`
* What does `new` do?

### Intermediate

* How does method lookup work?
* How does `Object.create()` work?
* Why are prototypes memory efficient?

### Advanced

* Implement inheritance manually
* Polyfills using prototypes
* How classes work internally

---

# 18. One-Line Revision Notes

## Prototypal Inheritance

Objects inherit from other objects via prototype chain.

---

## `__proto__`

Reference to parent prototype object.

---

## `prototype`

Property on constructor functions used by `new`.

---

## `Object.create(obj)`

Creates object whose prototype is `obj`.

---

## Prototype Chain

JavaScript searches properties upward until `null`.

---

# Final Interview Summary

```txt
Object → __proto__ → prototype object

Function → prototype property

new keyword:
  object.__proto__ = Function.prototype
```

