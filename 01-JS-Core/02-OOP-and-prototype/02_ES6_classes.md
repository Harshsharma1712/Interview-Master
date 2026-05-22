# ES6 Classes in JavaScript

ES6 introduced `class` syntax to make object-oriented programming easier to read.

But internally:

> Classes are still based on prototypes.

So this:

```js
class User {}
```

is basically syntactic sugar over:

```js
function User() {}
```

---

# 1. Basic Class Syntax

```js
class User {
  constructor(name) {
    this.name = name;
  }

  sayHi() {
    console.log(`Hi ${this.name}`);
  }
}

const u1 = new User("Harsh");

u1.sayHi();
```

---

# Internal Working

Internally JavaScript roughly converts this to:

```js
function User(name) {
  this.name = name;
}

User.prototype.sayHi = function () {
  console.log(`Hi ${this.name}`);
};
```

---

# Important Interview Point

Methods inside classes are stored on:

```js
User.prototype
```

NOT inside each object.

That makes them memory efficient.

---

# 2. Constructor

`constructor()` is a special method that runs automatically when using `new`.

```js
class User {
  constructor(name, age) {
    this.name = name;
    this.age = age;
  }
}
```

Usage:

```js
const u1 = new User("Harsh", 21);
```

---

# Visual Flow

```txt
new User("Harsh")

↓
Creates empty object

↓
this = empty object

↓
Runs constructor

↓
Returns object
```

---

# 3. Instance Methods

```js
class User {
  sayHello() {
    console.log("Hello");
  }
}
```

Stored in:

```txt
User.prototype.sayHello
```

---

# 4. `extends` (Inheritance)

`extends` allows one class to inherit another class.

---

## Example

```js
class Animal {
  eat() {
    console.log("Eating");
  }
}

class Dog extends Animal {
  bark() {
    console.log("Barking");
  }
}

const d = new Dog();

d.eat();
d.bark();
```

---

# Prototype Chain Internally

```txt
d
 ↓
Dog.prototype
 ↓
Animal.prototype
 ↓
Object.prototype
 ↓
null
```

That’s why `d.eat()` works.

---

# 5. `super`

`super` refers to the parent class.

Used for:

1. Calling parent constructor
2. Calling parent methods

---

# 6. `super()` in Constructor

```js
class Animal {
  constructor(name) {
    this.name = name;
  }
}

class Dog extends Animal {
  constructor(name, breed) {
    super(name);

    this.breed = breed;
  }
}

const d = new Dog("Tommy", "Labrador");

console.log(d.name);
```

---

# VERY IMPORTANT INTERVIEW RULE

Inside child constructor:

```js
super()
```

MUST be called before using `this`.

Wrong:

```js
constructor() {
  this.name = "abc"; // Error
}
```

Correct:

```js
constructor() {
  super();
  this.name = "abc";
}
```

---

# Why?

Because parent class initializes `this`.

---

# 7. Calling Parent Methods

```js
class Animal {
  speak() {
    console.log("Animal sound");
  }
}

class Dog extends Animal {
  speak() {
    super.speak();

    console.log("Dog barks");
  }
}

const d = new Dog();

d.speak();
```

Output:

```txt
Animal sound
Dog barks
```

---

# 8. Static Methods

Static methods belong to the class itself, not objects.

---

## Example

```js
class MathUtils {
  static add(a, b) {
    return a + b;
  }
}

console.log(MathUtils.add(2, 3));
```

---

# Important

This does NOT work:

```js
const m = new MathUtils();

m.add(); // Error
```

Because static methods are attached directly to the class.

---

# Visual

```txt
MathUtils.add()

NOT

instance.add()
```

---

# 9. Static vs Instance Methods

| Type            | Called On |
| --------------- | --------- |
| Instance Method | Object    |
| Static Method   | Class     |

---

## Example

```js
class User {
  static company() {
    return "Google";
  }

  greet() {
    return "Hi";
  }
}

const u = new User();

u.greet(); // works

User.company(); // works
```

---

# 10. Static Properties

```js
class AppConfig {
  static version = "1.0";
}

console.log(AppConfig.version);
```

---

# 11. Method Overriding

Child class can replace parent method.

```js
class Animal {
  sound() {
    console.log("Some sound");
  }
}

class Dog extends Animal {
  sound() {
    console.log("Bark");
  }
}

const d = new Dog();

d.sound();
```

Output:

```txt
Bark
```

---

# 12. `instanceof`

Checks inheritance.

```js
class Animal {}

class Dog extends Animal {}

const d = new Dog();

console.log(d instanceof Dog); // true
console.log(d instanceof Animal); // true
```

---

# 13. Private Fields (`#`)

Modern JS supports private fields.

```js
class Bank {
  #balance = 0;

  deposit(amount) {
    this.#balance += amount;
  }

  getBalance() {
    return this.#balance;
  }
}
```

Cannot access directly:

```js
bank.#balance // Error
```

---

# 14. Getters and Setters

```js
class User {
  constructor(name) {
    this._name = name;
  }

  get name() {
    return this._name;
  }

  set name(value) {
    this._name = value;
  }
}

const u = new User("Harsh");

console.log(u.name);

u.name = "Rahul";
```

---

# 15. Class Expression

```js
const User = class {
  sayHi() {
    console.log("Hi");
  }
};
```

---

# 16. Hoisting Difference

Functions:

```js
sayHi();

function sayHi() {}
```

Works.

Classes:

```js
const u = new User();

class User {}
```

Error.

Classes are NOT hoisted like functions.

---

# 17. Important Internal Understanding

This:

```js
class User {}
```

internally behaves like:

```js
function User() {}
```

And:

```js
User.prototype
```

still exists.

---

# Proof

```js
class User {}

console.log(typeof User); // function
```

---

# 18. Real Interview Example

```js
class Employee {
  constructor(name) {
    this.name = name;
  }

  work() {
    console.log(`${this.name} working`);
  }
}

class Developer extends Employee {
  constructor(name, tech) {
    super(name);

    this.tech = tech;
  }

  code() {
    console.log(`${this.name} coding in ${this.tech}`);
  }
}

const dev = new Developer("Harsh", "JavaScript");

dev.work();
dev.code();
```

---

# Prototype Flow

```txt
dev
 ↓
Developer.prototype
 ↓
Employee.prototype
 ↓
Object.prototype
 ↓
null
```

---

# 19. Most Asked Interview Questions

---

## Q1: Are JavaScript classes real classes?

No.

They are syntactic sugar over prototypes.

---

## Q2: Where are class methods stored?

Inside:

```txt
ClassName.prototype
```

---

## Q3: Difference between static and instance methods?

| Static                 | Instance         |
| ---------------------- | ---------------- |
| Called on class        | Called on object |
| Shared utility methods | Object behavior  |

---

## Q4: Why use `super()`?

To call parent constructor and initialize `this`.

---

## Q5: Can JavaScript support multiple inheritance?

No direct multiple inheritance for classes.

But can use:

* Mixins
* Composition

---

# 20. ES6 Class Mental Model

```txt
class
 ↓
constructor function
 ↓
prototype methods
 ↓
prototype chain
```

---

# Final Interview Revision Notes

## `class`

Cleaner syntax for constructor functions.

---

## `constructor`

Runs automatically when object created.

---

## `extends`

Creates inheritance.

---

## `super`

Calls parent constructor/methods.

---

## `static`

Method belongs to class itself.

---

## Internal Truth

```txt
Classes are prototypes underneath.
```

---

# One Extremely Important Interview Line

```txt
JavaScript uses prototypal inheritance even when using ES6 classes.
```
