# Introduction to Recursion: Fibonacci Sequence

This lab demonstrates recursion by implementing a function that calculates
the **n-th number in the Fibonacci sequence**.

## Learning objectives

By the end of this lab, you should be able to:

- Explain recursion and identify recursive and base cases.
- Describe the Fibonacci sequence and its recursive definition.
- Implement a recursive Fibonacci function in JavaScript.
- Analyse the time and space complexity of the recursive solution.

## Fibonacci definition

The Fibonacci sequence begins with `0` and `1`. Each following number is the
sum of the previous two:

```text
0, 1, 1, 2, 3, 5, 8, 13, 21, 34, ...
```

The recursive definition is:

```text
fib(0) = 0
fib(1) = 1
fib(n) = fib(n - 1) + fib(n - 2), for n > 1
```

## Instructions

### 1. Open the starter file

Open `recursive_fibonacci.js` in the project folder. The file contains a
partially written `fib` function.

### 2. Implement the base cases

The base cases stop the recursion and return known values:

```js
if (n === 0) return 0;
if (n === 1) return 1;
```

### 3. Implement the recursive case

For every value greater than `1`, calculate the sum of the two preceding
Fibonacci numbers:

```js
return fib(n - 1) + fib(n - 2);
```

The complete function should be:

```js
function fib(n) {
    // Base cases
    if (n === 0) return 0;
    if (n === 1) return 1;

    // Recursive case
    return fib(n - 1) + fib(n - 2);
}
```

> Try implementing the function yourself before reviewing the solution.

### 4. Test the function

Add test calls and run the file:

```js
console.log(fib(5));  // 5
console.log(fib(10)); // 55
console.log(fib(15)); // 610
```

Save `recursive_fibonacci.js`, execute it, and confirm that the output matches
the expected values.

## Running the example

From a terminal in the project folder, run:

```bash
node recursive_fibonacci.js
```

## Efficiency

This basic recursive implementation makes repeated calls for the same values.
For example, `fib(5)` recalculates `fib(3)` and `fib(2)` several times.

- Time complexity: O(2^n)
- Space complexity: O(n), due to the recursion call stack

Memoization or an iterative implementation can improve performance for larger
values of `n`.

## Key takeaways

- Recursion solves a problem by calling the same function on smaller inputs.
- A base case provides a stopping condition.
- A recursive case breaks the problem into smaller instances.
- Simple recursive solutions may repeat work and become inefficient as `n`
  grows.