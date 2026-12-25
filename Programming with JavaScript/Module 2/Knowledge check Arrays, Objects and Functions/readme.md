# Knowledge Check: Arrays, Objects, and Functions

This README contains the questions and answers from the JavaScript knowledge check on arrays, objects, and functions.

**Score:** 100%  
**Latest:** 100%  
**Highest:** 100%  
**Passing score:** 80%

---

## Question 1

What data type is the variable `item`?

```javascript
var item = [];
```

**Answer:** Array

`[]` is the array literal syntax. Arrays are a specialized type of object in JavaScript.

---

## Question 2

What is the value of `result`?

```javascript
var result = "Hello".indexOf("l");
```

**Answer:** `2`

Indices start at `0`, so the first occurrence of `"l"` is at index `2`.

---

## Question 3

How many items are in the `clothes` array after this code runs?

```javascript
var clothes = [];
clothes.push("gray t-shirt");
clothes.push("green scarf");
clothes.pop();
clothes.push("slippers");
clothes.pop();
clothes.push("boots");
clothes.push("old jeans");
```

**Answer:** `3`

Five items are added with `push()`, and two items are removed with `pop()`. The result contains three items.

---

## Question 4

What value is printed to the console?

```javascript
var food = [];
food.push("Chocolate");
food.push("Ice cream");
food.push("Donut");

console.log(food[1]);
```

**Answer:** `Ice cream`

Array indices start at `0`, so the value at index `1` is `"Ice cream"`.

---

## Question 5

How many properties does the `dog` object have after this code runs?

```javascript
var dog = {
    color: "brown",
    height: 30,
    length: 60
};
dog["type"] = "corgi";
```

**Answer:** `4`

The object begins with three properties: `color`, `height`, and `length`. Adding `type` creates a fourth property.

---

## Question 6

In the following function, what are `a` and `b` known as?

```javascript
function add(a, b) {
    return a + b;
}
```

**Answer:** Parameters

Parameters are the input values defined in a function.

---

## Question 7

Which of the following are functions of the `Math` object?

**Answers:**

- `random()`
- `round()`
- `sqrt()`

```javascript
Math.random(); // Returns a random number between 0.0 and 1.0
Math.round();  // Rounds a decimal number to the nearest integer
Math.sqrt();   // Returns the square root of a number
```

`trim()` is not a method of the `Math` object; it is a method of JavaScript strings.
