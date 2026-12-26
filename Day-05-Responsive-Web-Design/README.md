# Day 5 — Responsive Web Design

> Full-Stack Development Learning Journey | Beginner Revision Notes

My goal was to learn how a website adapts to mobile, tablet and desktop screen sizes using CSS. I studied viewport settings, media queries, responsive units, images, Flexbox and Grid. My saved practice focuses on a mobile-first navigation bar. The independent final assessment is pending.

| Status | Work |
| --- | --- |
| Concepts covered | Viewport testing, breakpoints, mobile-first and desktop-first layouts, responsive images, Flexbox and Grid |
| Saved practice | A navbar with nested Flexbox containers and a `768px` breakpoint |
| Pending | Independent assessment combining navigation, cards, an image and responsive backgrounds |

## 1. Fixed and responsive layouts

A fixed layout uses dimensions that stay the same as the available space changes. A wrapper with `width: 960px` is wider than a `390px` viewport, so some content may extend past the right edge and require horizontal scrolling. Unbreakable text, wide images and fixed-width columns can also cause this overflow.

A responsive layout uses available space. It can shrink, wrap or rearrange content so that it remains readable and usable at different widths.

```css
.page {
    width: 100%;
    max-width: 960px;
    margin-inline: auto;
}
```

This wrapper can fit a narrow parent and stops growing at `960px`. Breakpoints can then change the layout when flexible sizing alone is insufficient.

## 2. Viewport meta tag and Chrome DevTools

```html
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

- `width=device-width` asks the browser to use the device width in CSS pixels for the layout viewport.
- `initial-scale=1.0` sets the starting zoom to 100%.

Without the tag, a mobile browser can lay out the page in a wider virtual viewport and scale the result down to fit the screen. Text can look smaller, and a query intended for narrow screens may evaluate against that wider layout viewport. With the tag, the layout width can reflect the device width and the intended narrow-screen rules can apply. [MDN viewport documentation](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/meta/name/viewport)

### Viewport testing exercise

1. Open the page in Chrome and open DevTools with `Ctrl+Shift+I` on Windows.
2. Click the phone/tablet icon to toggle the device toolbar. With DevTools open, `Ctrl+Shift+M` is the Windows shortcut.
3. Choose **Responsive** and try a narrow, medium and wide viewport, such as `390px`, `768px` and `1280px`.
4. Check both sides of each breakpoint and the breakpoint itself. For the saved navbar, try `767px`, `768px` and `769px`.
5. Look for horizontal scrolling, broken text wrapping and unexpected alignment. Use the Elements panel to see which CSS rules match. To observe viewport scaling, compare a temporary copy with the meta tag removed and reload in mobile emulation.

These are practice steps and suggested widths. Device Mode approximates mobile behaviour. [Chrome DevTools Device Mode guide](https://developer.chrome.com/docs/devtools/device-mode)

## 3. Media queries, breakpoints and the cascade

`@media` applies a set of rules when its condition is true. For viewport width, `min-width` means **greater than or equal to** and `max-width` means **less than or equal to**. A query written with `and` requires both conditions to match. [MDN guide to media queries](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Media_queries/Using)

```css
body {
    background-color: #f4f4f5;
}

@media (min-width: 600px) and (max-width: 1024px) {
    body {
        background-color: #dbeafe;
    }
}

@media (min-width: 1024px) {
    body {
        background-color: #dcfce7;
    }
}
```

| Viewport width | Expected background |
| --- | --- |
| Below `600px` | Light grey from the base rule |
| `600px` up to but below `1024px` | Light blue from the two-condition rule |
| `1024px` and wider | Light green from the last rule |

At exactly `1024px`, both queries match. The media conditions do not add selector specificity. In this stylesheet, both declarations have equal priority and specificity, so the later one wins. If the matching rules set different properties, both can apply.

Breakpoints are widths where the layout needs to change. Start resizing from a narrow screen and add a breakpoint when the items have enough room to sit side by side or when a layout begins to crowd. Mobile, tablet and desktop describe useful test sizes. The best breakpoint depends on the content, padding, gaps and available space.

## 4. Mobile-first and desktop-first card layouts

The examples below use the same markup. Load one CSS version at a time.

```html
<section class="cards" aria-label="Example cards">
    <article>Card 1</article>
    <article>Card 2</article>
    <article>Card 3</article>
</section>
```

### Mobile-first with `min-width`

```css
.cards {
    display: grid;
    grid-template-columns: 1fr;
    gap: 20px;
}

@media (min-width: 600px) {
    .cards { grid-template-columns: repeat(2, 1fr); }
}

@media (min-width: 1024px) {
    .cards { grid-template-columns: repeat(3, 1fr); }
}
```

Start with one column. Add wider rules in increasing order, since a large viewport also matches the smaller `min-width` queries.

### Desktop-first with `max-width`

```css
.cards {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 20px;
}

