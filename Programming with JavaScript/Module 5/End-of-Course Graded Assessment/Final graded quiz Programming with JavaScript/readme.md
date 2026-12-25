# Final Graded Quiz: Programming with JavaScript

This README contains the questions and answers from the final graded quiz for the Coursera **Programming with JavaScript** course.

## Question 1

What will the following JavaScript output?

```javascript
const a = 2;
const b = 4;

if (a == 2 && b == 8) {
    console.log("Green");
} else {
    console.log("Blue");
}
```

**Answer:** `Blue`

The `&&` operator requires both conditions to be true. Because `b` is `4`, the condition fails and the `else` block runs.

## Question 2

What will the following JavaScript output?

```javascript
var x = 2;
x += 5;
console.log(x);
```

**Answer:** `7`

The `+=` operator adds `5` to `x`, changing its value from `2` to `7`.

## Question 3

What is the data type of `x` in the following code?

```javascript
var x = "Hello";
```

**Answer:** `String`

Text enclosed in double quotes is a string.

## Question 4

What will the following JavaScript output?

```javascript
var x = 10;

if (x > 10) {
    console.log("Apple");
} else if (x > 5) {
    console.log("Pear");
} else {
    console.log("Orange");
}
```

**Answer:** `Pear`

The first condition is false because `x` is not greater than `10`. The second condition is true because `x` is greater than `5`.

## Question 5

What will the following JavaScript output?

```javascript
var result = 0;

for (var i = 0; i < 5; i++) {
    result += 2;
}

console.log(result);
```

**Answer:** `10`

The loop runs five times, and `2` is added to `result` on each iteration.

## Question 6

What will the following JavaScript output?

```javascript
var result;
console.log(result);
result = 7;
```

**Answer:** `undefined`

A variable declared with `var` but not assigned a value is `undefined`.

## Question 7

What will the following JavaScript output?

```javascript
function addTwo(a, b) {
    return a;
}

addTwo(5, 10);
```

**Answer:** `5`

The function returns only the first argument, `a`.

## Question 8

What will the following JavaScript output?

```javascript
var car = { mileage: 200 };
var carMileage = 100;

console.log(car.mileage);
```

**Answer:** `200`

The dot notation `car.mileage` reads the `mileage` property from the `car` object.

## Question 9

What will the following JavaScript output?

```javascript
var veggies = [];
veggies.push("parsley");
veggies.push("carrot");

console.log(veggies[2]);
```

**Answer:** `undefined`

The array has two items at indexes `0` and `1`. Index `2` does not exist, so the result is `undefined`.

## Question 10

Which HTML attribute is used to handle a click event?

**Answer:** `onclick`

The `onclick` attribute is used to execute JavaScript when an element is clicked.

## Question 11

How can you add an HTML attribute to an HTML element using JavaScript?

**Answer:** Use the `setAttribute` method on the element.

For example:

```javascript
element.setAttribute("id", "sub-heading");
```

## Question 12

When importing a module with the following code, must the `./addFive` path include a `.js` extension?

```javascript
const addFive = require("./addFive");
```

**Answer:** No

Node.js can resolve the file automatically, so the `.js` extension is optional when the target is a JavaScript file.
