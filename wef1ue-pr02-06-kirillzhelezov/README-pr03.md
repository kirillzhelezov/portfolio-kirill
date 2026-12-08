# Practical Session 3 – Portfolio Website: First CSS Styles

WEF1UE/WEF1PR Web Fundamentals | Nov 3, 2026 | Wolfgang Hochleitner | Code-along

Now that you know how to include Cascading Style Sheets and how they work, you can apply the first styles to your page. This mainly concerns fonts and backgrounds, but also the alignment of text. Sizes and spacing follow in practical session 4, so the elements of your page still have the sizes the browser gives them.

Think about how to organize your stylesheets right from the start, so you don't end up with spaghetti code in a single file.

## Organizing Stylesheets

To manage the styles of your website more easily, create one main stylesheet that includes several smaller stylesheets with `@import`.

First, create a main stylesheet in a subfolder `css` (common names are `main.css`, `styles.css`, etc.). Then think about how to split the styling of your page into logical parts. A proven split uses four stylesheets:

- `base.css` for the basic HTML elements (`body`, headings, paragraphs, links, lists, etc.).
- `theme.css` for colors, backgrounds, and everything else that defines your branding.
- `components.css` for individual areas and building blocks of your page (header, navigation, portfolio, footer, etc.).
- `utilities.css` for small helper classes that you can add wherever you need them (e.g., `.text-center` or `.rounded`).

This is only a suggestion; you can organize your files differently.

Write the rules that style your page into these files. Include them in your main stylesheet with `@import` rules (e.g., `@import "base.css";`), and load the main stylesheet in your HTML document with a `<link>` element. If you add or remove a stylesheet later, you don't have to change the HTML document. You only change the main CSS file.

### Cascade Layers

Assign your stylesheets to cascade layers. Layers put them in a fixed order: a rule in a later layer always overrides a rule in an earlier layer, no matter how specific the selectors are. This way, your stylesheets don't fight each other with specificity.

Declare the order of your layers with an `@layer` statement at the beginning of your main stylesheet, before the `@import` rules. Then assign each stylesheet to its layer with `layer()`:

```css
@layer base, theme, components, utilities;

@import url("base.css") layer(base);
@import url("theme.css") layer(theme);
@import url("components.css") layer(components);
@import url("utilities.css") layer(utilities);
```

Here, `theme` overrides `base`, `components` overrides `theme`, and `utilities` overrides everything else. The layers don't have to be named like your stylesheets, but it makes it easier to keep track. A stylesheet that only contains `@font-face` rules (see below) doesn't need a layer.

## Applying Styles

Now style the content of your HTML structure from practical session 2, so it matches the current state of your design prototype as closely as possible. You apply the styles at different levels:

### For the Entire Document

Styles on the `<body>` element apply to the entire page. You can override them for individual elements later.

- **Font**: Choose a default font for the entire page, usually the one from your design prototype. It is used for the body text; for the headings, you can choose a separate font later. You have the following options:
  - **Web font from [Google Fonts](https://fonts.google.com/), self-hosted (recommended)**: Most fonts in Figma come from Google Fonts. Instead of including the stylesheet hosted by Google, put the font files into your own repository. Then the font also works offline, and the browsers of your visitors don't connect to Google's servers, which is a data protection issue in the EU. The [google-webfonts-helper](https://gwfh.mranftl.com/fonts) makes this quick:
    1. Search for your font and select the styles you need (e.g., `regular`, `italic`, `700`). Styles you don't download are faked by the browser (synthetic bold or italic).
    2. Set the folder prefix to the path of your font folder *as seen from your CSS file*, e.g., `../fonts/`, and copy the generated `@font-face` rules into your stylesheet.
    3. Download the files (WOFF2 is enough) and extract them into the folder `fonts` in your repository.
    4. Use the font in your CSS rules and always add a generic font family as a fallback, e.g., `font-family: "Roboto", sans-serif;`.
    5. If the font doesn't show up, check the Network tab of the DevTools: a wrong path in `url()` shows up as a 404 error.
  - **Web font from Google Fonts, hosted by Google**: Include the stylesheet that Google Fonts provides with `@import` or a `<link>` element. This is quicker to set up, but your page needs an internet connection to show the font, and every visitor's browser connects to Google. It's not wrong for this exercise, but self-hosting is the better practice.
  - Fonts from Adobe Fonts or commercial fonts may only be used under their license terms (Adobe Fonts can't be self-hosted, for example). For your portfolio, pick a similar font from Google Fonts or use a font stack.
  - **Font stack (alternative)**: Font stacks are proven lists of fonts that only use the fonts installed on the operating system. A base font is followed by similar-looking alternatives, so the stack works on every operating system. Sites like [Modern Font Stacks](https://modernfontstacks.com/) offer ready-made stacks that you can copy. Font stacks load faster than web fonts, since there is nothing to download. However, you are limited in your choice of fonts: the font from your design is probably not available, and your page looks slightly different on Windows and macOS, because their preinstalled fonts differ.
- **Font size and color**: Choose the default font size and colors according to your design prototype or wireframe. This mainly affects the body text in paragraphs, but also the headings, since their sizes are relative (`em`) to these values. The default size is `16px`, which is inherited from the `<html>` element. Use `rem` units for your sizes: `1rem` equals the font size of the `<html>` element, so by default `1rem` = `16px`, `2rem` = `32px`, etc.
- **Background**: Set a background color for your page, or alternatively a background image. Note: as soon as you color the individual sections, they cover this background. With the widths and spacing from the next session, it becomes visible again.

### For Individual Elements

Now define styles for individual elements that override the default styles. You can use any kind of selector (type selectors, class selectors, ID selectors, attribute selectors, combinators, etc.).

- **Headings**: Adjust the size, color, font, etc. of your headings to match your design prototype. Remember that the logical structure is what matters in HTML; with CSS, you can change almost everything about how it looks.
- **Sections**: Visually separate the sections of your single-page website with alternating backgrounds, either images or colors. You can select the `<section>` elements by their IDs or with pseudo-classes (e.g., to quickly style every second section differently).
- **Navigation**: Prepare your navigation for its final look. Today, this concerns the list style: e.g., remove the bullet points if your design doesn't need them. You arrange the navigation in the next session.
- **Links**: Style the states of your links with the four pseudo-classes `:link`, `:visited`, `:hover`, and `:active`. Find out which state each pseudo-class covers and define styles for all four. Note: for all of them to work, they must appear in this order in the stylesheet. The mnemonic is "**L**o**V**e, **HA**te".
- **CSS transitions and transforms**: For interactive elements like links, you may want smoother state changes, possibly combined with transforms (e.g., scaling). If you want to add this, take a look at how [transitions](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_transitions/Using_CSS_transitions) and [transforms](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_transforms/Using_CSS_transforms) work.

## Tips and Guidelines

- Adapt your HTML markup from last time if it makes styling with CSS necessary or easier. This concerns grouping elements such as `<div>` and, of course, attributes like `class` or `id`.
- Your HTML markup must still be valid according to the current HTML standard. The only criterion is the [W3C Markup Validator](https://validator.w3.org/). Validate your page regularly and fix any errors.
- Your CSS must be valid according to the current CSS standard. The criterion is the [W3C CSS Validator](https://jigsaw.w3.org/css-validator/).
- Use [MDN](https://developer.mozilla.org/en-US/) as a reference for HTML elements, attributes, and CSS.
- Commit your progress at the end of the session and push it to GitHub.
- If you have questions or problems with the assignment, open an issue in your repository.
