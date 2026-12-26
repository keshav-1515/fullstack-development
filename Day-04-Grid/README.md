# Day 4 — Part 2: CSS Grid

> Full-Stack Development Learning Journey | Beginner Revision Notes

I studied how CSS Grid controls rows and columns together. My saved practice page uses named areas for a header, sidebar, main section and footer. The Grid concepts are covered, and the final independent practical assessment is pending.

## Learning overview

| Status | Work |
| --- | --- |
| Concepts covered | Grid tracks, sizing, gaps, line-based placement, alignment, named areas and responsive columns |
| Saved practice | Named-area layout with flexible columns, fixed rows, gaps and individual area backgrounds |
| Pending | Final independent CSS Grid practical assessment |

---

## 1. Grid containers, items and dimensions

CSS Grid is a two-dimensional layout system. It lets me define **columns and rows** and place items where those tracks intersect. A **track** is one column or one row. A **cell** is the intersection of a single row and column.

| Layout | How it organises items | Practical use |
| --- | --- | --- |
| Flexbox | One dimension at a time. Each flex line distributes its items independently, even when lines wrap. | A navigation bar or a row of buttons |
| Grid | Two dimensions. Items can share column and row tracks and span several of them. | A page shell with a sidebar or a card layout with aligned columns |

Grid and Flexbox can work together. A page can use Grid for its sections and Flexbox for the links inside its navigation bar. [MDN CSS Grid layout guide](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Grid_layout)

The following snippets are supplementary learning examples. Section 10 describes the saved practice files.

### Basic Grid

```html
<div class="grid-container">
    <div>Item 1</div>
    <div>Item 2</div>
    <div>Item 3</div>
    <div>Item 4</div>
</div>
```

```css
.grid-container {
    display: grid;
}
```

The element with `display: grid` becomes the **Grid container**. Its direct children in normal flow become **Grid items**. With no column template, these four items are placed in a single column by default. The same markup can be reused with the track, spacing and alignment examples below.

## 2. Defining and sizing tracks

`grid-template-columns` defines the widths of the explicit columns. `grid-template-rows` defines the heights of the explicit rows. Each space-separated value describes one track. If auto-placement needs more tracks, the browser can create implicit ones.

### Three columns with fixed widths

```css
.grid-container {
    display: grid;
    grid-template-columns: 100px 200px 300px;
}
```

The widths are 100px, 200px and 300px. Together they need at least 600px, plus any gaps. The tracks keep these widths as the container gets narrower, so the grid can overflow.

### Fixed columns and rows

```css
.grid-container {
    display: grid;
    grid-template-columns: 150px 150px 150px;
    grid-template-rows: 100px 200px;
}
```

This defines three 150px columns and two rows. The first row is 100px high, and the second is 200px high.

### Percentage-based widths

```css
.grid-container {
    display: grid;
    grid-template-columns: 20% 20%;
}
```

Each column takes 20% of the Grid container's content width. In a 500px-wide content box the columns are 100px each. In a 750px-wide content box they become 150px each. Gaps take up space in addition to the percentage tracks, so two `50%` columns with a gap can overflow.

### Fractional widths and responsive sizing

```css
.grid-container {
    display: grid;
    grid-template-columns: 1fr 2fr 1fr;
    column-gap: 20px;
}
```

`fr` is a share of the space available to flexible tracks after gaps and any fixed tracks have been accounted for. The factors `1 + 2 + 1` give four shares, so the middle column gets two. If the container follows the browser width, the tracks grow or shrink with it.

| Container content width | Space after two 20px gaps | Track widths when content fits |
| --- | --- | --- |
| 640px | 600px | 150px / 300px / 150px |
| 440px | 400px | 100px / 200px / 100px |

Content can impose a minimum width. These ratios describe the layout when the columns can shrink to their calculated sizes. The number of columns in this template stays at three.

### Repeated tracks with `repeat()`

```css
.grid-container {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
}
```

`repeat(3, 1fr)` expands to `1fr 1fr 1fr`. It is useful when several tracks share the same sizing rule. [MDN `repeat()` reference](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Values/repeat)

