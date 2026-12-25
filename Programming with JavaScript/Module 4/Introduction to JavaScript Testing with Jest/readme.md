# Introduction to JavaScript Testing with Jest

This module introduces test-driven development (TDD) and JavaScript testing with Jest.

## Key Concepts

### Test-Driven Development

TDD uses the red-green-refactor cycle:

1. **Red:** Write a test that describes the expected behavior and confirm that it fails.
2. **Green:** Implement the minimum code needed to make the test pass.
3. **Refactor:** Improve the implementation while keeping the tests passing.

### Testing Pyramid

Unit tests form the base of the testing pyramid because they:

- Test small pieces of code, such as individual functions
- Run quickly
- Are inexpensive to create and maintain
- Can be automated

### Tests as Documentation

Tests with a framework such as Jest act as executable documentation. They clearly describe:

- The inputs a function receives
- The behavior that is expected
- The output or result that should be produced

### Jest Mocking

Mocking lets tests simulate external dependencies, such as APIs or services. This allows developers to test code in isolation and control its environment.

## Setting Up Jest

For a JavaScript project that uses npm:

```sh
npm install --save-dev jest
```

Add a test script to `package.json`:

```json
{
  "scripts": {
    "test": "jest"
  }
}
```

Create a test file with a `.test.js` extension, for example `addFive.test.js`.

Run the tests:

```sh
npm test
```

## Example

```javascript
// addFive.js
function addFive(number) {
  return number + 5;
}

module.exports = addFive;
```

```javascript
// addFive.test.js
const addFive = require("./addFive");

test("adds five to a number", () => {
  expect(addFive(10)).toBe(15);
});
```
