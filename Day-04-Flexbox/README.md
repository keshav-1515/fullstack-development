# Day 4 — Part 1: CSS Flexbox

> Full-Stack Development Learning Journey | Beginner Revision Notes

Day 4 Part 1 focused on CSS Flexbox fundamentals, alignment, flexible sizing and an independent navigation-bar assessment. These notes distinguish concepts studied, code found in the local practice folder and improved examples discussed afterward. They record introductory learning, not mastery.

## Learning overview

| Item | Details |
| --- | --- |
| Main topic | CSS Flexbox |
| Video | [Traversy Media — Flexbox Crash Course (2022)](https://www.youtube.com/watch?v=3YW65K6LcIA) |
| Video progress | Approximately the first 16 minutes watched |
| Additional learning | Interactive explanations, practical questions and independent HTML/CSS exercises |
| Assessment | Navigation-bar attempt completed; learning assessment score: 7/10 |
| Next topic | Day 4 Part 2 — CSS Grid |

The complete video was **not** finished during this session. Learning continued through questions and practical exercises.

### Current learning status

| Status | Topics |
| --- | --- |
| Concepts studied | Flex containers and items, axes, direction, alignment, wrapping, gaps, ordering, flexible sizing, nested Flexbox and auto margins |
| Practically attempted | Multi-item Flexbox layout and a navigation bar with a left logo and right-side items |
| Improved through discussion | Auto-margin navigation pattern and nested Flexbox navigation pattern |
| Further revision required | Independent layouts, responsive navigation, multi-line alignment, flexible-size calculations and semantic navigation links |

---

## 1. Introduction to CSS Flexbox

Flexbox is a one-dimensional CSS layout system. It arranges items along one main direction at a time: a row or a column.

It is useful for:

- Aligning elements horizontally or vertically.
- Distributing available space.
- Reordering visual items.
- Letting items grow or shrink.
- Building navigation bars, button groups and component rows.

### Flex container and flex items

```html
<div class="flex-container">
    <div class="item">Item 1</div>
    <div class="item">Item 2</div>
    <div class="item">Item 3</div>
</div>
```

```css
.flex-container {
    display: flex;
}
```

- The element with `display: flex` becomes the **flex container**.
- Its direct children become **flex items**.
- Descendants nested deeper inside those items are not flex items of the outer container.

### `display: flex`

```css
.flex-container {
    display: flex;
}
```

This creates a block-level flex container. Its direct children are placed in a row by default because the default `flex-direction` is `row`.

---

## 2. Flex direction and axes

### `flex-direction`

```css
.flex-container {
    display: flex;
    flex-direction: row;
}
```

| Value | Behaviour |
| --- | --- |
| `row` | Items follow the inline direction, normally left to right in English |
| `column` | Items follow the block direction, normally top to bottom |
| `row-reverse` | Reverses the row's visual direction |
| `column-reverse` | Reverses the column's visual direction |

The reverse values change visual arrangement. They do not rewrite the HTML order, so semantic source order should still be meaningful.

### Main axis and cross axis

Flexbox alignment is based on axes rather than fixed horizontal and vertical directions.

| `flex-direction` | Main axis | Cross axis |
| --- | --- | --- |
| `row` or `row-reverse` | Horizontal | Vertical |
| `column` or `column-reverse` | Vertical | Horizontal |

`justify-content` works on the **main axis**. `align-items` works on the **cross axis**.

### Why identifying the axis matters

For a row:

```css
.flex-container {
    display: flex;
    flex-direction: row;
    justify-content: center;
    align-items: flex-end;
}
```

- `justify-content: center` centres items horizontally.
- `align-items: flex-end` places them at the bottom of the container.

For a column, the same properties act on different physical directions:

```css
.flex-container {
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: flex-end;
}
```

- `justify-content: center` centres items vertically.
- `align-items: flex-end` places them at the cross-axis end, normally the right side.

---

## 3. Main-axis alignment with `justify-content`

`justify-content` distributes flex items and free space along the main axis.

```css
.flex-container {
    display: flex;
    justify-content: space-between;
}
```

| Value | Result |
| --- | --- |
| `flex-start` | Packs items at the main-axis start |
| `flex-end` | Packs items at the main-axis end |
| `center` | Centres the group along the main axis |
| `space-between` | Places equal space between items, with first and last at the edges |
| `space-around` | Gives every item equal surrounding space; edge gaps are half the gaps between items |
| `space-evenly` | Makes all gaps, including edge gaps, equal |

### Spacing comparison

```text
space-between: |Item----Item----Item|
space-around:  |--Item----Item----Item--|
space-evenly:  |---Item---Item---Item---|
```

Exact spaces depend on available free space and item sizes.

---

## 4. Cross-axis alignment

### `align-items`

`align-items` sets the default cross-axis alignment for all items on a flex line:

```css
.flex-container {
    display: flex;
    align-items: center;
}
```

Common values include:

| Value | Result |
| --- | --- |
| `stretch` | Stretches auto-sized items across the cross axis; this is the default |
| `flex-start` | Places items at the cross-axis start |
| `flex-end` | Places items at the cross-axis end |
| `center` | Centres items on the cross axis |
| `baseline` | Aligns compatible text baselines |

The container needs usable cross-axis space before some alignment differences become visible. For example, vertical centring in a row is easier to observe when the container has a height.

### `align-self`

`align-self` overrides `align-items` for one flex item:

```css
.flex-container {
    display: flex;
    align-items: center;
}

.item-special {
    align-self: flex-end;
}
```

The normal items remain centred while `.item-special` moves to the cross-axis end.

---

## 5. Wrapping and multi-line alignment

### `flex-wrap`

```css
.flex-container {
    display: flex;
    flex-wrap: wrap;
}
```

| Value | Behaviour |
| --- | --- |
| `nowrap` | Keeps items on one flex line; default value |
| `wrap` | Allows items to move onto additional lines |
| `wrap-reverse` | Wraps onto additional lines in the reverse cross-axis direction |

Wrapping does not make a layout responsive by itself. Item widths, container size and overflow behaviour must still be considered.

### `align-content`

`align-content` distributes **multiple flex lines** across available cross-axis space:

```css
.flex-container {
    display: flex;
    flex-wrap: wrap;
    align-content: space-between;
}
```

It has no meaningful multi-line distribution effect when there is only one flex line.

| Property | What it aligns |
| --- | --- |
| `align-items` | Items within each flex line |
| `align-content` | The flex lines as a group |

If the requirement is to keep the first row at the top and the second row at the bottom, `align-content: space-between` is appropriate. `space-evenly` would also add equal space before the first line and after the last line.

---

## 6. Gaps and spacing

### `gap`

`gap` inserts consistent space between flex items without adding space outside the item group.

```css
.flex-container {
    display: flex;
    gap: 20px;
}
```

### Row and column gaps

```css
.flex-container {
    row-gap: 40px;
    column-gap: 15px;
}
```

Equivalent shorthand:

```css
gap: 40px 15px;
```

The two-value order is:

```text
gap: row-gap column-gap;
```

### Padding, margin and gap

| Property | Location | Common use |
| --- | --- | --- |
| `padding` | Inside an element, between content and border | Space between navigation content and bar edges |
| `margin` | Outside an individual element | Separate an item or use auto margins to absorb free space |
| `gap` | Between items managed by a flex/grid container | Consistent spacing between siblings |

`gap` does not normally create a gap between the first item and the container edge. Container `padding` is useful for that edge spacing.

---

## 7. Reordering flex items

The `order` property changes an item's visual position:

```css
.item-a {
    order: 2;
}

.item-b {
    order: -1;
}
```

Important rules:

- Every flex item has a default `order` of 0.
- Items are arranged in ascending order values.
- Negative values appear before zero.
- `order: 1` does not mean “first”; it appears after items whose order is 0.
- Items with the same order retain their relative HTML sequence.

`order` changes visual order, not document order. Keyboard navigation and screen readers may continue to follow the HTML order, so it should not be used to repair incorrect semantic structure.

---

## 8. Flexible item sizing

### `flex-grow`

`flex-grow` controls how an item receives positive free space.

```css
.item-1 {
    flex-grow: 1;
}

.item-2 {
    flex-grow: 2;
}

.item-3 {
    flex-grow: 0;
}
```

A factor of 2 receives twice the grow share of a factor of 1. A factor of 0 does not receive a grow share.

### `flex-shrink`

`flex-shrink` controls how an item gives up space when the items require more room than the container provides:

```css
.item-1 {
    flex-shrink: 0;
}
```

A value of 0 prevents that item from participating in normal shrinking. Shrink distribution is weighted by both the shrink factor and the item's flex base size.

### `flex-basis`

`flex-basis` provides the item's initial main-axis size before free space is distributed:

```css
.item {
    flex-basis: 150px;
}
```

For a row, this normally affects initial width. For a column, it normally affects initial height.

### Flex shorthand

```css
.item {
    flex: 1 1 150px;
}
```

The order is:

```text
flex: grow shrink basis;
```

This example means:

- `flex-grow: 1`
- `flex-shrink: 1`
- `flex-basis: 150px`

---

## 9. Mathematical understanding of Flexbox

These examples use simplified conditions so the distribution is easy to understand. They assume no margins, gaps, borders, padding, minimum-size restrictions or other constraints.

### Flex-grow example

Container width:

```text
600px
```

Three initial item widths:

```text
100px + 100px + 100px = 300px
```

Remaining space:

```text
600px - 300px = 300px
```

Grow factors:

| Item | Grow factor |
| --- | ---: |
| Item 1 | 1 |
| Item 2 | 2 |
| Item 3 | 0 |

Total grow factor:

```text
1 + 2 + 0 = 3
```

Each grow share is:

```text
300px / 3 = 100px
```

| Item | Initial width | Extra width | Final width |
| --- | ---: | ---: | ---: |
| Item 1 | 100px | 1 × 100px | 200px |
| Item 2 | 100px | 2 × 100px | 300px |
| Item 3 | 100px | 0 × 100px | 100px |

Final widths:

```text
200px, 300px, 100px
```

### Flex-shrink example: equal factors

Container width:

```text
300px
```

Required width:

```text
150px + 150px + 150px = 450px
```

Shortage:

```text
450px - 300px = 150px
```

All items have equal base sizes and `flex-shrink: 1`, so each loses:

```text
150px / 3 = 50px
```

Final widths:

```text
100px, 100px, 100px
```

### Flex-shrink example: first item cannot shrink

Shrink factors:

| Item | Initial width | Shrink factor |
| --- | ---: | ---: |
| Item 1 | 150px | 0 |
| Item 2 | 150px | 1 |
| Item 3 | 150px | 1 |

Item 1 keeps 150px. Items 2 and 3 share the 150px shortage equally because their initial sizes and shrink factors are equal:

```text
150px / 2 = 75px loss each
```

Final widths:

```text
150px, 75px, 75px
```

In real layouts, shrinking is based on the shrink factor multiplied by the flex base size. Minimum content sizes, `min-width`, padding, borders, margins and gaps can change the final result.

---

## 10. Nested Flexbox and auto margins

### Nested Flexbox

A flex item can also become a flex container:

```html
<div class="outer">
    <div class="item">
        <span>Child A</span>
        <span>Child B</span>
    </div>
</div>
```

```css
.outer {
    display: flex;
}

.item {
    display: flex;
    justify-content: space-between;
}
```

The outer container controls where `.item` is placed. Applying `display: flex` to `.item` independently controls the layout of `.item`'s direct children.

This is useful when a navigation bar is one flex row, while the navigation links form a separate inner flex row.

### Auto margins

Auto margins can absorb available free space:

```css
.logo {
    margin-right: auto;
}
```

In a left-to-right row, the logo's automatic right margin takes the available space between the logo and later items. This keeps the logo on the left and pushes the remaining items to the right.

---

## 11. Additional HTML and CSS concepts

### UTF-8 character encoding

```html
<meta charset="UTF-8">
```

This tells the browser to interpret the document using UTF-8, which supports a wide range of characters. It should appear early in the document `head`.

### Viewport meta tag

```html
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

This makes the layout viewport match the device width and sets the initial zoom scale. It is important for responsive layouts on mobile devices.

### `X-UA-Compatible`

```html
<meta http-equiv="X-UA-Compatible" content="IE=edge">
```

This was historically used to request the newest rendering mode in older versions of Internet Explorer. It is a legacy compatibility instruction and is generally unnecessary for modern browsers.

### Universal selector

```css
* {
    box-sizing: border-box;
    margin: 0;
    padding: 0;
}
```

The universal selector `*` selects every element. This example applies predictable box sizing and removes default spacing.

### `box-sizing: border-box`

With the default content-box model, declared width excludes padding and border. With `border-box`, the declared width includes content, padding and border:

```css
* {
    box-sizing: border-box;
}
```

This usually makes layout sizing easier to reason about.

### `nth-of-type()`

```css
.item:nth-of-type(1) {
    margin-right: auto;
}
```

`:nth-of-type()` matches an element according to its position among siblings of the same element type. It does not simply count elements with the same class. In the current navigation HTML, all items are `div` elements, so the first `div.item` matches.

### Text colour

```css
body {
    color: white;
}
```

The `color` property sets the foreground text colour and normally inherits into descendants unless another rule overrides it.

### Padding shorthand

```css
padding: 0 20px;
```

Two values mean:

```text
padding: vertical horizontal;
```

Therefore, top and bottom are 0, while left and right are 20px.

### Why clearfix is unnecessary in Flexbox

Clearfix techniques were commonly used to make a parent contain floated children. Flex items are not floated for Flexbox layout. A flex container participates in normal layout and contains its flex items, so a float-clearing workaround is not needed.

---

## 12. Practical files preserved

The local practice files are copied without replacing the original code:

```text
Day-04-Flexbox/
├── README.md
├── Flexbox-Practice/
│   ├── sample.html
│   └── style.css
└── Navigation-Bar/
    ├── q1.html
    └── style1.css
```

### General Flexbox practice

[`Flexbox-Practice/sample.html`](Flexbox-Practice/sample.html) contains five flex items and the metadata discussed during the lesson.

[`Flexbox-Practice/style.css`](Flexbox-Practice/style.css) contains:

- Universal box-sizing and spacing reset.
- A 400px-high flex container.
- `flex-wrap: wrap`.
- `align-items: center`.
- Large 400px × 400px items.
- Empty `nth-of-type()` practice rules.

It also preserves this incomplete declaration:

```css
justify-content: ;
```

Because the value is missing, the browser ignores that declaration. This is useful evidence of an unfinished experiment, not a completed alignment setting.

### Navigation-bar assessment

[`Navigation-Bar/q1.html`](Navigation-Bar/q1.html) contains:

- LOGO
- HOME
- ABOUT
- CONTACT

[`Navigation-Bar/style1.css`](Navigation-Bar/style1.css) contains:

- An 80px-high flex container.
- A black background and white text.
- Cross-axis centring with `align-items: center`.
- Main-axis end alignment.
- `margin-right: auto` on the first item, pushing the remaining items right.

The saved file therefore already contains the corrected auto-margin idea. The earlier `margin: 80px` attempt described in the learning notes is not present in the current local file, so it is not presented as saved source code.

The saved CSS also still contains:

- `flex-wrap: wrap`, although the exercise was intended to stay on one line.
- A stray `X` after the last rule, which is invalid CSS text.

These details are preserved rather than silently corrected. The file is an original learning artifact, not a polished production navigation component.

---

## 13. Mistakes made and lessons learned

### Mistake 1: Confusing the main and cross axes

I initially assumed `justify-content` always meant horizontal alignment and `align-items` always meant vertical alignment.

**Correction:** Their physical direction depends on `flex-direction`. I should identify the main axis and cross axis first.

### Mistake 2: Interchanging alignment properties

I interchanged `justify-content` and `align-items` while trying to create bottom-centre alignment and vertical space distribution.

**Correction:** Use `justify-content` for the main axis and `align-items` for items on the cross axis. For multiple wrapped lines, consider `align-content`.

### Mistake 3: Reversing gap shorthand values

Correct syntax:

```css
gap: row-gap column-gap;
```

Example:

```css
gap: 40px 15px;
```

This creates 40px between rows and 15px between columns.

### Mistake 4: Misunderstanding `order`

I assumed `order: 1` placed an item first.

**Correction:** Items are sorted by ascending order. The default is 0, so an item with order 1 comes after default-order items. Equal-order items retain their original HTML sequence.

### Mistake 5: Confusing `space-between` and `space-evenly`

I used `align-content: space-evenly` when the requirement was to put the first row at the top and the second row at the bottom.

Correct choice:

```css
align-content: space-between;
```

`space-between` places the first and last lines at the cross-axis edges. `space-evenly` also leaves equal space at both outer edges.

### Mistake 6: Incorrect logo positioning

Initial idea:

```css
.item:nth-of-type(1) {
    margin: 80px;
}
```

This adds 80px on all four sides and does not express the intended “use all remaining space after the logo” relationship.

Improved approach:

```css
.item:nth-of-type(1) {
    margin-right: auto;
}
```

The auto right margin absorbs available main-axis space and pushes later items to the right.

### Mistake 7: Unnecessary wrapping

I used:

```css
flex-wrap: wrap;
```

The navigation exercise was intended to remain on one line. The default `flex-wrap: nowrap` is appropriate for that exercise. Responsive production navigation may need a different intentional strategy when space becomes limited.

---

## 14. Practical assessment — Navigation Bar

### Requirements

- Height: 80px
- Black background
- White text
- Logo on the left
- HOME, ABOUT and CONTACT on the right
- Items vertically centred
- Equal spacing between navigation items

My independent attempt received a learning assessment score of **7/10**.

The original attempt is preserved in the [`Navigation-Bar`](Navigation-Bar/) directory. It demonstrates the core Flexbox structure and corrected auto-margin technique, but it is not treated as a finished production navigation bar.

### Improved learning example using auto margins

```css
.flex-container {
    height: 80px;
    display: flex;
    background-color: black;
    color: white;
    align-items: center;
    gap: 20px;
    padding: 0 20px;
}

.item:nth-of-type(1) {
    margin-right: auto;
}
```

How it works:

1. `display: flex` creates one navigation row.
2. `align-items: center` vertically centres the items.
3. `margin-right: auto` makes the logo consume the free space after it.
4. `gap: 20px` creates fixed 20px spacing between HOME, ABOUT and CONTACT.
5. `padding: 0 20px` optionally keeps content away from the bar edges.

### Alternative learning example using nested Flexbox

HTML:

```html
<div class="flex-container">
    <div class="logo">LOGO</div>

    <div class="nav-links">
        <div>HOME</div>
        <div>ABOUT</div>
        <div>CONTACT</div>
    </div>
</div>
```

CSS:

```css
.flex-container {
    height: 80px;
    display: flex;
    background-color: black;
    color: white;
    justify-content: space-between;
    align-items: center;
    padding: 0 20px;
}

.nav-links {
    display: flex;
    width: 50%;
    justify-content: space-evenly;
}
```

The outer container separates the logo and link group. The inner `.nav-links` container independently distributes its children.

These improved snippets are learning examples. They were discussed but are not saved as separate executed practice files in this repository.

### Fixed `gap` versus dynamic `space-evenly`

| `gap` | `space-evenly` |
| --- | --- |
| Keeps a specified distance such as 20px | Calculates equal spaces from available container width |
| Does not stretch when more space becomes available | Spacing grows or shrinks with free space |
| Useful for predictable component spacing | Useful for distributing items across a defined region |

Padding is optional for the layout logic, but it improves visual spacing between the first/last content and the navigation bar edges.

### Semantic navigation

A functional navigation bar should normally use meaningful navigation markup and anchor elements:

```html
<nav>
    <a href="/">HOME</a>
    <a href="/about">ABOUT</a>
    <a href="/contact">CONTACT</a>
</nav>
```

The current practice uses `div` elements and demonstrates layout only; it does not implement working navigation destinations.

---

## 15. Learning outcomes

By the end of Day 4 Part 1, I gained an introductory understanding of:

- Creating one-dimensional flexible layouts.
- Identifying the main and cross axes.
- Controlling alignment along both axes.
- Distributing available space between elements.
- Allowing items to wrap onto multiple lines.
- Controlling spacing with gap, padding and margins.
- Letting items grow and shrink.
- Reordering visual items.
- Aligning wrapped flex lines.
- Using auto margins to separate navigation groups.
- Using nested Flexbox to control inner content independently.
- Identifying and correcting common layout mistakes.

I completed the Flexbox concepts and attempted the navigation-bar assessment, but I still need more independent implementation and responsive-layout practice.

## 16. Progress status

- [x] Day 1 — Web Fundamentals
- [x] Day 2 — HTML Fundamentals
- [x] Day 3 — CSS Fundamentals
- [x] Day 4 Part 1 — CSS Flexbox concepts
- [x] Day 4 Part 1 — Navigation-bar assessment attempted
- [ ] Day 4 Part 2 — CSS Grid

CSS Grid is an upcoming topic and is not marked as completed.

## 17. Quick revision

```text
display: flex          → Creates a flex container
direct children       → Become flex items

flex-direction        → Defines the main axis
justify-content       → Main-axis alignment
align-items           → Cross-axis item alignment
align-self            → Cross-axis override for one item

flex-wrap             → Controls single or multiple lines
align-content         → Distributes multiple flex lines

gap                   → Space between items
padding               → Space inside container edges
margin                → Space outside an item
margin-right: auto    → Absorbs free space after an item

order                 → Ascending visual order; default is 0
flex-grow             → Receives positive free space
flex-shrink           → Gives up space when necessary
flex-basis            → Initial main-axis size
flex: 1 1 150px       → grow shrink basis

row                   → Main axis horizontal
column                → Main axis vertical

Nested Flexbox        → A flex item can align its own children
```

---

**Day 4 Part 1 — CSS Flexbox concepts completed and navigation-bar assessment attempted.**
