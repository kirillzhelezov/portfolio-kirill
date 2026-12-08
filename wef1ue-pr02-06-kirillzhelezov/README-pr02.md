# Practical Session 2 – Portfolio Website: HTML Structure

WEF1UE/WEF1PR Web Fundamentals | Oct 30, 2026 | Wolfgang Hochleitner | Code-along

It's time to turn the design prototype you started in [Figma](https://www.figma.com/) in WED1IL/WED1IC Web Design into a website with HTML and CSS. In this session, you first create a logical structure with the appropriate sectioning elements. The Figma prototype doesn't have to be finished for this, the wireframes are enough. With your current knowledge, you couldn't rebuild the prototype exactly anyway. It's a step-by-step process, and at the end there is an implementation that is as close as possible to the prototype as it stands by then. It doesn't have to be identical: some things may not be possible, and that's okay.

## HTML Structure

First, define the structure (the basic HTML document) of your website.

Create a new HTML file and name it `index.html`. Your editor or IDE (e.g., PhpStorm) should already create the basic structure for you. If it doesn't, add it yourself and make sure the following parts are included:

- A complete and correct DOCTYPE declaration.
- An `<html>` element with a `lang` attribute set to the language of your website.
- A `<head>` element with a `<meta>` element for the character encoding (UTF-8) and a `<title>` element.
- A `<body>` element.

Now use your Figma prototype to create a rough outline with the appropriate HTML elements. It should contain the following:

- A **header** (`<header>`), e.g., the entire hero section of your page or only part of it (such as the heading and logo).
- The **main area** (`<main>`), which contains the main content of the page.
- The main area divided into **sections** (e.g., About Me, Portfolio, Contact) with `<section>` elements. Give each section an `id` attribute (e.g., `<section id="contact">`), so the navigation can link to it.
- The **navigation** (`<nav>`), which links to the sections of the page. The navigation can be inside the header or outside of it, i.e., a sibling of `<header>` and `<main>`. Build the navigation itself as a **list** (`<ul>`/`<ol>`). Each link points to the `id` of a section with a `#` in front of it, e.g., `<a href="#contact">Contact</a>`.
- A **footer** (`<footer>`) for closing information such as copyright, contact details (with `<address>`), social media links, or similar.

## HTML Content

Continue by adding further content according to your prototype or wireframe. You don't know enough CSS yet to position elements precisely, so for now it's most important to place them in the correct area. You arrange them in the following sessions.

- **Text structure**: Create headings for the individual areas (`<h1>` to `<h6>`, as needed). `<h1>` should contain the title of your page, and the headings of the sections are `<h2>` elements. If your title has a subtitle or tagline, group both with `<hgroup>`: the title goes into the `<h1>`, the tagline into a `<p>`.
- **Body text**: Add the body text of each section in paragraphs (`<p>`). For now, it can be placeholder text (Lorem Ipsum).
- **Text-level semantics**: Where needed, mark up text within paragraphs with elements like `<em>` or `<strong>`.
- **Images**: Add all images (logo, portfolio work, icons, etc.) with `<img>` elements. Use raster graphics (WebP or AVIF, or also PNG and JPEG) or vector graphics (SVG) as needed. This does *not* apply to background images, which you add with CSS in [practical session 3](README-pr03.md). You can use placeholder images, e.g., from [Placehold](https://placehold.co/) or similar services. If an image has a caption (e.g., the title of a portfolio project), put both into a `<figure>` with a `<figcaption>`.
- **Links**: Link content with the `<a>` element as needed. This mainly concerns the navigation with internal links, but also any links to external pages.
- **Form**: Create the contact form with the `<form>` element, the appropriate form controls (`<input>`, `<textarea>`, etc.), and buttons (`<button>`). Use the correct input type for each field and always add labels (`<label>`). If needed, group fields with `<fieldset>`. Since we don't have a server, send the form to your email address, as shown in the lecture: `<form action="mailto:your@email.address" method="post" enctype="text/plain">`.
- **Grouping**: Whenever it makes sense (e.g., with later styling in mind), you can group several elements with generic `<div>` elements.

## Tips and Guidelines

- Your HTML markup must be valid according to the current HTML standard. The only criterion is the [W3C Markup Validator](https://validator.w3.org/). Validate your page regularly and fix any errors.
- Use [MDN](https://developer.mozilla.org/en-US/) as a reference for HTML elements and attributes.
- Commit your progress at the end of the session and push it to GitHub.
- If you have questions or problems with the assignment, open an issue in your repository.
