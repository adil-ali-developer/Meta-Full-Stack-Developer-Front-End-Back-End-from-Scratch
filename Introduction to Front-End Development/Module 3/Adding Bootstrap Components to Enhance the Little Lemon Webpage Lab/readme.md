# Adding Bootstrap Components to the Little Lemon Webpage

## Overview

This lab demonstrates how Bootstrap components can improve a webpage's appearance and usability. You will enhance the Little Lemon menu by adding an informational alert, a "New" badge, and an online ordering button.

## Learning Objectives

- Add a Bootstrap alert to communicate important information.
- Add a Bootstrap badge to highlight a newly added menu item.
- Add a Bootstrap button for an online ordering action.
- Use Bootstrap classes within the responsive grid system.

## Prerequisites

- Visual Studio Code
- The Live Server extension
- An HTML browser preview tool

## Project Files

Open `index.html` from the `PROJECT` folder. The starting file contains the Little Lemon logo and menu structure.

## Instructions

### 1. Add a Restaurant Closure Alert

Locate the container that includes the `Our Menu` heading and add the following alert below it:

```html
<div class="alert alert-info" role="alert">
    Our restaurant will be closed on New Year's Day
</div>
```

A complete section should follow this structure:

```html
<div class="row">
    <div class="col-12">
        <div class="text-center">
            <h1>Our Menu</h1>
        </div>
        <div class="alert alert-info" role="alert">
            Our restaurant will be closed on New Year's Day
        </div>
    </div>
</div>
```

### 2. Add a Badge to the Falafel Dish

Inside the Falafel `<h2>` element, add a Bootstrap badge immediately before the closing tag:

```html
<h2>Falafel <span class="badge bg-secondary">New</span></h2>
```

### 3. Add an Order Online Button

Add a new row after the final menu row. Then add a centered Bootstrap button:

```html
<div class="row">
    <div class="col-12">
        <div class="text-center">
            <button type="button" class="btn btn-primary">Order Online</button>
        </div>
    </div>
</div>
```

Save the updated `index.html` file with **File > Save**.

## Preview the Page

1. In Visual Studio Code, click **Go Live** in the status bar.
2. Wait for the Live Server to start. A port number, such as `5500`, will appear.
3. Open the Browser Preview and enter:

   ```text
   http://localhost:<exposed-port>
   ```

4. Replace `<exposed-port>` with the port shown by Live Server.
5. Verify that:
   - The New Year's Day alert is visible.
   - The `New` badge appears beside `Falafel`.
   - The `Order Online` button is visible.

## Stop the Server

After completing the lab:

1. Click the exposed port number in the bottom-right corner of Visual Studio Code.
2. Confirm that the server status changes to offline.

## Responsive Layout Note

Browser Preview may initially use a narrow screen. In that view, `col-12` elements can stack vertically and use the full available width.

Expand the Browser Preview panel to view the page at a larger screen size. The `col-lg-6` classes can then place the two menu columns side by side.

## Key Takeaways

- Bootstrap alerts provide clear, visually consistent notifications.
- Bootstrap badges highlight important labels or newly available items.
- Bootstrap buttons create recognizable calls to action.
- Bootstrap grid classes help components adapt to different screen sizes.

## Completion

Click **Mark as Completed** below the lab instructions to complete the activity.
