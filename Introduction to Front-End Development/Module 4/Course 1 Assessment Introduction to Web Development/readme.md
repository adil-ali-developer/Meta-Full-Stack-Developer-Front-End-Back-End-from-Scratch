# Introduction to Web Development - Module 4 Assessment

This README contains the questions and key concepts from the Module 4 web development assessment.

**Score:** 100%  
**Latest score:** 100%  
**Highest score:** 100%  
**Passing score:** 80%

## Question 1: Web Hosting

A small business wants a simple marketing website with low traffic and limited technical staff. Which type of web hosting is most suitable?

- Dedicated hosting, where the business rents an entire physical server
- Colocation hosting, where the business provides and installs its own server hardware
- **Shared hosting, where a provider manages server maintenance and security for multiple customers**
- On-premises hosting, where the website runs on an office computer

**Key concept:** Shared hosting is the most practical option for a low-traffic business with limited technical resources.

## Question 2: JavaScript Responsibilities

You are creating a hotel reservation form with HTML, CSS, and JavaScript. Which actions are typically handled by JavaScript in the browser?

- Structuring the form with fields for name, dates, and room type
- **Displaying a dynamic message as the number of guests changes**
- **Sending reservation data asynchronously without reloading the page**
- **Checking that the check-in date is earlier than the check-out date**
- Changing input borders on focus or hover

**Key concepts:** JavaScript handles dynamic updates, client-side validation, asynchronous requests, and user interactions.

## Question 3: Configuring Visual Studio Code

Which actions are appropriate for preparing Visual Studio Code for HTML, CSS, and JavaScript development?

- Disabling built-in HTML, CSS, and JavaScript language features
- Configuring VS Code to edit browser-only files without local files
- **Installing a theme extension**
- Blocking multiple files from opening
- **Installing an extension for syntax highlighting and IntelliSense**
- **Configuring automatic saving**

**Key concepts:** A front-end setup can include language extensions, a comfortable theme, and automatic saving.

## Question 4: React Fiber

What is React Fiber?

- A build-time plugin for splitting application bundles
- **The reconciliation engine that splits rendering work into units, allowing React to pause and resume work**
- A browser API that caches DOM nodes
- A CSS preprocessor

**Key concept:** React Fiber helps React maintain UI responsiveness while updating components.

## Question 5: Basic Bootstrap Layout

Which HTML structure follows Bootstrap’s grid system for a header, main content area, and footer?

- Apply `.row` to individual text elements
- Use nested `.container` elements inside one `.row`
- Apply `.col-*` classes directly to `<body>`
- **Wrap `.row` elements inside `.container`, then place `.col-*` classes inside each row**

**Key pattern:**

```html
<div class="container">
    <div class="row">
        <header class="col-*">
        <main class="col-*">
        <footer class="col-*">
    </div>
</div>
```

## Question 6: Responsive Bootstrap Navigation

Which actions appropriately use Bootstrap components and responsive utilities for navigation?

- **Combine `.navbar`, `.navbar-expand-*`, and `.container` or `.container-fluid`**
- **Use a `.navbar` toggler to collapse menu items on smaller screens**
- Disable the viewport meta tag
- Use fixed-width pixel values instead of responsive utilities
- **Place navigation links in responsive grid columns such as `.col-md` or `.col-lg`**

**Key concept:** Bootstrap navbars and responsive grid classes adapt navigation for different viewport sizes.

## Question 7: Responsive Design

How does responsive design improve user experience across devices?

- Sending a separate server-rendered HTML file for every device type
- Hiding all media on mobile devices
- Requiring every user to see the same fixed-width layout
- **Using flexible grids, fluid images, and breakpoints to adapt layout and content**

**Key concept:** Responsive design keeps pages usable across different screen sizes and orientations.

## Question 8: Styling HTML Tables

Which CSS rule adds a border to each table cell and padding inside the cells?

```css
table,
th,
td {
    border: 1px solid #333;
    padding: 8px;
}
```

**Key concept:** Combining table selectors and adding padding improves table structure and readability.

## Question 9: Keyboard Accessibility

What is the most effective way to improve navigation accessibility for keyboard users?

- **Ensure interactive elements are reachable with the Tab key and display a visible focus outline**
- Increase font size but remove the focus outline
- Use icons without text labels
- Add hover effects while keeping elements non-focusable

**Key concept:** Keyboard users need a predictable focus order and visible focus indicators.

## Question 10: Linking an External Stylesheet

Which element connects an external `styles.css` file from the same folder?

```html
<head>
    <link rel="stylesheet" href="styles.css">
</head>
```

**Key concept:** Use a `<link>` element with `rel="stylesheet"` and a relative `href` inside `<head>`.
