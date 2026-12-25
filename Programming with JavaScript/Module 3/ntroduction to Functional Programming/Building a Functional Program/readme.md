# Building a Functional Program

## Introduction

This lab introduces functional programming concepts in JavaScript by creating functions that generate styled console log messages. You will use template literals, the `%c` console format, conditional logic, and modular functions.

## Learning Objectives

By completing this lab, you will be able to:

- Create reusable JavaScript functions
- Dynamically style console messages with template literals and `%c`
- Use `if-else` statements to handle different inputs
- Combine small functions into a higher-level function

## Tasks

Open `functionalprogramming.js` in the `LEARN` folder and add the following code.

### Task 1: Create a styled console log message

Define `consoleStyler` with four parameters:

- `color`: text color
- `background`: background color
- `fontSize`: font size
- `txt`: message text

```js
function consoleStyler(color, background, fontSize, txt) {
    var message = "%c" + txt;
    var style = `color: ${color};`;

    style += `background: ${background};`;
    style += `font-size: ${fontSize};`;

    console.log(message, style);
}
```

### Task 2: Create a celebration message

Define `celebrateStyler` with one parameter:

- `reason`: the reason for celebration

```js
function celebrateStyler(reason) {
    var fontStyle = "color: tomato; font-size: 50px";

    if (reason == "birthday") {
        console.log(`%cHappy birthday`, fontStyle);
    } else if (reason == "champions") {
        console.log(`%cCongrats on the title!`, fontStyle);
    } else {
        console.log(reason, fontStyle);
    }
}
```

### Task 3: Invoke the functions

Call `consoleStyler` and `celebrateStyler` with sample arguments:

```js
consoleStyler('#1d5c63', '#ede6db', '40px', 'Congrats!');
celebrateStyler('birthday');
```

### Task 4: Combine both functions

Define `styleAndCelebrate` with five parameters:

- `color`
- `background`
- `fontSize`
- `txt`
- `reason`

The function should call `consoleStyler` with the first four parameters and `celebrateStyler` with the fifth parameter.

```js
function styleAndCelebrate(color, background, fontSize, txt, reason) {
    consoleStyler(color, background, fontSize, txt);
    celebrateStyler(reason);
}

styleAndCelebrate(
    '#ef7c8e',
    '#fae8e0',
    '30px',
    'You made it!',
    'champions'
);
```

## Running the Program

1. Save `functionalprogramming.js`.
2. Open the JavaScript runner or browser console.
3. Run the code.
4. Confirm that all styled messages appear in the console.

## Key Takeaways

- Backticks and `${}` allow strings to be built dynamically.
- The `%c` format applies CSS styles to a console message.
- Small functions make code modular and reusable.
- Conditional statements can produce different output from the same function.
- Higher-level functions can reuse multiple lower-level functions.

## Submission

1. Save all changes.
2. Submit the assignment using the lab toolbar.
3. Check the **Grades** tab for automated feedback.
