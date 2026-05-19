# JavaScript Data Types & Type Coercion — Interview Preparation

This topic is extremely important because JavaScript behaves differently from many languages due to:

* dynamic typing
* implicit coercion
* reference behavior

Interviewers ask tricky questions from this area very often.

---

# 1. What are Data Types in JavaScript?

JavaScript has **2 categories** of data types:

1. Primitive Types
2. Reference (Non-Primitive) Types

---

# 2. Primitive Data Types

These store actual values directly.

JavaScript has 7 primitive types:

| Type      | Example         |
| --------- | --------------- |
| String    | `"hello"`       |
| Number    | `10`, `3.14`    |
| Boolean   | `true`, `false` |
| Undefined | `undefined`     |
| Null      | `null`          |
| BigInt    | `123n`          |
| Symbol    | `Symbol()`      |

Example:

```js id="2y2eqm"
let name = "Harsh";
let age = 21;
let isStudent = true;
let x;
let y = null;
```

---

# 3. Reference (Non-Primitive) Types

These are stored by reference (memory address).

Main reference types:

* Object
* Array
* Function
* Date
* Map
* Set

Example:

```js id="q79mgp"
const user = {
  name: "Harsh"
};

const arr = [1, 2, 3];

function greet() {
  console.log("Hello");
}
```

---

# 4. Primitive vs Reference Types

| Feature    | Primitive | Reference    |
| ---------- | --------- | ------------ |
| Stored By  | Value     | Reference    |
| Mutable    | No        | Yes          |
| Comparison | By value  | By reference |
| Memory     | Stack     | Heap         |

---

# 5. Primitive Copy Behavior

Primitive values create copies.

```js id="0w5kxu"
let a = 10;
let b = a;

b = 20;

console.log(a); // 10
console.log(b); // 20
```

Because:

* `b` gets a copy of `a`

---

# 6. Reference Copy Behavior

Objects share memory references.

```js id="g6o6p5"
const obj1 = {
  name: "Harsh"
};

const obj2 = obj1;

obj2.name = "JS";

console.log(obj1.name);
```

Output:

```txt id="h3xjcb"
JS
```

Because both variables point to same object.

---

# 7. Comparing Objects

## Important Interview Question

```js id="8rhn2i"
{} === {}
```

Output:

```txt id="0ag4dg"
false
```

Why?

Because objects are compared by reference, not content.

Even:

```js id="o03pmh"
[] === []
```

is:

```txt id="9dv1e0"
false
```

---

# 8. `typeof` Operator

Used to check data type.

Examples:

```js id="ud50a7"
typeof "hello"; // string
typeof 10; // number
typeof true; // boolean
typeof undefined; // undefined
typeof {}; // object
typeof []; // object
typeof function(){}; // function
```

---

# 9. Famous JavaScript Interview Question

```js id="b49y6d"
typeof null
```

Output:

```txt id="g0ghod"
"object"
```

This is a historical JavaScript bug.

---

# 10. Type Coercion

Type coercion means:

> JavaScript automatically converts one type into another when needed.

Two types:

1. Implicit coercion
2. Explicit coercion

---

# 11. Implicit Coercion

JavaScript converts automatically.

---

## String + Number

```js id="wt07o4"
"5" + 1
```

Output:

```txt id="mxv4ub"
"51"
```

Because `+` prefers string concatenation.

---

## Other Operators Convert to Number

```js id="g76q3d"
"5" - 1
```

Output:

```txt id="pvd0n8"
4
```

Because `-` converts strings to numbers.

---

# 12. Weird JavaScript Coercion Examples

---

## Example 1

```js id="1oqlrk"
true + true
```

Output:

```txt id="w2nrlv"
2
```

Because:

* `true` becomes `1`

---

## Example 2

```js id="2mjsow"
true + false
```

Output:

```txt id="dls4sr"
1
```

---

## Example 3

```js id="j3wjlo"
null + 1
```

Output:

```txt id="qfkpwq"
1
```

Because:

* `null` becomes `0`

---

## Example 4

```js id="q2z7b1"
undefined + 1
```

Output:

```txt id="k9a9v9"
NaN
```

---

## Example 5

```js id="x2x67f"
[] + []
```

Output:

```txt id="if5rbv"
""
```

Both arrays convert to empty strings.

---

## Example 6

```js id="j4h25r"
[] + {}
```

