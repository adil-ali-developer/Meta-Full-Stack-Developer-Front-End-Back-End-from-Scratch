# Writing a Unit Test Lab

## Introduction

Unit testing is a critical skill in software development. It lets you verify that individual units of code work as expected. This lab introduces Jest, a popular JavaScript testing framework, and guides you through writing a unit test for a simple function.

## Goal

Become familiar with writing and running unit tests using Jest.

## Objectives

- Install Jest as a development dependency with npm.
- Configure the `package.json` test script for Jest.
- Create and export a JavaScript function for testing.
- Write a unit test with Jest's `test()` and `expect()` functions.

## Lab Tasks

### Task 1: Add Jest as a Development Dependency

Install Jest from the terminal:

```bash
npm install jest@29.7.0 --save-dev
```

Open `package.json` and confirm that Jest is listed under `devDependencies`:

```json
"devDependencies": {
  "jest": "^29.7.0"
}
```

### Task 2: Update the Test Script

Add or update the `test` entry in the `scripts` section of `package.json`:

```json
"scripts": {
  "test": "jest --json --outputFile=testResult.json --coverage --coverageReporters='json-summary'"
}
```

### Task 3: Code the `timesTwo` Function

Open `timesTwo.js` and implement a function that takes a number and returns its value multiplied by 2.

Export the function as a module:

```javascript
module.exports = timesTwo;
```

### Task 4: Write the First Test

Open `timesTwo.test.js` and create a test named `"returns the number times 2"`. The test should verify that `timesTwo(10)` returns `20`:

```javascript
test('returns the number times 2', () => {
  expect(timesTwo(10)).toBe(20);
});
```

### Task 5: Run the Test

Run the test suite:

```bash
npm test
```

Confirm that the test passes in the terminal output.

## Key Takeaways

- Unit tests validate the behavior of small, isolated parts of a codebase.
- Jest provides a simple API for creating and running tests.
- Use `npm install --save-dev` to add tools needed only during development.

## Submit Your Work

Save all modified files, then use the lab toolbar to submit your assignment. Feedback may be available shortly afterward on the Grades tab.