## 3. Spacing with `gap`

```css
.grid-container {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    column-gap: 20px;
    row-gap: 30px;
}
```

`column-gap` adds space between neighbouring columns. `row-gap` adds space between neighbouring rows. The equivalent shorthand lists the row gap first.

```css
gap: 30px 20px;
```

A single value such as `gap: 10px` sets both directions to the same size. Use container padding to add space between the grid and its outer edge.

## 4. Placing items with Grid lines

Grid lines are the boundaries of tracks. Three columns have four vertical lines, and two rows have three horizontal lines. In the examples below, column lines count from the left and row lines from the top.

```text
Line 1     Line 2     Line 3     Line 4
  | Column 1 | Column 2 | Column 3 |
```

`grid-column` sets the column start and end lines, and `grid-row` sets the row start and end lines. With the three-column, two-row template from Section 2, apply this rule to a child with `class="featured"`.

```css
.featured {
    grid-column: 2 / 4;
    grid-row: 1 / 3;
}
```

The item spans columns 2 and 3 and rows 1 and 2. Line 4 is the far boundary of column 3. The column span is `4 - 2 = 2`, and the row span is `3 - 1 = 2`. [MDN line-based placement guide](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Grid_layout/Line-based_placement)

## 5. Aligning items and tracks

In the horizontal writing mode used here, the inline axis is horizontal and the block axis is vertical.

| Property | What moves | Axis in this example |
| --- | --- | --- |
| `justify-items` | Each item within its own Grid area | Horizontal |
| `align-items` | Each item within its own Grid area | Vertical |
| `justify-content` | The grid tracks within the container | Horizontal |
| `align-content` | The grid tracks within the container | Vertical |

```css
.grid-container {
    display: grid;
    width: 500px;
    height: 300px;
    grid-template-columns: repeat(2, 120px);
    grid-template-rows: repeat(2, 80px);
    gap: 20px;
    justify-items: center;
    align-items: center;
    justify-content: center;
    align-content: center;
    background-color: #eef2f7;
}

.grid-container > div {
    width: 60px;
    height: 32px;
    background-color: #dbeafe;
}
```

The fixed tracks and gaps occupy 260px × 180px. The two `*-content` declarations centre that rectangle inside the 500px × 300px container. The two `*-items` declarations centre each 60px × 32px item inside its 120px × 80px cell. The larger container leaves spare room to see the track alignment. [MDN Grid alignment guide](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Grid_layout/Box_alignment)

## 6. Named Grid areas

`grid-template-areas` gives the layout a readable map. Each quoted string describes a row, and each name inside that string identifies a cell. Repeating an area name across adjacent cells lets it span a rectangle.

```html
<div class="page-grid">
    <header class="page-header">Header</header>
    <aside class="page-sidebar">Sidebar</aside>
    <main class="page-content">Content</main>
    <footer class="page-footer">Footer</footer>
</div>
```

```css
.page-grid {
    display: grid;
    grid-template-columns: 1fr 3fr;
    grid-template-areas:
        "header header"
        "sidebar content"
        "footer footer";
    gap: 10px;
}

.page-header  { grid-area: header; }
.page-sidebar { grid-area: sidebar; }
.page-content { grid-area: content; }
.page-footer  { grid-area: footer; }
```

`grid-area` connects each item to a named area in the template. The header and footer use both columns, while the sidebar and content share the middle row. This example uses the area name `content`. The saved practice uses `main` for the same position.

## 7. Responsive columns with `minmax()`, `auto-fit` and `auto-fill`

```css
.cards {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
    gap: 20px;
}
```

Place one card per direct child of `.cards`. `minmax(200px, 1fr)` sets a 200px minimum and allows each column to share extra width. The browser fits as many columns as the container can hold, including the 20px gaps. As the container narrows, there are fewer columns and later cards flow onto new rows. This can work without a media query.

| Keyword | What happens when more columns can fit than there are cards |
| --- | --- |
| `auto-fit` | Empty tracks collapse. The occupied tracks can use the freed space. |
| `auto-fill` | Empty tracks stay in the grid, reserving room for additional cards. |

