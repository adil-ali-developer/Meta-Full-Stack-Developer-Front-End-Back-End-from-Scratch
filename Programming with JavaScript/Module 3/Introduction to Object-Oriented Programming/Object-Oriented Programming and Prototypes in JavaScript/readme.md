1.
# Object-Oriented Programming and Prototypes in JavaScript

## Study Review

### 1. Sharing properties through a prototype

**Question:** What is the main benefit of using `Object.create()` with a bird prototype to create objects such as `eagle1` and `eagle2`?

**Answer:** It allows multiple objects to share access to the same prototype properties, reducing duplicated shared behavior.

Example:

```javascript
const bird = {
    hasWings: true,
    canFly: true
};

const eagle1 = Object.create(bird);
const eagle2 = Object.create(bird);

console.log(eagle1.hasWings); // true
console.log(eagle2.canFly);   // true
```

### 2. Prototype property lookup

**Question:** Why can an object created from the bird prototype access properties such as `hasWings` and `canFly` when it appears empty when logged?

**Answer:** The object accesses those properties through its prototype chain rather than storing them directly as own properties.

```javascript
console.log(eagle1); // The object may appear empty in the console
console.log(eagle1.hasWings); // true
```

### 3. Overriding an inherited property

**Question:** What happens when `canFly` is set directly on `penguin1`?

**Answer:** It creates an own property on `penguin1` that overrides the inherited value for that object only.

```javascript
const penguin1 = Object.create(bird);
penguin1.canFly = false;

console.log(penguin1.canFly); // false
console.log(eagle1.canFly);   // true
console.log(bird.canFly);     // true
```

### 4. JavaScript class constructors

**Question:** What is the primary role of the `constructor` method inside a JavaScript class?

**Answer:** It initializes each new object's own properties using parameters passed to the class.

```javascript
class Animal {
    constructor(name) {
        this.name = name;
    }
}

const animal = new Animal("Bumble");
console.log(animal.name); // Bumble
```

The `constructor` runs automatically when the class is instantiated with `new`.

### 5. Object-oriented programming and reusable behavior

**Question:** What is a key advantage of using object-oriented programming for the shoe purchase example?

**Answer:** It groups related data and methods inside objects, enabling reusable behavior across similar purchases.

```javascript
const shoePurchase = {
    price: 100,
    taxRate: 0.08,
    getTotal() {
        return this.price * (1 + this.taxRate);
    }
};

console.log(shoePurchase.getTotal()); // 108
```

## Key concepts

- **Own properties:** Properties stored directly on an object.
- **Prototype:** An object from which another object inherits properties.
- **Prototype chain:** The lookup path JavaScript follows when finding a property.
- **Property override:** An own property can take precedence over an inherited property.
- **Class constructor:** Initializes instance properties when `new` is used.
- **OOP:** Groups related state and behavior together for reuse and organization.