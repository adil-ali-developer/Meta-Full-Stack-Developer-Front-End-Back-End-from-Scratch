# Styling an HTML Page with CSS

## Introduction

This lab demonstrates how to style an HTML page using CSS. You will use element, class, ID, and relationship-based selectors to improve the visual presentation of a restaurant menu page.

## Learning Goals

- Apply CSS rules with element, ID, class, and relationship-based selectors.
- Align text and center an image.
- Use specific colors and font sizes to highlight page content.

## Instructions

> [!IMPORTANT]
> Use the selectors and property values exactly as specified. Do not combine selectors into a single rule.

### 1. Open the stylesheet

Open `styles.css` in the `PROJECT` folder. Add all CSS rules to this file.

### 2. Style the page

Add the following rules:

1. Set the `body` background color to `#E0E0E2`.

   ```css
   body {
     background-color: #E0E0E2;
   }
   ```

2. Set the `h1` text color to `#721817`.

   ```css
   h1 {
     color: #721817;
   }
   ```

3. Set the `h2` text color to `#721817`.

   ```css
   h2 {
     color: #721817;
   }
   ```

4. Center text in elements that use the `center-text` class.

   ```css
   .center-text {
     text-align: center;
   }
   ```

5. Center the logo with the `logo` ID.

   ```css
   #logo {
     display: block;
     margin-left: auto;
     margin-right: auto;
   }
   ```

6. Style direct `span` children of `h2` elements.

   ```css
   h2 > span {
     color: #FA9F42;
     font-size: 0.75em;
   }
   ```

7. Style the copyright text with the `copyright` ID.

   ```css
   #copyright {
     padding-top: 12px;
     font-size: 0.75em;
   }
   ```

Save the file with **File > Save**.

### 3. Preview the page

1. Click **Go Live** in the bottom-right corner of VS Code.
2. Note the exposed port number, such as `5500` or `5501`.
3. Open **Browser Preview** from the middle-left of the editor.
4. Enter `http://localhost:<exposed port>` in the browser, replacing `<exposed port>` with the displayed port.
5. Verify the background color, text alignment, heading colors, and font sizes.

### 4. Stop the live server

When finished, click the exposed port number in the bottom-right corner of VS Code. The server should report that it is offline.

## Key Takeaways

- CSS provides precise control over the appearance of HTML elements.
- Element, ID, class, and relationship-based selectors support targeted styling.
- Alignment, colors, padding, and font sizes shape a webpage's visual structure and usability.

## Submit the Assignment

1. Save `styles.css` with **File > Save**.
2. Click **Submit Assignment** in the lab toolbar.
3. Check the **Grades** tab for the autograder feedback.