# Introduction to JavaScript - Module Quiz

## Quiz Results

- **Your grade:** 100%
- **Latest score:** 100%
- **Highest score:** 100%
- **Passing score:** 80%

---

## 1. Running JavaScript

**Question:** Can you run JavaScript in a web browser's developer-tools console?

**Answer:** True

The developer-tools console is useful for running JavaScript code and quickly testing snippets.

---

## 2. JavaScript Comments

**Question:** Which of the following are valid comments in JavaScript?

**Answers:**

- `// Comment` - single-line comment
- `/* Comment */` - multi-line comment

```javascript
// This is a single-line comment

/* This is a
   multi-line comment */
```

---

## 3. JavaScript Data Types

**Question:** Which of the following are valid data types in JavaScript?

**Answers:**

- `null`
- `boolean`
- `number`
- `string`

> `null` represents the intentional absence of a value. A boolean has the value `true` or `false`. A number represents both integers and decimals. A string represents a sequence of characters.

---

## 4. Logical AND Operator

**Question:** Which operator is the logical AND operator in JavaScript?

**Answer:** `&&`

The `&&` operator is used to evaluate whether multiple conditions are true.

---

## 5. Assignment Operator

**Question:** Which symbol is the assignment operator in JavaScript?

**Answer:** `=`

The `=` symbol assigns a value to a variable.

```javascript
var score = 100;
```

---

## 6. For-Loop Iterations

**Question:** How many times does the following code print `"Hello"`?

```javascript
for (var i = 0; i <= 5; i++) {
  console.log("Hello");
}
```

**Answer:** 6 times

The loop uses the values `0`, `1`, `2`, `3`, `4`, and `5`, so it runs six times.

---

## 7. Combined Comparison with AND

**Question:** What does the following code print?

```javascript
var i = 3;
var j = 5;

if (i == 3 && j < 5) {
  console.log("Hello");
} else {
  console.log("Goodbye");
}
```

**Answer:** `Goodbye`

The condition is false because `i == 3` is true, but `j < 5` is false. Because both sides of `&&` must be true, the `else` block runs.

---

## 8. Combined Comparison with OR

**Question:** What does the following code print?

```javascript
var i = 7;
var j = 2;

if (i < 7 || j < 5) {
  console.log("Hello");
} else {
  console.log("Goodbye");
}
```

**Answer:** `Hello`

The first condition, `i < 7`, is false. However, the second condition, `j < 5`, is true. With `||`, the condition is true when at least one side is true.

---

## 9. Logical NOT Operator

**Question:** What is the result of `!false`?

**Answer:** `true`

The `!` operator negates a boolean value. It changes `false` to `true`.

---

## 10. Logical OR Operator

**Question:** What does `||` represent in JavaScript?

**Answer:** Logical OR operator

The `||` operator evaluates to true when at least one of its conditions is true.
