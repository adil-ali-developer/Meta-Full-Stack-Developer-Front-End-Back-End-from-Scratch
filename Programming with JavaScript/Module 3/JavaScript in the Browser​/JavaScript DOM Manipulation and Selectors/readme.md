1.
# JavaScript DOM Manipulation and Selectors

This README contains a short knowledge check covering the Document Object Model (DOM), DOM selectors, and common element-selection methods.

## Question 1

**Which JavaScript object represents the webpage loaded in the browser and allows access to its elements?**

- `navigator`
- `document`
- `console`
- `window`

**Answer:** `document`

The `document` object represents the loaded webpage and provides access to its elements.

## Question 2

**Which method selects the first paragraph element on a page?**

- `document.querySelector('p')`
- `document.querySelectorAll('p')`
- `document.getElementById('p')`
- `document.getElementsByClassName('p')`

**Answer:** `document.querySelector('p')`

`querySelector()` returns the first element that matches the supplied CSS selector.

## Question 3

**What is the main difference between `getElementById()` and `getElementsByClassName()`?**

- `getElementById()` is used only for forms, while `getElementsByClassName()` is used for links.
- `getElementById()` and `getElementsByClassName()` always return the same result.
- `getElementById()` returns multiple elements, while `getElementsByClassName()` returns only one.
- `getElementById()` returns a single element, while `getElementsByClassName()` returns a collection of elements.

**Answer:** `getElementById()` returns a single element because IDs should be unique. `getElementsByClassName()` returns a collection containing every element that has the specified class.

## Question 4

**What does `document.getElementById('heading')` return if no element has the ID `heading`?**

- `null`
- `undefined`
- An empty array: `[]`
- An empty object: `{}`

**Answer:** `null`

If no matching element is found, `getElementById()` returns `null`.

## Question 5

**Which statement best describes the role of DOM selectors in JavaScript?**

- They help JavaScript locate elements in the DOM so those elements can be updated or manipulated.
- They create new browser windows for displaying content.
- They are used only to change text colors on a webpage.
- They automatically refresh the webpage without user interaction.

**Answer:** DOM selectors locate elements in the document so JavaScript can dynamically modify or manipulate them.

