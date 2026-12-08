# Practical Session 6 – Portfolio Website: Web Accessibility

WEF1UE/WEF1PR Web Fundamentals | Nov 24, 2026 | Wolfgang Hochleitner | Submission

Get to know web accessibility by evaluating your own portfolio website against WCAG 2.2 with the WCAG-EM methodology. Find out whether your website meets level A of the guidelines or whether you need to make changes.

This is not just an academic exercise: since June 28, 2025, the European Accessibility Act requires many digital products and services in the EU, such as online shops and banking, to be accessible. In Austria, it is implemented by the Barrierefreiheitsgesetz (BaFG). The technical basis for this is WCAG.

## Accessibility – WCAG 2.2 Level A with WCAG-EM

Check whether your website, as it stands after practical session 5, meets level A of the [Web Content Accessibility Guidelines 2.2 (WCAG 2.2)](https://www.w3.org/TR/WCAG22/). Work through the WCAG-EM Report Tool provided by the W3C and the Quick Reference.

### Preparing the Report

1. Open the [WCAG-EM Report Tool](https://www.w3.org/WAI/eval/report-tool/) and read the overview on its start page.
2. Go to `1. Define scope` and enter the basic data for the evaluation:
   1. **Product name:** The name of your website.
   2. **Product scope:** Which parts of the website you evaluate. Since your website is a single page, state that you evaluate the entire page.
   3. **WCAG version:** WCAG 2.2.
   4. **Conformance target:** Level A.
   5. **Accessibility support baseline:** The browser (with version) you test with. If you try a screen reader, add it here as well.
   6. **Additional evaluation requirements:** Optional criteria, if any. You can leave this empty.
3. Continue with `2. Explore digital product` and enter the details of your website. Since it's your own website, you hardly need to explore it.
   1. **Technologies relied upon:** Select the technologies you use: HTML and CSS in any case, SVG if you use SVG graphics, and JavaScript if your page includes it.
   2. **Optional exploration notes – Essential functionality of the digital product:** Notes on what the page does (e.g., "portfolio and personal information" or "filling out a contact form").
   3. **Optional exploration notes – Variety of sample types:** The types of pages to evaluate. Since there is only one page, leave it empty or write something like "portfolio page".
4. Continue with `3. Select sample set` and add the pages you evaluate. With only one page, this is quick.
   1. **Structured sample set:** Click `Add sample` and add your main file (`index.html`). Enter the file name as **Short name** and, since you don't have a public URL, a description (e.g., "main page") under **Address (URL) or description**.
   2. **Randomly selected sample set:** Normally, you would select further pages at random *in addition to* the structured sample (10% of it). Since your website consists of only one page, leave it empty.
5. Continue with `4. Evaluate sample set` and carry out the actual evaluation (see the next section). Enter the results in the report tool. If you don't select anything under "Add results for samples", your results apply to the entire sample set, which is the same here.

### Evaluating the Website

1. Start with success criterion *1.1.1 Non-text Content*. Click `Show full description` to read what the criterion means. The links `Understanding` and `How to meet` lead to further information and practical tips for meeting it. Tip: in the *How to Meet WCAG 2.2* quick reference, use the filter to select level A and only HTML and CSS as technologies. The "Sufficient Techniques" are usually enough.
2. Assess whether your website meets this criterion, i.e., whether all your images have a text alternative. If they do, select `Passed` under "Outcome" and add a comment under "Observations". If not, select `Failed` and note where the problems are.
3. Continue with success criterion 1.2.1. If, for example, your page contains neither audio nor video, select `Not present` and add a short comment.
4. Evaluate the remaining criteria.
5. Continue with `5. Report findings` and enter the remaining data:
   1. **Evaluation commissioner:** The person who commissioned the evaluation, either you or your instructor.
   2. **Evaluator:** Your name.
   3. **Executive summary:** A short summary of the evaluation.
6. Open `View report` and look at the results of your evaluation. Download the report with `Download report (HTML)` and `Download report (JSON)` and put both files into a subfolder `report` in your repository (keep the file names the tool suggests). Commit and push them. The JSON file is your saved state: with `Open report`, you can load it again later, e.g., to make changes.

You decide how detailed your report is. The main purpose is to apply WCAG in practice and to engage with it, not to write a perfect report. It's also not important that every criterion is `Passed`. Evaluate honestly to get an overview of how accessible your website is and ideas for useful improvements. However, no criterion may remain `Not checked`.

## Accessibility Tools

Tools can support you, but be aware that automated tools find only part of the problems. Many criteria can't be checked automatically at all (e.g., whether a text alternative actually describes the image). Some tools only check certain aspects or don't follow WCAG 2 strictly but show general problems. Use them as a supplement to your own evaluation, not as a replacement.

Recommended minimum: run **Lighthouse** and **one browser extension** (WAVE or axe DevTools), and **use your page with the keyboard only and with a screen reader** for a few minutes.

### Built into the Browser and Operating System

- **[Lighthouse](https://developer.chrome.com/docs/lighthouse/)** (Chrome/Edge): <kbd>F12</kbd> → tab "Lighthouse" → category "Accessibility". Gives you a score and a list of automatically detectable problems.
- **Accessibility tree** (Chrome/Edge: Elements → Accessibility; Firefox: tab "Accessibility"): shows how assistive technologies such as screen readers see your page, with the role and accessible name of each element.
- **Firefox Accessibility Inspector**: checks contrast, keyboard access, and text labels, shows the tab order ("Show Tabbing Order"), and simulates color vision deficiencies.
- **Keyboard**: Navigate through your page with <kbd>Tab</kbd>, <kbd>Shift</kbd>+<kbd>Tab</kbd>, and <kbd>Enter</kbd>. Can you reach every link and form field, and do you always see where the focus is?
- **Screen reader**: Windows comes with Narrator (<kbd>Win</kbd>+<kbd>Ctrl</kbd>+<kbd>Enter</kbd>), macOS with VoiceOver (<kbd>Cmd</kbd>+<kbd>F5</kbd>). Listen to how your page is read out. [NVDA](https://www.nvaccess.org/) is a free alternative for Windows.
- **AI assistance in Chrome DevTools** (optional): You can ask Gemini questions about selected elements, e.g., why something is a problem. For accessibility questions, it runs a Lighthouse audit itself. It requires a Google account, you must be at least 18, and the DevTools language must be English. Use it to understand problems, not to fix them for you, and document it in your README under "AI Usage".

### Browser Extensions

Browser extensions give more detailed results and are installed with one click. For them to work, open your page via a web server, e.g., from PhpStorm on `localhost` (with the browser buttons in the top right of the editor). The following extensions are free:

- **[WAVE](https://wave.webaim.org/extension/)** (Chrome, Edge, Firefox): marks problems directly on the page with icons. Easy to understand.
- **axe DevTools** ([Chrome](https://chromewebstore.google.com/detail/axe-devtools-web-accessib/lhdoppojpmngadmnindnejefpokejbdd), [Edge](https://microsoftedge.microsoft.com/addons/detail/axe-devtools-web-access/kcenlimkmjjkdfcaleembgmldmnnlfkn), [Firefox](https://addons.mozilla.org/en-US/firefox/addon/axe-devtools/)): automated check in its own DevTools tab. The free version is enough.
- **[Accessibility Insights for Web](https://accessibilityinsights.io/)** (Chrome, Edge): "FastPass" for the most common problems and a visualization of the tab stops.
- **[IBM Equal Access Accessibility Checker](https://www.ibm.com/able/toolkit/tools/)** (Chrome, Edge, Firefox): open source, checks against WCAG 2.2.

### Online Tools

- **[WebAIM Contrast Checker](https://webaim.org/resources/contrastchecker/)**: checks whether two colors have enough contrast.

## Accessibility Improvements

Now make the changes to your website that the evaluation and the tools showed to be necessary. Typical changes are:

- WAI-ARIA attributes on generic elements like `<div>` that should have a meaning (e.g., tabs). Prefer a suitable HTML element if one exists.
- Better text descriptions, e.g., for links, buttons, or in `alt` attributes.
- A skip link at the beginning of the page that jumps to the main content and skips the navigation. It is visually hidden until it receives the keyboard focus.
- Adjusted colors and contrasts.
- Links within text that don't stand out by color alone (e.g., underlined).
- Clearly visible focus styles for links, buttons, and form controls with `:focus-visible`, so keyboard users always see where they are.
- Animations that stop after at most five seconds or can be paused, and no animations at all for users who prefer reduced motion (`@media (prefers-reduced-motion: reduce)`).
- Required form fields that are marked in their label (e.g., "First name (required)"), not only with the `required` attribute.
- No `title` attributes that only repeat the label or alt text. They only appear on mouse hover and aren't read reliably by screen readers.

Make changes that make sense for your page. There is no universal recipe.

## Implementation and Submission

The state of your website after practical session 6 is your submission. The page should largely match your final Figma prototype, but it's okay if not everything is implemented exactly the same way.

The following points are relevant for the submission and are assessed:

- A complete and correct HTML structure with the appropriate HTML elements as in [practical session 2](README-pr02.md). The structure should match the prototype semantically. The [HTML validator](https://validator.w3.org/) must not show any errors, and you should avoid warnings as well.
- Correct styling of the content with CSS (fonts, colors, spacing, backgrounds, etc.) as in [practical session 3](README-pr03.md) and [practical session 4](README-pr04.md). The [CSS validator](https://jigsaw.w3.org/css-validator/) must not show any errors (in any of your CSS files), and you should avoid warnings as well.
- A responsive version (at least one breakpoint), so there is a version for wider and narrower viewports ([practical session 4](README-pr04.md)).
- Correct use of the CSS Grid Layout or Bootstrap and the CSS Flexible Box Layout to arrange the content according to the prototype ([practical sessions 4](README-pr04.md) and [5](README-pr05.md)). This means: the CSS Grid Layout or Bootstrap is used in at least one place, and Flexbox is used at least once to arrange elements. Floats are not used for layout.
- A completed accessibility report with WCAG-EM (the report files are in the subfolder `report`), and changes to your portfolio website based on the evaluation. The report may still contain `Failed` criteria, and you don't have to fix every problem you found. Fix as many as you reasonably can, though, starting with the simple ones.
- At least five meaningful commits, at least one per practical session, and every use of AI tools documented under "AI Usage" in the `README.md`.

The content of your GitHub repository at the deadline (see Moodle and Classroom 50) is assessed. The submission is worth 20 points. At the start of practical session 7, there is a short quiz on it.

## Tips and Guidelines

- Use more than one accessibility tool to find problems on your website. None of them is perfect, so see them as a supplement to your manual evaluation.
- Remember to push before the deadline, so your commits (i.e., the latest version) are uploaded to GitHub.
- If you have questions or problems with the assignment, open an issue in your repository.
