# Refactoring `var` to `let` and `const`

## Introduction

JavaScript variables can be declared with `var`, `let`, or `const`. Although `var` was traditionally used, `let` and `const` provide block scope and clearer reassignment rules.

This lab focuses on converting code that uses `var` to modern JavaScript declarations while identifying and fixing common redeclaration, hoisting, and block-scoping errors.

## Goals

By the end of this lab, you will be able to:

- Explain the differences between `var`, `let`, and `const`.
- Choose an appropriate declaration for each variable.
- Identify redeclaration and hoisting issues.
- Fix variables that incorrectly use or escape block scope.
- Test refactored JavaScript code.

## Objectives

1. Replace `var` declarations with `const` when a value should not change.
2. Replace `var` declarations with `let` when a value must be reassigned.
3. Move declarations before code that uses them.
4. Use block scope to keep variables accessible only where needed.
5. Run the final code and verify its output.

## Instructions

### Part 1: Understand the original code

Open `var_to_let_const.js` in the project folder and review this initial code:

```javascript
var x = 5;
var x = 10;

console.log(a);
var a = 20;

if (true) {
    var z = 30;
}
console.log(z);

var b = 40;
b = 50;

var PI = 3.14;
PI = 3.14159;
```

Review the code for these issues:

- **Redeclaration:** `x` is declared twice with `var`, which is allowed but may hide mistakes.
- **Hoisting:** `a` is used before it is declared, so its value is `undefined` instead of `20`.
- **Block scope:** `z` is declared inside an `if` block but can be accessed outside it.
- **Reassignment:** `b` changes from `40` to `50`, so it needs a declaration that permits reassignment.
- **Constant misuse:** `PI` represents a constant value and should not be reassigned.

### Part 2: Refactor the code

#### Use `const` for values that should not change

Original:

```javascript
var PI = 3.14;
PI = 3.14159;
```

Refactored:

```javascript
const PI = 3.14159;
```

Use `const` because the value is not intended to change.

#### Use `let` for values that must be reassigned

Original:

```javascript
var b = 40;
b = 50;
```

Refactored:

```javascript
let b = 40;
b = 50;
```

Use `let` because the variable is reassigned.

#### Declare variables before use

Original:

```javascript
console.log(a);
var a = 20;
```

Refactored:

```javascript
let a = 20;
console.log(a);
```

Move the declaration and initialization before the `console.log()` statement so the value is always available.

#### Limit variables to block scope

Original:

```javascript
if (true) {
    var z = 30;
}
console.log(z);
```

Refactored:

```javascript
if (true) {
    let z = 30;
    console.log(z);
}
```

Because `z` is block-scoped with `let`, it cannot be used outside the `if` block.

#### Resolve redeclaration

The redeclaration of `x` should be resolved by keeping one declaration:

```javascript
const x = 10;
console.log(x);
```

## Part 3: Test the refactored code

Before reviewing the solution, try writing the complete refactored program yourself.

### Example solution

```javascript
const x = 10;
console.log("x:", x);

let a = 20;
console.log("a:", a);

if (true) {
    let z = 30;
    console.log("z:", z);
}

let b = 40;
b = 50;
console.log("b:", b);

const PI = 3.14159;
console.log("PI:", PI);
```

Run the program using the play button or your preferred JavaScript runner.

The expected output is:

```text
x: 10
a: 20
z: 30
b: 50
PI: 3.14159
```

## Key takeaways

- `var` is function-scoped and allows redeclaration.
- `let` is block-scoped and permits reassignment.
- `const` is block-scoped and does not permit reassignment.
- Declared variables should be initialized before they are used.
- Use `const` by default; use `let` only when reassignment is necessary.
- Avoid `var` in modern JavaScript.
