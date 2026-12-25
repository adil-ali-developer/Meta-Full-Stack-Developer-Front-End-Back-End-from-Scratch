# Knowledge Check: Introduction to Object-Oriented Programming

## Quiz Result

- **Grade:** 80%
- **Latest score:** 80%
- **Highest score:** 80%
- **Passing score:** 80%

## Key Concepts

- A constructor initializes an instance and can modify values passed to it.
- A subclass uses `extends` to inherit from a parent class.
- The `super()` method calls the parent class constructor.
- A subclass can override a method inherited from its parent class.

## Question 1

```javascript
class Cake {
    constructor(lyr) {
        this.layers = lyr + 1;
    }
}

var result = new Cake(1);
console.log(result.layers);
```

**Answer:** `2`

**Explanation:** The constructor receives `1`, adds `1`, and assigns the result to `result.layers`.

**Result:** Correct

## Question 2

**Question:** When a class extends another class, this is called:

**Answer:** Inheritance

**Explanation:** JavaScript uses the `extends` keyword to create a subclass that inherits from another class.

**Result:** Correct

## Question 3

```javascript
class Animal {
    constructor(lg) {
        this.legs = lg;
    }
}

class Dog extends Animal {
    constructor() {
        super(4);
    }
}

var result = new Dog();
console.log(result.legs);
```

**Answer:** `4`

**Explanation:** The `Dog` constructor passes `4` to the `Animal` constructor through `super(4)`.

**Result:** Correct

## Question 4

```javascript
class Animal {
}

class Cat extends Animal {
    constructor() {
        super();
        this.noise = "meow";
    }
}
```

**Selected answer:** `meow`

**Recorded feedback:** The quiz response was incorrect and awarded 0 points.

**Explanation in quiz feedback:** The `noise` property is added by the `Cat` class rather than the `Animal` class.

**Result:** Incorrect

## Question 5

```javascript
class Person {
    sayHello() {
        console.log("Hello");
    }
}

class Friend extends Person {
    sayHello() {
        console.log("Hey");
    }
}

var friend = new Friend();
friend.sayHello();
```

**Answer:** `Hey`

**Explanation:** The `Friend` class overrides `sayHello()`, so calling the method on a `Friend` instance runs the subclass implementation.

**Result:** Correct
