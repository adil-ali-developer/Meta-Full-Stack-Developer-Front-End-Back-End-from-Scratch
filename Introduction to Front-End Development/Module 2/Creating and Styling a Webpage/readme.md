# Creating and Styling a Webpage Lab

## Introduction

In this lab, you will create a personal webpage using HTML and CSS, then preview it in a browser through a local server.

## Goal

Build a personal webpage that uses basic HTML structure and CSS styling. The page should include a name heading, an image, lists, headings, and a hyperlink.

## Objectives

- Use HTML to structure a webpage with images, lists, headings, and links.
- Use CSS to improve the appearance of the webpage.

## Part 1: Create the HTML Document

Open `index.html` in the `SRC` folder. This file will contain the webpage structure and content.

### 1. Create the basic document structure

Add the HTML document elements:

```html
<!DOCTYPE html>
<html>
<head>
</head>
<body>
</body>
</html>
```

### 2. Set the page title

Add a `<title>` element inside `<head>` and set its text to your name:

```html
<head>
  <title>Your Name</title>
</head>
```

### 3. Link the CSS file

Add a stylesheet link inside `<head>`:

```html
<head>
  <title>Your Name</title>
  <link rel="stylesheet" href="styles.css">
</head>
```

### 4. Add five `<div>` elements

Place five `<div>` elements inside `<body>`.

### 5. Add your name

Inside the first `<div>`, add an `<h1>` heading containing your name.

### 6. Add a photo

Inside the second `<div>`, add an image that uses `photo.jpg`:

```html
<div>
  <img src="photo.jpg" id="photo" alt="My Photo">
</div>
```

### 7. Add favorite music artists

Inside the third `<div>`:

- Add an `<h2>` heading with the text `Favorite Music Artists`
- Add an unordered list (`<ul>`) containing five `<li>` elements
- Put one favorite artist in each list item

### 8. Add favorite films

Inside the fourth `<div>`:

- Add an `<h2>` heading with the text `Favorite Films`
- Add an ordered list (`<ol>`) containing five `<li>` elements
- Put one favorite film in each list item

### 9. Add a profile hyperlink

Inside the final `<div>`, add a link that uses `My Profile` as the link text:

```html
<div>
  <a href="https://www.meta.com/" target="_blank">My Profile</a>
</div>
```

You may replace the URL with a link to your own Facebook profile if you have one.

## Part 2: Style the Webpage with CSS

Open `styles.css` in the `SRC` folder.

Add the following styles:

| Element | CSS property | Value |
|---|---|---|
| Image with `id="photo"` | `border` | `2px solid blue` |
| `<h1>` heading | `color` | `blue` |
| All `<h2>` headings | `color` | `grey` |
| All `<div>` elements | `margin` | `4px` |

Example:

```css
#photo {
  border: 2px solid blue;
}

h1 {
  color: blue;
}

h2 {
  color: grey;
}

div {
  margin: 4px;
}
```

## Part 3: Preview the Webpage

1. In VS Code, click **Go Live** in the bottom-right corner.
2. Confirm that the Live Server starts and displays an exposed port number, such as `5500`.
3. Open the Browser Preview or your browser.
4. Enter `http://localhost:<exposed port>`, replacing `<exposed port>` with the displayed port number.
5. Verify that the page displays your name, photo, lists, link, and CSS styles.

### Stop the Live Server

When you finish:

1. Click the exposed port number in the bottom-right corner of VS Code.
2. Confirm that the Live Server has stopped.

## Key Takeaways

- HTML defines the structure and content of a webpage.
- CSS controls the visual appearance of HTML elements.
- The `<div>` element organizes content into sections.
- A linked CSS file keeps styles reusable and centralized.
- An element `id` allows CSS to target that element specifically.

## Final Step: Submit Your Code

1. Save `index.html` and `styles.css`.
2. Click **Submit Assignment** in the Lab toolbar.
3. Review the Grades tab when feedback is available.