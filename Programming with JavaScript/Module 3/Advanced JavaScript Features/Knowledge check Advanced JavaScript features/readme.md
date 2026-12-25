1.
# Advanced JavaScript Features - Knowledge Check

This knowledge check reviews array destructuring, iterables, template literals, Sets, object spread syntax, and rest parameters.

## Question 1

What will print out when the following code runs?

```javascript
const meal = ["soup", "steak", "ice cream"];

// Destructure the first item from the array into the variable starter
let [starter] = meal;

console.log(starter);
```

**Answer:** `soup`

The first item in `meal` is assigned to `starter`. Since the first item is `"soup"`, the code prints `soup`.

---

## Question 2

Does the `for...of` loop work with Object data types?

**Answer:** `false`

A `for...of` loop requires an iterable, such as an array.

---

## Question 3

What will print out when the following code runs?

```javascript
let food = "Chocolate";
console.log(`My favourite food is ${food}`);
```

**Answer:** `My favourite food is Chocolate`

The template literal replaces `${food}` with `"Chocolate"`.

---

## Question 4

What values will be stored in the `Set` collection after the following code runs?

```javascript
let set = new Set();
set.add(1);
set.add(2);
set.add(3);
set.add(2);
set.add(1);
```

**Answer:** `1, 2, 3`

A `Set` stores only unique values, so duplicate additions are ignored.

---

## Question 5

What value will be printed out when the following code runs?

```javascript
let obj = {
    key: 1,
    value: 4
};

let output = { ...obj };
output.value -= obj.key;

console.log(output.value);
```

**Answer:** `3`

The spread operator copies the properties from `obj` into `output`. Its `value` property is then reduced by `obj.key` (`4 - 1`), producing `3`.

---

## Question 6

What value will be printed out when the following code runs?

```javascript
function count(...basket) {
    console.log(basket.length);
}

count(10, 9, 8, 7, 6);
```

**Answer:** `5`

The rest operator collects all function arguments in the `basket` array. The array length is `5`.