@media (max-width: 1023px) {
    .cards { grid-template-columns: repeat(2, 1fr); }
}

@media (max-width: 599px) {
    .cards { grid-template-columns: 1fr; }
}
```

Start with three columns. Add narrower rules in decreasing order, so the smallest matching rule comes last. These versions produce the same column counts at whole CSS-pixel widths. For exact equivalence at fractional widths, use `(width < 1024px)` and `(width < 600px)` for the desktop-first overrides.

Expected card placement for either approach at the sample widths

```text
390px              768px              1280px
[ 1 ]              [ 1 ] [ 2 ]        [ 1 ] [ 2 ] [ 3 ]
[ 2 ]              [ 3 ]
[ 3 ]
```

## 5. Responsive CSS units

| Unit | What it is relative to | Example |
| --- | --- | --- |
| `px` | A CSS pixel, whose on-screen size can vary with zoom and display density | `border: 1px solid` |
| `%` | Depends on the property. For an ordinary block's width, it usually refers to the containing block's width. | `width: 50%` |
| `em` | The element's font size for spacing. In `font-size`, it refers to the inherited font size. | `padding: 1em` |
| `rem` | The root `html` element's font size | `gap: 1.25rem` |
| `vw` | 1% of the viewport width | `width: 80vw` |
| `vh` | 1% of the large viewport height in current CSS | `min-height: 100vh` |
| `dvh` | 1% of the dynamic viewport height, which can change as browser controls appear or disappear | `min-height: 100dvh` |

In a 600px-wide parent inside a 1000px-wide viewport, `width: 50%` gives 300px and `width: 50vw` gives 500px. That explains why a viewport-relative size can outgrow a narrow parent. [MDN CSS length units](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Values/length)

## 6. Responsive images

```html
<img class="practice-image" src="example.jpg" alt="Description of the exercise image"
     width="1000" height="500">
```

`example.jpg` stands for a local image in this exercise. Use the actual image's dimensions and describe its content in the `alt` text.

| CSS | Effect |
| --- | --- |
| `width: 400px` | Requests a fixed width, which can overflow a container narrower than 400px. |
| `width: 100%` | Fills the available width and can enlarge a small source image. |
| `max-width: 100%` | Caps the width to the container. With `width: auto`, the image can shrink without being enlarged just to fill the space. |
| `height: auto` | Lets the browser calculate height from the image's aspect ratio when its width changes. |

```css
.practice-image {
    width: auto;
    max-width: 100%;
    height: auto;
}
```

A 1000 × 500px image has a width-to-height ratio of 2:1. Scaling its width to 400px multiplies both dimensions by `400 / 1000 = 0.4`. Its height becomes `500 × 0.4 = 200px`.

`img` is an element selector for every `<img>`. `.img` selects elements with `class="img"`. The example uses a class so the rule can target a specific group of images.

## 7. Responsive Flexbox cards

Reuse the three-card markup from Section 4 with this Flexbox stylesheet. `flex-wrap: wrap` lets items that cannot fit move onto a new flex line. The default is `nowrap`.

```css
.cards {
    display: flex;
    flex-wrap: wrap;
    gap: 20px;
}

.cards > article {
    box-sizing: border-box;
    flex: 0 0 100%;
    min-width: 0;
}

@media (min-width: 600px) {
    .cards > article { flex-basis: calc((100% - 20px) / 2); }
}

@media (min-width: 1024px) {
    .cards > article { flex-basis: calc((100% - 40px) / 3); }
}
```

`flex-basis` sets the starting width for these row items. The cards take one full line at narrow widths. At larger widths, subtract one gap for two cards or two gaps for three cards before dividing the remaining width. Two `50%` items already use the whole row, so an added gap can force one onto the next line.

## 8. Responsive Grid cards

```css
.cards {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
    gap: 20px;
}
```

`repeat()` repeats the sizing rule. `auto-fit` creates as many columns as can fit and collapses tracks that stay empty. `minmax(200px, 1fr)` gives each track a 200px minimum and lets occupied tracks share the remaining space. This lets the number of columns change without media queries.

Three columns need at least `3 × 200px + 2 × 20px = 640px` of usable container width. With three cards and `700px` available, there is `660px` left after the gaps, so each column grows to `220px`. At `630px` only two 200px minimums plus a gap fit. Below `200px`, even one column can overflow. A smaller minimum or `minmax(min(100%, 200px), 1fr)` can handle very narrow containers. [MDN reference for `repeat()`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Values/repeat)

| Flexbox | Grid |
| --- | --- |
| Each flex line lays out its items independently. | Rows and columns share a track structure. |
| Percentages and `calc()` can define the item widths at chosen breakpoints. | `auto-fit` and `minmax()` can vary the column count with the available space. |
| Useful for navigation, rows of buttons or wrapping groups of items. | Useful for cards that should align across rows and columns. |

## 9. Responsive navigation with nested Flexbox

This supplementary example makes both the outer navbar and the inner link group horizontal at the breakpoint.

```html
<nav class="navbar" aria-label="Main navigation">
    <a class="logo" href="#home">Logo</a>
    <div class="nav-links">
        <a href="#home">Home</a>
        <a href="#about">About</a>
        <a href="#contact">Contact</a>
    </div>
