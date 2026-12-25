# Programming Paradigms - Module Quiz

Study notes for JavaScript programming paradigms and browser fundamentals.

## 1. `let` Variables

Variables declared with `let` can be reassigned, but they cannot be redeclared in the same scope.

```js
let count = 1;
count = 2;
```

## 2. Variable Scope

JavaScript function scope can access variables declared in an outer scope.

```js
function scopeTest() {
  var y = 44;
  console.log(x);
}

var x = 33;
scopeTest();
```

**Output:** `33`

`x` is declared in the global scope before `scopeTest()` is called, so the function can access it.

## 3. Class Properties and Methods

A class constructor assigns initial property values. Instance methods can return those values.

```js
class Cake {
  constructor(layers) {
    this.layers = layers;
  }

  getLayers() {
    return this.layers;
  }
}
```

The result depends on the omitted instantiation or `console.log()` call in the original quiz snippet. For example:

```js
const cake = new Cake(2);
console.log(cake.getLayers());
```

**Output:** `2`

## 4. Class Inheritance

The `super()` call invokes the parent constructor. The `Dog` constructor can then add or override properties.

```js
class Animal {}

class Dog extends Animal {
  constructor() {
    super();
    this.noise = "bark";
  }
}
```

The result depends on whether the quiz accesses `dog.noise` or creates an instance. For example:

```js
const dog = new Dog();
console.log(dog.noise);
```

**Output:** `bark`

## 5. Array Destructuring

Destructuring assigns array values to variables by position.

```js
const [a, b] = [1, 2, 3, 4];
```

The value of `b` is `2`.

## 6. Rest Parameters

The rest operator collects an indefinite number of arguments into an array.

```js
function count(...food) {
  console.log(food.length);
}

count("Burgers", "Fries", null);
```

**Output:** `3`

`null` is passed as an argument and is therefore counted.

## 7. DOM Query Methods

Common Document Object Model query methods include:

- `getElementsByClassName()` - returns all elements with a matching class.
- `getElementById()` - returns the first element with a matching ID.
- `querySelector()` - returns the first element matching a CSS selector.

```js
const heading = document.getElementById("heading");
const items = document.getElementsByClassName("item");
const firstButton = document.querySelector("button");
```

## 8. JSON Conversion

- `JSON.stringify()` converts a JavaScript object into a JSON string.
- `JSON.parse()` converts a JSON string into a JavaScript object.

```js
const json = JSON.stringify({ name: "Ada" });
const user = JSON.parse(json);
```

## 9. `const` Variables

Variables declared with `const` cannot be reassigned.

```js
const letter = "a";
letter = "b";
```

**Error:** `Uncaught TypeError: Assignment to constant variable`

## 10. Constructors

A constructor is a special function used to initialize a new object instance.

```js
class Person {
  constructor(name) {
    this.name = name;
  }
}

const person = new Person("Ada");
```
