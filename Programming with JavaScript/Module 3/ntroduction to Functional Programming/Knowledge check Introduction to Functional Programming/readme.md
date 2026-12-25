# Introduction to Functional Programming - Knowledge Check

Score: **80%**

| Question | Result |
|---|---|
| 1 | Correct |
| 2 | Correct |
| 3 | Correct |
| 4 | Correct |
| 5 | Incorrect attempt |

## Question 1: Variable scope

What is printed by the following code?

```javascript
var globalVar = 77;

function scopeTest() {
    var localVar = 88;
}

console.log(localVar);
```

**Answer:** `ReferenceError: localVar is not defined`

**Explanation:** `localVar` is declared inside `scopeTest` with `var`, so it is scoped to that function. It is not available in the global scope, where `console.log(localVar)` is executed.

## Question 2: The `const` keyword

Can variables declared with `const` be reassigned?

**Answer:** False

**Explanation:** Variables declared with `const` cannot be reassigned or redeclared.

## Question 3: Recursion

What is it called when a function calls itself?

**Answer:** Recursion

**Explanation:** Recursion occurs when a function invokes itself.

## Question 4: Passing objects to functions

What is the value of `dog.food` after this code runs?

```javascript
function meal(animal) {
    animal.food = animal.food + 10;
}

var dog = {
    food: 10
};

meal(dog);
meal(dog);

console.log(dog.food);
```

**Answer:** `30`

**Explanation:** JavaScript passes objects by reference. The `meal` function modifies the original `dog` object. The value starts at `10`, and each call adds `10`, resulting in `30`.

## Question 5: Higher-order functions

What value is returned by the calculation?

```javascript
function two() {
    return 2;
}

function one() {
    return 1;
}

function calculate(initialValue, incrementValue) {
    // The first and second arguments are functions:
    // initialValue() + incrementValue() + incrementValue()
}
```

**Answer:** `4`

**Explanation:** `two()` returns `2`, and `one()` is called twice. The calculation is therefore `2 + 1 + 1`, which equals `4`.
