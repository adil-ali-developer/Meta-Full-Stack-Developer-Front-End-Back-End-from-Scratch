# Module 2: The Building Blocks of a Program

This README contains the review questions and answers for the **Module Quiz: The Building Blocks of a Program** in the Meta Coursera JavaScript course.

## Question 1

What data type is `x` in the following code?

```javascript
var x = {};
```

**Answer:** `Object`

`{}` is an object literal.

## Question 2

What will the following code output?

```javascript
try {
  console.log("hello);
} catch (e) {
  console.log("caught");
}
```

**Answer:** `Uncaught SyntaxError: Invalid or unexpected token`

JavaScript syntax errors cannot be handled by a `try...catch` block because the error occurs while the code is being parsed.

## Question 3

What value is printed by this code?

```javascript
var burger = ["bun", "beef", "lettuce", "tomato sauce", "onion", "bun"];
console.log(burger[2]);
```

**Answer:** `"lettuce"`

Array indices start at `0`, so index `2` refers to the third item.

## Question 4

How many methods does the `bicycle` object have?

```javascript
var bicycle = {
  wheels: 2,
  start: function() {},
  stop: function() {}
};
```

**Answer:** `2`

`wheels` is a property, while `start` and `stop` are methods.

## Question 5

What is printed when this code runs?

```javascript
try {
  throw new Error();
  console.log("Hello");
} catch (err) {
  console.log("Goodbye");
}
```

**Answer:** `"Goodbye"`

Throwing an error immediately transfers control to the `catch` block. The `console.log("Hello")` statement is never executed.

## Question 6

What kind of error occurs when a bracket is missing in JavaScript code?

**Answer:** `SyntaxError`

Missing brackets and other invalid code structure produce syntax errors.

## Question 7

Will the following code execute and provide an output?

```javascript
function add(a, b) {
  console.log(a + b);
}

add(3, "4");
```

**Answer:** Yes

The code executes, but JavaScript concatenates the values because `"4"` is a string. It prints `"34"` instead of `7`.

## Question 8

What is printed by this code?

```javascript
var result;
console.log(result);
```

**Answer:** `undefined`

A declared variable that has not been assigned a value contains `undefined`.

## Question 9

What is the output of this code?

```javascript
var str = "Hello";
console.log(str.match("jello"));
```

**Answer:** `null`

When no match is found, `String.match()` returns `null`.

## Question 10

What is the output of this code?

```javascript
try {
  Number(5).toPrecision(300);
} catch (e) {
  console.log("There was an error");
}
```

**Answer:** `"There was an error"`

`toPrecision()` throws a `RangeError` when the requested precision is outside the allowed range, so the `catch` block executes.