For example, a 640px container has room for three 200px tracks and two 20px gaps. With two cards, `auto-fill` keeps the empty third track. With `auto-fit`, the empty track and its adjoining gap collapse, leaving two 310px tracks and one 20px gap. With a container narrower than 200px, the minimum can cause overflow. [MDN automatic repetition reference](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Values/repeat#auto-fit)

## 8. HTML and CSS revision

```html
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Grid Practice</title>
</head>
<body>
    <h1>CSS Grid Practice</h1>
</body>
```

| HTML | Purpose |
| --- | --- |
| `<meta charset="UTF-8">` | Tells the browser how to decode the document's characters, including accented letters and symbols. |
| `<meta name="viewport" …>` | Sets the mobile layout viewport to the device width and starts at the initial scale of 1. |
| `<title>` | Names the document in the browser tab. It belongs in the document head. |
| `<h1>` | Adds a top-level heading to the visible page content. It belongs in the body. |

```css
body {
    background-color: #f1f5f9;
}

.grid-container {
    background-color: #e2e8f0;
}

.grid-container > div {
    background-color: #bfdbfe;
}
```

The `body` rule sets the page backdrop in this example. The container paints its own box and shows through in the gaps. Each child paints its own item box, which may take up all or part of its assigned area. This lets me use colour to see which layer I am styling.

## 9. Mistakes made and lessons learned

### 1. Class name mismatch

My HTML used `<div class="grid-Container">`, while the CSS used `.grid-container { display: grid; }`. In a standards-mode HTML document the class names are case-sensitive. Using `class="grid-container"` lets the selector match and activates Grid.

### 2. Percentage widths instead of fixed widths

I wrote `grid-template-columns: 20% 20%;` for an exercise asking for `grid-template-columns: 250px 250px;`. Both define two tracks. The first sets each track relative to the container width, while the exercise required each track to stay at 250px.

### 3. Counting columns instead of boundary lines

I used `grid-column: 2 / 3;` to try to cover two columns. That spans only column 2, because there is one track between those lines. `grid-column: 2 / 4;` spans columns 2 and 3.

### 4. Expecting the title to appear on the page

I initially expected `<title>` to render a heading in the page. Checking the browser tab and page content separately helped me see where each goes. `<title>` names the tab, and `<h1>` renders the heading within the page.

## 10. Saved practical implementation

The practice consists of the original HTML and its linked CSS. Open `sample.html` in a browser with `style.css` beside it. [sample.html](sample.html) · [style.css](style.css)

```text
Day-04-Grid/
├── README.md
├── sample.html
└── style.css
```

| Feature | What is in the saved files |
| --- | --- |
| Container | `.grid-container` with four children |
| Tracks | `1fr 3fr` columns and `80px 300px 80px` rows |
| Placement | `header` and `footer` span both columns. `sidebar` and `main` share the middle row. |
| Spacing | `gap: 10px` in both directions |
| Backgrounds | Red header, blue sidebar, green main and orange footer |
| Document head | A tab title and external stylesheet link |

The track, alignment and responsive snippets above are reading and practice examples. The saved page implements the named-area exercise. The final independent Grid assessment remains pending.

## 11. Learning outcomes and progress

I can choose Grid for layouts that share rows and columns, define track sizes with pixels, percentages or fractions, repeat tracks, and control spacing. I can place items by line numbers or named areas and choose between aligning an item in its area and aligning the tracks in a container. I understand how flexible tracks resize and how automatic repetition changes the number of columns as space changes.

| Day | Topic | Progress |
| --- | --- | --- |
| Day 1 | Web Fundamentals | Covered |
| Day 2 | HTML Fundamentals | Covered |
| Day 3 | CSS Fundamentals | Covered |
| Day 4 Part 1 | CSS Flexbox | Concepts covered and navigation assessment attempted |
| Day 4 Part 2 | CSS Grid | Concepts covered and final independent practical assessment pending |

## 12. Upcoming learning plan

My next topics follow the VIT Full-Stack Development syllabus. [Repository learning plan](../README.md#upcoming-learning-plan)