Output:

```txt id="lm1mb5"
"[object Object]"
```

---

# 13. `==` vs `===`

This is one of the MOST IMPORTANT interview questions.

---

# `==` (Loose Equality)

* compares values after type coercion

Example:

```js id="6grw5r"
5 == "5"
```

Output:

```txt id="kk9zq4"
true
```

Because string converts to number.

---

# `===` (Strict Equality)

* compares value AND type
* NO coercion

Example:

```js id="2x9p6e"
5 === "5"
```

Output:

```txt id="hux3u7"
false
```

---

# 14. Important Equality Examples

---

## Example 1

```js id="h2j4lg"
false == 0
```

Output:

```txt id="bgavh6"
true
```

---

## Example 2

```js id="jlwm5v"
"" == 0
```

Output:

```txt id="z26l7z"
true
```

---

## Example 3

```js id="9e2vlc"
null == undefined
```

Output:

```txt id="1nmn2l"
true
```

But:

```js id="z79wdq"
null === undefined
```

is:

```txt id="nxxotf"
false
```

---

## Example 4

```js id="zw0vf3"
[] == false
```

Output:

```txt id="nypd73"
true
```

Very famous JS weirdness.

---

# 15. Interview Rule

## ALWAYS prefer `===`

Because:

* predictable
* safer
* avoids coercion bugs

Modern production code mostly uses strict equality.

---

# 16. Explicit Type Conversion

Manually converting types.

---

## String to Number

```js id="8t9l0p"
Number("5")
```

---

## Number to String

```js id="h7vgta"
String(10)
```

---

## Boolean Conversion

```js id="5tuvn6"
Boolean(1); // true
Boolean(0); // false
```

---

# 17. Truthy and Falsy Values

JavaScript treats some values as `false`.

---

# Falsy Values

Only 8 falsy values:

```js id="kn40pv"
false
0
-0
0n
""
null
undefined
NaN
```

Everything else is truthy.

---

# 18. Examples

```js id="0r8k4z"
if ("hello") {
  console.log("Truthy");
}
```

Runs because non-empty string is truthy.

---

```js id="mzt8xq"
if ([]) {
  console.log("Truthy");
}
```

Arrays are truthy.

Even empty arrays.

---

# 19. `NaN`

Means:

> Not a Number

```js id="qvr8zc"
Number("hello")
```

Output:

```txt id="8d7qte"
NaN
```

Special property:

```js id="md8on3"
NaN === NaN
```

Output:

```txt id="lbw4si"
false
```

To check NaN:

```js id="eh6ocw"
Number.isNaN(value)
```

---

# 20. Memory Visualization

---

## Primitive

```txt id="a0fuxj"
a = 10
b = 10
```

Separate copies.

---

## Reference

```txt id="sc8jvx"
obj1 ----\
          ---> same object in heap
obj2 ----/
```

---

# 21. Important Interview Questions

---

## Q1

```js id="mryi2k"
console.log(typeof []);
```

Answer:

```txt id="xbz6qo"
object
```

---

## Q2

```js id="4k8nmj"
console.log([] == false);
```

Answer:

```txt id="t6lj5w"
true
```

---

## Q3

```js id="kn3tlf"
console.log("5" + 1);
```

Answer:

```txt id="cw2c1q"
"51"
```

---

## Q4

```js id="8j64xa"
console.log("5" - 1);
```

Answer:

```txt id="0g00xt"
4
```

---

## Q5

```js id="7fj8vt"
const a = {};
const b = {};

console.log(a === b);
```

Answer:

```txt id="l9c0o0"
false
```

---

# 22. Best Practices

## Use:

* `===` instead of `==`
* explicit conversion when needed
* `Number.isNaN()`
* `Array.isArray()`

---

# 23. Professional Interview Explanation

If interviewer asks:

> “Why does `[] == false` return true?”

You can explain:

1. `[]` converts to `""`
2. `""` converts to `0`
3. `false` converts to `0`
4. `0 == 0`

So result becomes `true`.

That explanation impresses interviewers.

---

# One-Line Revision Notes

* Primitive → stored by value
* Reference → stored by memory reference
* Objects compare by reference
* `==` allows coercion
* `===` checks type + value
* `null == undefined` → true
* `typeof null` → object
* arrays are objects
* empty array is truthy
* prefer strict equality `===`
