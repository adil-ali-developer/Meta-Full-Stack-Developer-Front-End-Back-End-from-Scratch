# Knowledge Check: Conditionals and Loops

## Score

**Latest score:** 100%  
**Highest score:** 100%  
**Required to pass:** 80%

## Questions and Answers

### 1. If `i` is `3`, what will this code print?

```javascript
if (i < 5) {
  console.log("Hello");
} else {
  console.log("Goodbye");
}
```

**Answer:** `Hello`

**Explanation:** The condition `i < 5` is true for `i = 3`, so the code inside the `if` block runs.

---

### 2. If `i` is `1`, what will this code print?

```javascript
if (i == 0 && i == 1) {
  console.log("Hello");
} else {
  console.log("Goodbye");
}
```

**Answer:** `Goodbye`

**Explanation:** `i` cannot be equal to both `0` and `1` at the same time. The `&&` condition is false, so the `else` block runs.

---

### 3. How many times will this code print `Hello`?

```javascript
for (i = 0; i < 2; i++) {
  console.log("Hello");
}
```

**Answer:** `2` times

**Explanation:** The loop iterates while `i < 2`, which occurs for `i = 0` and `i = 1`.

---

### 4. How many times will this code print `Hello`?

```javascript
var i = 0;

while (i < 3) {
  console.log("Hello");
  i++;
}
```

**Answer:** `3` times

**Explanation:** The loop runs for `i = 0`, `i = 1`, and `i = 2`.

---

### 5. How many times will this code print `Hello`?

```javascript
for (i = 0; i < 2; i++) {
  for (var j = 0; j < 3; j++) {
    console.log("Hello");
  }
}
```

**Answer:** `6` times

**Explanation:** The inner loop runs `3` times for each of the outer loop's `2` iterations: `2 x 3 = 6`.

---

### 6. If `i` is `7`, what will this code print?

```javascript
if (i <= 5) {
  console.log("Hello");
} else if (i <= 10) {
  console.log("Goodnight");
} else {
  console.log("Goodbye");
}
```

**Answer:** `Goodnight`

**Explanation:** `i <= 5` is false for `7`, but `i <= 10` is true, so the `else if` block runs.

---

### 7. If `i` is `3`, what will this code print?

```javascript
switch (i) {
  case 1:
    console.log("Hello");
    break;
  case 2:
    console.log("Goodnight");
    break;
  case 3:
    console.log("Goodbye");
    break;
}
```

**Answer:** `Goodbye`

**Explanation:** The code under `case 3` matches `i = 3`, so the `console.log("Goodbye")` statement runs.

---

### 8. If `i` is `3`, what will this code print?

```javascript
if (i == 2 || i == 3) {
  console.log("Hello");
} else {
  console.log("Goodbye");
}
```

**Answer:** `Hello`

**Explanation:** The condition uses `||`, so it is true when `i` matches either `2` or `3`. Since `i = 3`, the `if` block runs.
