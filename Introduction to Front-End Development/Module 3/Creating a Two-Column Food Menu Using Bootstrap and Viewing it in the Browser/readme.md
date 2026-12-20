# Creating a Two-Column Food Menu with Bootstrap

In this lab, you'll build a responsive Little Lemon menu using Bootstrap's grid system. The page will include a centered logo and title, followed by menu items that stack on small screens and appear in two columns on large screens.

## Objectives

- Set up a responsive page with Bootstrap.
- Structure content using containers, rows, and columns.
- Center the logo and menu title with Bootstrap utility classes.
- Use `col-12` and `col-lg-6` to create an adaptive two-column menu.

## Requirements

The project should include:

- An `index.html` file.
- Bootstrap CSS and JavaScript files available to the page.
- A `logo.png` image in the location referenced by the HTML.

## Build the menu

Open `PROJECT/index.html`. Inside the `<body>`, add a Bootstrap container with three rows:

1. A row for the Little Lemon logo.
2. A row for the menu title.
3. A row for the menu items.

Use the following structure for the first two rows:

```html
<div class="container">
  <div class="row">
    <div class="col-12">
      <div class="text-center">
        <img src="logo.png" class="img-fluid" alt="Little Lemon">
      </div>
    </div>
  </div>

  <div class="row">
    <div class="col-12">
      <div class="text-center">
        <h1>Our Menu</h1>
      </div>
    </div>
  </div>

  <!-- Add the menu row here. -->
</div>
```

In the third row, create two columns. Give each column the classes `col-12 col-lg-6`, so they stack on smaller screens and sit side by side on large screens.

Add these menu items:

| First column | Second column |
| --- | --- |
| **Falafel** — Chickpea, herbs, spices | **Pasta Salad** — Lettuce, vegetables, mozzarella |
| **Fried Calamari** — Squid, buttermilk | **Greek Salad** — Cucumbers, onion, feta cheese |

Use an `<h2>` for each dish name and a `<p>` for its ingredients.

## View the page in a browser

1. Save `index.html`.
2. Start the Live Server using **Go Live** in VS Code.
3. Open Browser Preview and navigate to `http://localhost:<exposed-port>`, replacing `<exposed-port>` with the port shown by VS Code.
4. Check the layout. In a narrow preview, the menu columns will stack. Expand the preview to a large screen to see them side by side.
5. When finished, stop Live Server by clicking its exposed port in VS Code.

## Key takeaways

- Bootstrap's `.container` and `.row` organize page content.
- `.text-center` centers text and inline content.
- `.img-fluid` keeps the logo responsive.
- `.col-12 col-lg-6` creates full-width columns on small screens and half-width columns on large screens.
