# Little Lemon Receipt Maker

## Overview

The Little Lemon Receipt Maker is a JavaScript lab that calculates menu prices with optional tax and determines a discount based on the number of guests. It provides practice with arrays, objects, loops, conditionals, function arguments, and input validation.

## Learning Objectives

- Iterate through an array of dish objects.
- Apply conditional logic to calculate prices.
- Pass values between functions.
- Validate function inputs with defensive coding.
- Display consistently formatted receipt output.

## Functions

### `getPrices(taxBoolean)`

Iterates through the dish data and logs each dish name and price.

- When `taxBoolean` is `true`, add tax to each dish price.
- When `taxBoolean` is `false`, use the original dish price.
- When another value is supplied, log:

  ```text
  You need to pass a boolean to the getPrices call!
  ```

Output format:

```text
Dish: [name] Price: $[value]
```

### `getDiscount(taxBoolean, guests)`

Calls `getPrices(taxBoolean)` before calculating the guest discount.

- `guests` must be a number greater than `0` and less than `30`.
- Fewer than `5` guests receive a `$5` discount.
- `5` or more guests receive a `$10` discount.
- Invalid guest input logs:

  ```text
  The second argument must be a number between 0 and 30
  ```

Discount output format:

```text
Discount is: $[discount]
```

## Example Usage

```javascript
getDiscount(true, 2);
getDiscount(false, 10);
```

## Running the Project

Open the JavaScript implementation file in the terminal and run:

```bash
node finalProject.js
```

You can also use a compatible code runner extension, such as Code Runner, to execute the JavaScript file.
