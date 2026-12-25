# Building an Object-Oriented Program

## Introduction

This lab explores object-oriented programming (OOP) concepts in JavaScript. You will create classes, use inheritance, and instantiate objects with unique properties and methods.

By the end of the lab, you will understand how classes and objects can organize and reuse code effectively.

## Learning Goals

- Understand how to define classes and constructors.
- Use default parameter values.
- Create a subclass with inheritance.
- Add and override methods.
- Instantiate objects with unique properties.

## Lab Tasks

Open `ooprogramming.js` under the `LEARN` folder. Save the file after each task.

### Task 1: Create the `Person` Class

Create a `Person` class with the following constructor parameters:

| Parameter | Default value |
| --- | --- |
| `name` | `"Tom"` |
| `age` | `20` |
| `energy` | `100` |

Add these methods:

- `sleep()` - Increases `energy` by `10`.
- `doSomethingFun()` - Decreases `energy` by `10`.

### Task 2: Create the `Worker` Class

Create a `Worker` class that extends `Person`.

Add these constructor parameters:

| Parameter | Default value |
| --- | --- |
| `xp` | `0` |
| `hourlyWage` | `10` |

Add this method:

- `goToWork()` - Increases `xp` by `10`.

### Task 3: Create an Intern Object

Inside the `intern()` function:

1. Create a `Worker` object with:
   - `name`: `"Bob"`
   - `age`: `21`
   - `energy`: `110`
   - `xp`: `0`
   - `hourlyWage`: `10`
2. Call `goToWork()` on the worker.
3. Return the worker object.

### Task 4: Create a Manager Object

Inside the `manager()` function:

1. Create a `Worker` object with:
   - `name`: `"Alice"`
   - `age`: `30`
   - `energy`: `120`
   - `xp`: `100`
   - `hourlyWage`: `30`
2. Call `doSomethingFun()` on the worker.
3. Return the worker object.

## Running and Testing the Code

1. Save `ooprogramming.js` with **File > Save**.
2. Click the triangular **Run Code** button in the top-right corner.
3. Verify that the intern and manager objects have the expected values and behavior.

## Key Concepts

- The `class` keyword defines a blueprint for objects.
- A constructor initializes an object's properties with default or custom values.
- The `extends` keyword creates a subclass that inherits properties and methods from a parent class.
- Subclasses can define additional properties and methods.
- Methods operate on an object's properties and encapsulate behavior.
- Instantiation creates a specific object from a class.

Object-oriented programming makes code modular, reusable, and easier to maintain.

## Submission

1. Save your changes in `ooprogramming.js`.
2. Click **Submit Assignment** in the Lab toolbar.
3. Check the **Grades** tab for automated feedback after submission.
