# Array and Object Iteration Lab

## Introduction

In this lab, you will use JavaScript iteration statements to work with arrays and objects.

You will learn:

- How to use `for...of` with arrays.
- How to use `for...of` with an object's own keys.
- How to use `for...in` to include prototype properties.
- How JavaScript property inheritance affects iteration.
- How to organize iteration logic in reusable functions.

## Learning objectives

By the end of this lab, you will be able to:

1. Iterate over array values with `for...of`.
2. Iterate over an object's own properties with `Object.keys()` and `for...of`.
3. Iterate over own and inherited properties with `for...in`.
4. Explain the difference between own and inherited properties.
5. Use template literals to format console output.

## Lab setup

Open `solution.js` in the `LEARN` folder. Write all code in this file unless your instructor provides different instructions.

## Task 1: Iterate over an array

### Objective

Use `for...of` to iterate over an array of dairy products.

### Instructions

1. Create the following array in the global scope:

```javascript
var dairy = [
  'cheese',
  'sour cream',
  'milk',
  'yogurt',
  'ice cream',
  'milkshake'
];
```

2. Create a function named `logDairy()` that takes no parameters.
3. Inside the function, use `for...of` to iterate over `dairy`.
4. Log each array item to the console.
5. Call `logDairy()` after defining it.

```javascript
function logDairy() {
  for (var item of dairy) {
    console.log(item);
  }
}

logDairy();
```

### Expected output

```text
cheese
sour cream
milk
yogurt
ice cream
milkshake
```

## Task 2: Iterate over an object's own properties

### Objective

Use `for...of` with `Object.keys()` to iterate over the `bird` object's own properties.

### Instructions

1. Define `animal` and `bird` in the global scope:

```javascript
const animal = {
  canJump: true
};

const bird = Object.create(animal);
bird.canFly = true;
bird.hasFeathers = true;
```

2. Create a function named `birdCan()` that takes no parameters.
3. Use `Object.keys(bird)` and `for...of` to iterate over the own properties of `bird`.
4. Log each property name and value using the format `key: value`.
5. Call `birdCan()` after defining it.

```javascript
function birdCan() {
  for (var property of Object.keys(bird)) {
    console.log(`${property}: ${bird[property]}`);
  }
}

birdCan();
```

### Expected output

```text
canFly: true
hasFeathers: true
```

## Task 3: Iterate over own and prototype properties

### Objective

Use `for...in` to iterate over the `bird` object's own properties and inherited properties.

### Instructions

Using the same global `animal` and `bird` objects from Task 2:

1. Create a function named `animalCan()` that takes no parameters.
2. Use `for...in` to iterate over every enumerable property available on `bird`.
3. Log each property name and value using the format `key: value`.
4. Call `animalCan()` after defining it.

```javascript
function animalCan() {
  for (var property in bird) {
    console.log(`${property}: ${bird[property]}`);
  }
}

animalCan();
```

### Expected output

```text
canFly: true
hasFeathers: true
canJump: true
```

## How to run the lab

1. Save `solution.js`.
2. Click the **Run Code** button in the top-right corner of the editor.
3. Check the console output against the expected output above.

## Key takeaways

- Use `for...of` to iterate over arrays and other iterables.
- Use `Object.keys()` with `for...of` when you only want an object's own enumerable properties.
- Use `for...in` to include inherited enumerable properties.
- Prototype properties can make `for...in` include values you do not intend to process.
- Encapsulate iteration in functions to keep your code reusable and readable.

## Submission

1. Save `solution.js`.
2. Click **Submit Assignment** in the Lab toolbar.
3. Check the **Grades** tab for automated feedback after submission.
