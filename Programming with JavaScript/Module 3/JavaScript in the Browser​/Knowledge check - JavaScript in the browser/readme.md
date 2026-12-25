1.
# Knowledge Check: JavaScript in the Browser

This README contains five knowledge-check questions covering JavaScript in the browser.

## Question 1

In the following code, can the `type` attribute be omitted?

```html
<script type="text/javascript">
    // Comment
</script>
```

**Answer:** True

For JavaScript, the `type` attribute is optional in modern HTML and defaults to JavaScript when omitted.

## Question 2

What does `console.log(document);` print in JavaScript?

**Answer:** The entire webpage in the browser's memory, represented as a JavaScript object.

The `document` object represents the DOM for the active webpage. It provides access to the page structure and loaded elements.

## Question 3

What does the following code return?

```javascript
document.getElementById('main-heading');
```

**Answer:** The element that has `id="main-heading"`.

`getElementById()` returns one element with the matching `id`. HTML `id` values should be unique within a webpage.

## Question 4

After the following code runs, what happens when the user clicks a `p` element?

```javascript
document.querySelector('h1').addEventListener('click', function () {
    console.log('clicked');
});
```

**Answer:** Nothing happens.

The event listener is attached to the first `h1` element. Clicking a `p` element does not trigger it.

## Question 5

What will be printed when the following code runs?

```javascript
var result = {
    value: 7
};
console.log(JSON.stringify(result));
```

**Answer:**

```text
{"value":7}
```

`JSON.stringify()` converts the JavaScript object into a JSON string. Property names and string values use double quotes.