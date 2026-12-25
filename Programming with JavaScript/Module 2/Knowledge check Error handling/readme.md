# JavaScript Error Handling Knowledge Check

This knowledge check reviews basic JavaScript error-handling concepts, including `null`, `undefined`, `try...catch`, `throw`, and common JavaScript error types.

**Score:** 100%  
**Passing score:** 80%

## Question 1

What is printed when the following code runs?

```javascript
var result = null;
console.log(result);
```

**Answer:** `null`

The variable is explicitly initialized with `null`, so `null` is printed.

## Question 2

What is printed when the following code runs?

```javascript
try {
  console.log("Hello");
} catch (err) {
  console.log("Goodbye");
}
```

**Answer:** `Hello`

No error is thrown inside the `try` block, so the `catch` block does not run.

## Question 3

Which error is thrown when a function receives an unsupported data type?

**Answer:** `TypeError`

A `TypeError` indicates that an operation or function received a value of an unsupported type.

## Question 4

What is printed when the following code runs?

```javascript
var x;

if (x === null) {
  console.log("null");
} else if (x === undefined) {
  console.log("undefined");
} else {
  console.log("ok");
}
```

**Answer:** `undefined`

An uninitialized variable has the value `undefined`.

## Question 5

What is printed when the following code runs?

```javascript
throw new Error();
console.log("Hello");
```

**Answer:** Nothing

Throwing an error stops normal execution, so `console.log("Hello")` does not run.

## Key Concepts

- `null` represents an intentionally empty or nonexistent value.
- `undefined` represents a variable that has not been assigned a value.
- A `try...catch` statement handles errors thrown inside the `try` block.
- `throw` creates and raises an error.
- `TypeError` occurs when a value is used in an incompatible context.
