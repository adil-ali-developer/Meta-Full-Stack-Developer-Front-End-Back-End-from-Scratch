# For Loops in JavaScript: Basics and Usage

This learning prompt introduces JavaScript `for` loops and explains how to use them to repeat code a known number of times.

## Learning goal

Use a `for` loop to:

- Initialize a counter.
- Evaluate whether the loop should continue.
- Update the counter after each iteration.
- Run a block of code repeatedly.

## For loop syntax

```javascript
for (initialization; condition; incrementOrDecrement) {
    // Code to repeat
}
```

### Example

```javascript
for (let i = 1; i <= 3; i++) {
    console.log(i);
}
```

Output:

```text
1
2
3
```

How the loop works:

1. `let i = 1` initializes the counter.
2. `i <= 3` checks whether the loop should continue.
3. `console.log(i)` runs for the current counter value.
4. `i++` increases the counter after each iteration.

## Countdown example

```javascript
for (let i = 10; i > 0; i--) {
    console.log(i);
}
```

`i--` decreases the counter by `1` after each iteration, creating a countdown.

## When to use a for loop

Use a `for` loop when you know in advance how many times the code should run.

Use a `while` loop when the number of iterations depends on a changing condition instead of a known counter.

## Practice prompt

Complete the following:

1. Print the numbers `1` through `5` using a `for` loop.
2. Print a countdown from `5` to `1`.
3. Print only the even numbers from `2` through `10`.
4. Explain what initialization, condition, and increment/decrement do.

## Quick knowledge check

### 1. What is the main difference between a `for` loop and writing repeated code manually?

**Answer:** A `for` loop automates repetition, so you do not need to write the same code multiple times.

### 2. What does the initialization part do?

**Answer:** It sets the loop counter's starting value.

### 3. What does this loop print?

```javascript
for (let i = 1; i <= 3; i++) {
    console.log(i);
}
```

**Answer:** It prints `1`, `2`, and `3`.

### 4. What does `i--` do?

**Answer:** It decreases `i` by `1` after each iteration.

### 5. When is a `for` loop most appropriate?

**Answer:** Use it when you know in advance how many times the loop should run.