</nav>
```

```css
.navbar,
.nav-links {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 20px;
}

.navbar {
    padding: 20px;
    background-color: #18181b;
}

.navbar a {
    color: white;
}

@media (min-width: 768px) {
    .navbar {
        flex-direction: row;
        justify-content: space-between;
    }

    .nav-links {
        flex-direction: row;
    }
}
```

The parent controls the logo and the link group as two items. The nested `.nav-links` container controls its three links. At narrow widths both containers stack vertically. At wider widths each needs its own `flex-direction: row` setting. In the outer row, `justify-content: space-between` separates the logo and the link group, `align-items: center` aligns them vertically, and `gap` sets spacing between children in each container.

## 10. Saved practice and studied examples

```text
Day-05-Responsive-Web-Design/
├── README.md
├── sample.html
└── style.css
```

The original practice HTML and CSS are preserved. [sample.html](sample.html) · [style.css](style.css)

| Exercise | Evidence |
| --- | --- |
| Viewport sizing and Chrome DevTools | The saved HTML has the viewport meta tag. Device Toolbar steps and the comparison with a missing tag are learning notes. |
| Responsive navbar | Both saved containers start as columns. At `768px` and up the saved rule changes `.navbar` to a row. `.nav-links` keeps its column direction in the current file. |
| Media query backgrounds and mobile-first and desktop-first cards | The guide contains separate learning snippets for these exercises. |
| Image resizing, responsive Flexbox cards and responsive Grid cards | The guide contains supplementary examples. The saved page contains the navbar markup only. |

The original HTML contains an unmatched closing `</div>` after `</nav>`. The stylesheet ends without the closing `}` for its media query. These are source-review observations, and the supplied files are preserved for revision.

## 11. Mistakes made and lessons learned

| What I misunderstood | What I learned |
| --- | --- |
| I expected Flexbox items to wrap automatically. | The default is `nowrap`. Set `flex-wrap: wrap` to allow another line. |
| I mixed up `min-width` and `max-width`. | `min-width` is inclusive from that value upward. `max-width` is inclusive from that value downward. |
| I misunderstood which overlapping media query wins. | When declarations have equal cascade priority and specificity, the last matching declaration wins. |
| I expected mobile-first and desktop-first layouts to look different. | Both can produce the same layout with different defaults and breakpoint overrides. |
| I had trouble opening Chrome's responsive toolbar. | Open DevTools and use the phone/tablet icon or `Ctrl+Shift+M` on Windows. |
| I wondered why text looked smaller on mobile without the viewport tag. | A mobile browser can render in a wider virtual layout viewport and scale that page down. |
| I confused `img` with `.img`. | `img` targets the HTML element. `.img` targets an explicit class. |
| I expected a 1000 × 500px image to resize to 400 × 500px. | With `height: auto`, the 2:1 aspect ratio gives 400 × 200px. |
| I treated the `minmax()` minimum as the final width and forgot the gaps. | The minimum helps determine how many tracks fit. Available space after the gaps controls how far the tracks can grow. |
| I expected the parent's flex direction to change the inner layout too. | Each Flexbox container has its own direction and controls only its direct children. |

## 12. Key takeaways

- Base responsive decisions on the viewport and available container space. Check what happens at and around each breakpoint.
- Mobile-first CSS defines the narrow layout by default and progressively adds wider layouts with media queries.
- Use Flexbox to organise items along one axis and Grid to share rows and columns across items.
- Resize images with their aspect ratio intact. Use `max-width` to let an image fit without forcing it to fill its parent.
- Set directions independently for nested Flexbox containers.
- Combine `auto-fit` and `minmax()` for Grid columns that adapt to available space, including gaps.

## 13. Final practical assessment — Pending

The independent assessment has been assigned and is awaiting implementation.

- [ ] Responsive navigation bar using Flexbox.
- [ ] Six cards using CSS Grid with a `20px` gap.
- [ ] One card column on mobile and three on desktop.
- [ ] Responsive image that keeps its aspect ratio.
- [ ] Mobile-first styles with different mobile and desktop background colours.
- [ ] Viewport meta tag.
