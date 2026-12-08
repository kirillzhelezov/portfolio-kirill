# Practical Session 4 – Portfolio Website: Box Model, Flexbox, and Responsive Design

WEF1UE/WEF1PR Web Fundamentals | Nov 10, 2026 | Wolfgang Hochleitner | Code-along

Continue working on your page from the last sessions: add spacing, arrange elements, and create a simple responsive version of your page.

## Spacing and Positioning

The lecture explained the box model, so you now know how to define width, height, spacing, and borders. Use this knowledge to set the spacing according to your Figma prototype.

- Define the width and height of elements with `width` and `height`.
- Percentages refer to the parent element, so `height: 100%` usually has no effect, because `<body>` has no height. For an element that fills the entire screen (e.g., your header), use viewport units instead: `100svh` is the height of the visible area. Prefer `svh` over `vh`, since on phones, `100vh` is taller than the visible area while the address bar is shown.
- With `calc()`, you can calculate sizes and mix units, e.g., `height: calc(100svh - 2rem)` for a header with a `1rem` margin at the top and bottom.
- Define the inner and outer spacing of an element with `padding` and `margin`.
- Define borders with `border`.

You also learned how to position elements with the `position` property. Use it, e.g., to keep your navigation at the top of the viewport while scrolling (`position: sticky` or `position: fixed`) or to place an element on top of another one (`position: absolute` inside an element with `position: relative`). Don't use `float` to arrange elements side by side. It is meant for text flowing around an image, and as a layout tool it causes many problems.

## Arranging Elements with Flexbox

Use the basics of the CSS Flexible Box Layout (Flexbox) from the lecture to place elements side by side, e.g., the items of your navigation, your skills, or your portfolio images:

- Give the parent element (e.g., the `<ul>` of the navigation) the property `display: flex`. Its children are then placed in a row.
- Set the spacing between the children with `gap`.
- An `auto` margin takes up all the free space in a flex container. With `margin-inline-start: auto`, e.g., you push your navigation to the right end of a bar, while the logo stays on the left.
- With `flex-wrap: wrap`, the children wrap into a new line when there isn't enough space. This already makes a row of images responsive.

You go deeper into Flexbox (alignment, centering, sizing of the children) and the CSS Grid Layout in the next session.

## A Container for the Content

So far, your page has used the full width of the browser window. Now define a container for the content whose (maximum) width you can control. This way, the content doesn't spread out too far on ultrawide displays. There are two options:

- One container around all structural elements, styled with an ID selector (since it is unique).
- One container inside each structural element, styled with a class selector (since it occurs several times).

The markup for option 1 could look like this:

```html
<body>
    <div id="container">
        <header>...</header>
        <main>
            <section>...</section>
            <section>...</section>
            <section>...</section>
        </main>
        <footer>...</footer>
    </div>
</body>
```

Option 2 like this:

```html
<body>
    <header>
        <div class="container">...</div>
    </header>
    <main>
        <section>
            <div class="container">...</div>
        </section>
        <section>
            <div class="container">...</div>
        </section>
        <section>
            <div class="container">...</div>
        </section>
    </main>
    <footer>
        <div class="container">...</div>
    </footer>
</body>
```

Choose the approach that suits your page better; both work, as do variations of them. Option 2 creates more complex markup, but it makes sense when the structural elements have background images or colors that should still fill the entire width. The structural elements (`<header>`, `<main>`, `<section>`, and `<footer>`) keep the full viewport width, and only their content is limited by the container. With option 1, these elements are always as wide as the container; only `<body>` still has the full width.

Limit the width of the container with `max-width` (not `width`), so it shrinks with narrower windows without a media query. Center it horizontally with `margin-inline: auto` and arrange your content inside it according to your design prototype as well as you can. In the next session, you align the content to a grid (with the CSS Grid Layout or the Bootstrap framework).

## Responsive Design

Make sure your layout works on different devices by adapting it with media queries.

Decide whether you want to work desktop first or mobile first. Both are fine, but desktop first is probably easier to start with. Then define at least one breakpoint (at a certain viewport width) where the layout changes, e.g., `@media (width <= 48rem) { ... }`. How the layout changes is up to you. The following considerations may help:

- **Absolute units**: Absolute sizes, e.g., a `width` in pixels (`px`), are usually a problem on responsive pages. Use relative units instead (`rem`, `em`, or `%`).
- **Navigation**: On narrow viewports, a horizontal navigation can be arranged vertically, e.g., with `flex-direction: column` (or hidden behind a hamburger menu ☰, which usually requires JavaScript).
- **Font sizes**: Headings and large text may have to be smaller. Manual line breaks may no longer fit either. The [`clamp()`](https://developer.mozilla.org/en-US/docs/Web/CSS/clamp) function lets you define a range within which the font size adapts automatically.
- **Images**: Images side by side can be stacked. A fixed size in pixels may have to depend on the viewport width instead (percentages or `vw` units). `max-width: 100%` keeps an image from becoming wider than its parent.
- **Background images**: They usually adapt automatically with `background-size: cover`. Very large images can be replaced with smaller versions.

Don't forget to add the viewport meta tag to the `<head>`, otherwise your media queries won't work on mobile devices. You can copy it from here:

```html
<meta name="viewport" content="width=device-width, initial-scale=1">
```

## Tips and Guidelines

- Your HTML markup must be valid according to the current HTML standard. The only criterion is the [W3C Markup Validator](https://validator.w3.org/). Validate your page regularly and fix any errors.
- Your CSS must be valid according to the current CSS standard. The criterion is the [W3C CSS Validator](https://jigsaw.w3.org/css-validator/).
- Logical properties like `margin-inline` or `padding-block` (see lecture) save you from writing the left/right or top/bottom values separately.
- The DevTools of all major browsers have a mode that simulates mobile devices:
  - Chrome/Edge/Opera: The second icon in the top left of the DevTools toggles the "Device toolbar" (<kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>M</kbd>).
  - Firefox: The "Responsive Design Mode" icon in the top right of the Web Developer Tools toggles it (<kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>M</kbd>).
  - Safari: Activate "Show features for web developers" in the "Advanced" settings. Then the "Develop" menu contains "Enter Responsive Design Mode".
- The DevTools also show the box model of the selected element and mark flex containers with a "flex" badge, which helps you understand your layout.
- Use [MDN](https://developer.mozilla.org/en-US/) as a reference for HTML elements, attributes, and CSS.
- Commit your progress at the end of the session and push it to GitHub.
- If you have questions or problems with the assignment, open an issue in your repository.
