# JavaScript Essentials: Destructuring, Loops, and Template Literals

This lesson reviews JavaScript destructuring, object and array iteration, and template literals.

## Object Destructuring

Object destructuring creates variables from properties of an object.

```javascript
let { PI } = Math;

console.log(PI);       // 3.141592653589793
console.log(Math.PI);  // 3.141592653589793
```

Property names are case-sensitive, so this example does not find `PI`:

```javascript
let { pi } = Math;

console.log(pi); // undefined
```

Destructured variables hold the extracted values independently from the original properties. Assigning a new value to `PI` does not change `Math.PI`.

```javascript
let { PI } = Math;
PI = 3;

console.log(PI);       // 3
console.log(Math.PI);  // 3.141592653589793
```

## Looping Through Objects

### `for...in`

The `for...in` loop traverses enumerable properties on an object and its prototype chain:

```javascript
const car = {
  speed: 100,
};

const sportsCar = Object.create(car);
sportsCar.engine = "V8";

for (let property in sportsCar) {
  console.log(property);
}
// engine
// speed
```

### `for...of` with `Object.keys()`

Use `for...of` with `Object.keys()` to iterate only over an object's own enumerable properties:

```javascript
for (let property of Object.keys(sportsCar)) {
  console.log(property);
}
// engine
```

## Template Literals

Template literals use backticks and allow variable interpolation with `${}`.

```javascript
const name = "Ada";
console.log(`Hello, ${name}!`);
// Hello, Ada!
```

They also support multi-line strings and expressions.

```javascript
const apples = 3;
const oranges = 2;

const summary = `${apples + oranges} fruits total`;
console.log(summary); // 5 fruits total
```

## Knowledge Check

### 1. What does `let { PI } = Math;` do?

It creates a new `PI` variable that holds the same numeric value as `Math.PI`.

### 2. Why does `let { pi } = Math;` create an undefined `pi` variable?

Destructuring is case-sensitive. The property name is `PI`, not `pi`.

### 3. How do destructured variables and original object properties differ?

A destructured variable holds its own copy of the extracted value. Reassigning the variable does not change the original object property.

### 4. What does `for...in` iterate over in a derived object?

It can iterate over both the object's own properties and properties inherited from its prototype chain.

### 5. What advantage does `for...of` with `Object.keys()` provide?

It restricts iteration to the object's own enumerable properties and avoids inherited prototype properties.
