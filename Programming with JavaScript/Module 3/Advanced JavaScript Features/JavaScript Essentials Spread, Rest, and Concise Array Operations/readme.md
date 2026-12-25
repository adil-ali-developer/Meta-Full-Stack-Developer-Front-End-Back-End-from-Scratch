# JavaScript Essentials: Spread, Rest, and Concise Array Operations

This lab demonstrates how JavaScript's spread and rest syntax can simplify array handling, destructuring, function arguments, and array merging.

## Learning Objectives

By the end of this lab, you should be able to:

- Use array destructuring with the rest syntax
- Collect an unknown number of function arguments with the rest operator
- Merge arrays with the spread operator
- Write concise and readable ES6 JavaScript

## Prerequisites

- Basic JavaScript syntax
- Familiarity with arrays and functions
- Node.js or a JavaScript-capable code runner

## Lab Tasks

### Part 1: Separate Array Elements

Given the following array:

```javascript
const topSixRestaurants = [
    "Chick-fil-A",
    "In-N-Out",
    "Chipotle",
    "McDonald's",
    "Taco Bell",
    "KFC",
];
```

Destructure the array so that:

- `first` contains `"Chick-fil-A"`
- `second` contains `"In-N-Out"`
- `third` contains `"Chipotle"`
- `remaining` contains the final three restaurants

Print the values with `console.log`:

```javascript
console.log(`First restaurant: ${first}`);
console.log(`Second restaurant: ${second}`);
console.log(`Third restaurant: ${third}`);
console.log(`Remaining restaurants: ${remaining}`);
```

### Part 2: Handle Unknown Function Arguments

Create a function named `unknownArgs` that accepts any number of arguments using the rest operator.

```javascript
function unknownArgs(...args) {
    // Add your implementation here
}
```

The function should iterate over `args` and print every argument.

Test it with numbers and strings:

```javascript
unknownArgs(1, 2, 3, 4, 5);
unknownArgs("a", "b", "c");
```

### Part 3: Merge Arrays

Given these arrays:

```javascript
const favoriteBaseballTeams = [
    "Yankees",
    "Mets",
    "Dodgers",
    "Giants",
    "Red Sox",
    "Cubs",
];

const favoriteFootballTeams = [
    "Patriots",
    "Giants",
    "Jets",
    "Eagles",
    "Steelers",
    "Cowboys",
];
```

Merge both arrays into a new array named `favoriteTeams` using the spread operator, then print it.

## Solutions

> Try completing each part before viewing the solution.

### Part 1 Solution

```javascript
const topSixRestaurants = [
    "Chick-fil-A",
    "In-N-Out",
    "Chipotle",
    "McDonald's",
    "Taco Bell",
    "KFC",
];

const [first, second, third, ...remaining] = topSixRestaurants;

console.log(`First restaurant: ${first}`);
console.log(`Second restaurant: ${second}`);
console.log(`Third restaurant: ${third}`);
console.log(`Remaining restaurants: ${remaining}`);
```

### Part 2 Solution

```javascript
function unknownArgs(...args) {
    for (let i = 0; i < args.length; i++) {
        console.log(args[i]);
    }
}

unknownArgs(1, 2, 3, 4, 5);
unknownArgs("a", "b", "c");
```

### Part 3 Solution

```javascript
const favoriteBaseballTeams = [
    "Yankees",
    "Mets",
    "Dodgers",
    "Giants",
    "Red Sox",
    "Cubs",
];

const favoriteFootballTeams = [
    "Patriots",
    "Giants",
    "Jets",
    "Eagles",
    "Steelers",
    "Cowboys",
];

const favoriteTeams = [...favoriteBaseballTeams, ...favoriteFootballTeams];

console.log("Favorite Teams:", favoriteTeams);
```

## Key Takeaways

- The rest syntax in array destructuring gathers remaining values into an array.
- The rest operator in a function collects any number of arguments.
- The spread operator expands array elements and provides a concise way to merge arrays.
- Spread and rest syntax make JavaScript code shorter, clearer, and more reusable.
