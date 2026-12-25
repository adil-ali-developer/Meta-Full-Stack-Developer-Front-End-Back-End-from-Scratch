# Working with Arrays and Objects: A Destructuring Exercise

## Introduction

JavaScript destructuring is a concise way to extract values from arrays and objects and assign them to variables.

In this lab, you will practice:

- Array destructuring
- Object destructuring
- Template literals
- Debugging destructuring syntax

## Learning Objectives

By the end of this lab, you should be able to:

- Extract values from nested arrays using destructuring.
- Extract properties from objects using destructuring.
- Use destructured values in template literals.
- Identify and fix common destructuring mistakes.

## Project Files

Open the following files:

- `Arrays_Objects/array_destructuring.js`
- `Arrays_Objects/object_destructuring.js`

## Part 1: Array Destructuring

### Array Destructuring

Array destructuring assigns array values to variables based on their positions.

```javascript
const item = ["Laptop", 1000];
const [name, price] = item;

console.log(name);  // Laptop
console.log(price); // 1000
```

The provided array contains products and their prices:

```javascript
const products = [
    ["Laptop", 1000],
    ["Phone", 500],
    ["Tablet", 700]
];
```

### Your Task

Extract the name and price of the second product. Print the values in this format:

```text
Second product: Phone
Second product price: 500
```

Use the following structure:

```javascript
console.log(`Second product: ${secondProductName}`);
console.log(`Second product price: ${secondProductPrice}`);
```

> Try completing the exercise before viewing the solution.

<details>
<summary>Show solution</summary>

```javascript
// Array of arrays containing product names and prices
const products = [
    ["Laptop", 1000],
    ["Phone", 500],
    ["Tablet", 700]
];

// Destructure the second product
const [, [secondProductName, secondProductPrice]] = products;

console.log(`Second product: ${secondProductName}`);
console.log(`Second product price: ${secondProductPrice}`);
```

**Output**

```text
Second product: Phone
Second product price: 500
```

</details>

## Part 2: Object Destructuring

### Object Destructuring

Object destructuring extracts selected properties from an object and creates variables with the property names.

```javascript
const review = {
    title: "Great Service",
    author: "Jane Smith"
};

const { title, author } = review;

console.log(title);  // Great Service
console.log(author); // Jane Smith
```

The provided review object is:

```javascript
const review = {
    title: "Amazing Product",
    description: "This product exceeded my expectations.",
    author: "John Doe",
    timePosted: "2024-11-24"
};
```

### Your Task

Extract `author`, `title`, and `timePosted` from the object. Print a sentence in this format:

```text
John Doe posted a review titled, Amazing Product at 2024-11-24.
```

Use the following structure:

```javascript
console.log(`${author} posted a review titled, ${title} at ${timePosted}.`);
```

> Try completing the exercise before viewing the solution.

<details>
<summary>Show solution</summary>

```javascript
// Object representing a review
const review = {
    title: "Amazing Product",
    description: "This product exceeded my expectations.",
    author: "John Doe",
    timePosted: "2024-11-24"
};

// Destructure properties from the review object
const { author, title, timePosted } = review;

console.log(`${author} posted a review titled, ${title} at ${timePosted}.`);
```

**Output**

```text
John Doe posted a review titled, Amazing Product at 2024-11-24.
```

</details>

## Running the Exercise

1. Open `array_destructuring.js`.
2. Add the destructuring code and run the file.
3. Confirm that the console output matches the expected output.
4. Open `object_destructuring.js`.
5. Add the destructuring code and run the file.
6. Confirm that the console output matches the expected output.

## Key Takeaways

- Array destructuring extracts values by position.
- Object destructuring extracts properties by name.
- Template literals make it easier to build dynamic strings.
- The rest syntax was not needed in this exercise; each required value is named explicitly.
