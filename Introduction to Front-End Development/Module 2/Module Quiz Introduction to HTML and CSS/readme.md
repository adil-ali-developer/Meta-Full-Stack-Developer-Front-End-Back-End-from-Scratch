# Introduction to HTML and CSS - Module 2 Quiz

This study guide summarizes the questions and correct answers from the Module 2 quiz.

**Score:** 90%

## 1. HTML document structure

Which two elements should be added to the `html` element to create the basic structure of an HTML document?

```html
<!DOCTYPE html>
<html>
  <head></head>
  <body></body>
</html>
```

**Correct answers:**

- `head`
- `body`

The `head` element contains document metadata, while the `body` element contains the content displayed in the browser.

## 2. Anchor hyperlinks

Which attribute determines the destination of an anchor hyperlink?

**Correct answer:** `href`

```html
<a href="index.html">Link</a>
```

## 3. Adding an image

Which HTML tag adds an image to a web page?

**Correct answer:** `img`

```html
<img src="image.jpg" alt="Description of the image">
```

## 4. HTML table columns

How many columns are in this table?

```html
<table>
  <tr>
    <td>Falafel</td>
    <td>$10.00</td>
  </tr>
  <tr>
    <td>Pasta Salad</td>
    <td>$12.00</td>
  </tr>
</table>
```

**Correct answer:** 2 columns

This table contains 2 columns and 2 rows.

## 5. Form submission methods

Which HTTP methods can be used when an HTML form is submitted?

**Correct answers:**

- `POST`
- `GET`

Examples:

```html
<form method="post"></form>
<form method="get"></form>
```

## 6. CSS selectors

Which CSS selectors can select this element?

```html
<h1 id="title">Welcome</h1>
```

**Correct answers:**

- Element selector:

  ```css
  h1 {
  }
  ```

- ID selector:

  ```css
  #title {
  }
  ```

## 7. CSS properties

In this CSS rule, `purple` is the value assigned to the `color` property:

```css
h1 {
  color: purple;
}
```

**Correct answer:** `purple` is the color value (the property is `color`).

## 8. CSS box model

Based on the following CSS, what is the margin-box width of a `div`?

```css
div {
  width: 10px;
  padding-left: 5px;
  padding-right: 5px;
  margin-left: 5px;
  margin-right: 5px;
}
```

**Correct answer:** 30 pixels

The margin-box width is the content width plus padding and margins:

```text
10px content + 10px padding + 10px margin = 30px
```

## 9. Document flow

In document flow, block-level elements always start on a new line.

**Correct answer:** True

## 10. CSS text alignment

How will the text be aligned in the following CSS?

```css
p {
  text-align: justify;
}
```

**Correct answer:** The text is spread out so every line has the same width within the `p` element.
