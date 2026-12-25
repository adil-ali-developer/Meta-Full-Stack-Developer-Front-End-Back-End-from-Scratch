# Module 4: Testing - Module Quiz

This README contains the questions and answers from the Module 4 testing quiz.

## Question 1

Which of the following is a framework that can help you run a unit test?

- JFrame
- JavaTest
- **Jest**
- JavaFrame

**Answer:** Jest is an open-source testing framework built on JavaScript.

**Points:** 1 / 1

## Question 2

When the following test executes, what will the test result be?

```javascript
function multiply(a, b) {
  return a;
}

expect(multiply(2, 2)).toBe(4);
```

- **Success**
- **Fail**

**Answer:** Fail. The function returns only `a`, so `multiply(2, 2)` returns `2`. This does not match the expected value of `4`.

**Points:** 1 / 1

## Question 3

Which of the following testing types revolves around the idea of having separate, small pieces of code that are easy to test?

- Integration testing
- End-to-end testing
- **Unit testing**
- Post-hoc testing

**Answer:** Unit testing revolves around having separate, small pieces of code that are easy to test.

**Points:** 1 / 1

## Question 4

What is code coverage?

- What percentage of your code is complete.
- A measure of what percentage of your code is failing tests.
- What percentage of your code is in JavaScript.
- **A measure of what percentage of your code is covered by tests.**

**Answer:** Code coverage shows what percentage of your code is covered by tests and where more testing may be required.

**Points:** 1 / 1

## Question 5

Which of the following runtimes is typically used for building backends?

- **Node.js**
- Jest
- Cypress
- Protractor

**Answer:** Node.js is a popular JavaScript runtime for building backends.

**Points:** 1 / 1

## Question 6

Which of the following tests how parts of your system interact with each other?

- Post-hoc testing
- End-to-end testing
- Unit testing
- **Integration testing**

**Answer:** Integration testing verifies how parts of your system interact with other parts.

**Points:** 1 / 1

## Question 7

Which command is used to install a Node package?

- `package`
- **`npm`**
- `node`
- `pkg`

**Answer:** The Node Package Manager (`npm`) is used to install packages.

**Points:** 1 / 1

## Question 8

Which file lists all of an application's required Node packages?

- `pkg.json`
- `npm.json`
- `node.json`
- **`package.json`**

**Answer:** `package.json` stores the dependencies required by an application.

**Points:** 1 / 1

## Question 9

Which of the following is **NOT** a benefit of using Test-Driven Development (TDD)?

- Minimizing regressions such as accidental bugs introduced into existing code.
- **You can run tests without setting them up.**
- You have proof that your implementation is not breaking other parts of the application.
- You can automate tests and repeatedly verify that the system works as expected.

**Answer:** TDD minimizes regressions, provides proof that implementations meet expectations, and supports automated continuous testing.

**Points:** 1 / 1

## Question 10

What is the recommended way to separate the code being tested from its related dependencies?

- Fakes
- End-to-end testing
- `module.exports`
- **Mocking**

**Answer:** Mocking allows developers to simulate the behavior of dependent code during tests.

**Points:** 1 / 1