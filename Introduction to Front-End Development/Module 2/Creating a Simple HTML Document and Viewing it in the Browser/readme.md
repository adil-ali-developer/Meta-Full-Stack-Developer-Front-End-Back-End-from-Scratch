# Creating a Simple HTML Document

## Introduction

This lab introduces the basic structure of an HTML document. You will create a valid HTML5 page and preview it in a browser using a local server.

## Learning Goals

- Understand the structure of an HTML document.
- Create and structure an HTML document.
- Preview an HTML document in a browser.

## Instructions

### 1. Create the HTML document

Open `index.html` in the `PROJECT` folder.

Add an HTML5 document structure with the following content:

```html
<!DOCTYPE html>
<html>
  <head>
    <title>My First HTML Document</title>
  </head>
  <body>
    <p>I successfully created my first document</p>
  </body>
</html>
```

Document structure:

- `<!DOCTYPE html>` declares the document as HTML5.
- `<html>` is the root element.
- `<head>` contains document metadata.
- `<title>` defines the text shown in the browser tab.
- `<body>` contains all content displayed on the page.
- `<p>` defines a paragraph.

Save the file with **File > Save**.

### 2. Start the live server

1. Click **Go Live** in the bottom-right corner of VS Code.
2. Note the exposed port number, such as `5500`.

### 3. Open the browser preview

1. Click **Browser Preview** in the middle-left of the editor.
2. Enter `http://localhost:<exposed port>` in the browser.
3. Replace `<exposed port>` with the actual port shown in VS Code.
4. Verify that the page displays:

   ```text
   I successfully created my first document
   ```

### 4. Stop the live server

When finished, click the exposed port number in the bottom-right corner of VS Code. Wait for the notification confirming that the server is offline.

## Key Takeaways

- The HTML5 `DOCTYPE` declaration identifies the document type.
- HTML documents contain `<html>`, `<head>`, and `<body>` elements.
- The `<title>` element specifies the browser tab title.
- Visible page text belongs inside the `<body>`, typically in elements such as `<p>`.

## Submit the Assignment

1. Save `index.html` with **File > Save**.
2. Click **Submit Assignment** in the lab toolbar.
3. Check the **Grades** tab for the autograder feedback.
