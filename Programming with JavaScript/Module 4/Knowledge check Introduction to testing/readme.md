1.
# Introduction to Testing

A knowledge check covering JavaScript modules, testing concepts, Node.js applications, Jest expectations, test types, and mocking.

## Question 1

What is the correct way to export the `timesTwo` function as a module so that Jest can use it in testing files?

- `export module(timesTwo)`
- `module(exported(timesTwo))`
- `document.module.export = timesTwo`
- `module.exports = timesTwo`

**Answer:** `module.exports = timesTwo`

This is the correct CommonJS syntax for exporting the function.

## Question 2

Testing is a way to verify the expectations you have about the behavior of your code.

- True
- False

**Answer:** True

Testing helps software engineers verify that code behaves as expected.

## Question 3

Node.js can be used to build multiple types of applications. Select all that apply.

- Command-line applications
- Desktop applications
- Web application backends

**Answers:** All of the options

Node.js can be used to build command-line applications, desktop applications, and web application backends.

## Question 4

When the following test executes, what will the test result be?

```js
function add(a, b) {
    return a + b;
}

expect(add(10, 5)).toBe(16);
```

- Success
- Fail

**Answer:** Fail

The function returns `15`, but the test expects `16`, so the expectation fails.

## Question 5

Which of the following is the slowest and most expensive form of testing?

- Unit testing
- Integration testing
- End-to-end testing (E2E)

**Answer:** End-to-end testing (E2E)

End-to-end tests require the most setup and take the longest to run.

## Question 6

Mocking allows you to separate the code that you are testing from its related dependencies.

- True
- False

**Answer:** True

Mocking lets unit tests isolate the code being tested from its dependencies.

