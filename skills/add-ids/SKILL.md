---
name: add-ids
description: Add unique, stable IDs to rendered HTML elements in an HTML page or its source templates, including static pages and WordPress output. Use for page edits and requests for IDs or exact correction locations.
---

# Add IDs to an HTML page

Add an id attribute to every opening HTML element rendered as page content, including containers, headings, paragraphs, lists, forms, controls, links, images, and other elements. IDs provide stable location anchors for corrections, reviews, and development tools; they are not styling hooks.

This is a mandatory project rule when this skill is active. Apply it to every changed part of the selected page, even when the request does not mention IDs.

## Input

Use a folder path as the primary argument. Default it to the folder the user points to in the request or selects as the working folder. Do not silently default to the whole repository. A direct .html or .htm page path is also accepted.

Examples:

    add-ids --folder pages
    add-ids --folder templates

Confirm the folder exists. Find the HTML pages and relevant templates in that folder. If the user named a page, work on that page. If the folder contains one clear page, use it. If several pages are plausible, ask which page to use unless the user explicitly requested all of them.

## Scope and rules

- Inspect the selected page and the source templates or includes that render its HTML. Follow only the parts needed to identify the page's rendered markup.
- Work with static HTML files and relevant HTML markup in page templates, including PHP, server-rendered views, and other template formats used by the project.
- Cover every rendered content element, including (but not limited to), div, section, article, aside, main, header, footer, nav, p, span, h1 through h6, ul, ol, li, dl, dt, dd, table, thead, tbody, tr, th, td, form, fieldset, label, input, select, option, textarea, button, a, img, figure, figcaption, details, summary, pre, code, blockquote, time, progress, small, strong, em, svg, and any other content element.
- Skip only markup that cannot carry a useful page-content ID:
  - the doctype, HTML comments, and closing tags;
  - document metadata and non-content tags such as html, head, meta, link, base, title, script, and style.
  For any other rendered element, add an ID.
- Add IDs only to the selected page's HTML markup. Do not change tags inside JavaScript strings used as data, CSS, documentation examples, or unrelated pages and assets. Inline SVG elements may take IDs; use lowercase, hyphenated values and check for collisions with existing SVG defs IDs.
- Preserve every existing ID. Add an ID only when the opening tag has none. If existing IDs already collide in the rendered page, report the collision rather than silently changing an existing ID.
- Keep labels and controls connected. Preserve existing for and id relationships. When a label has a for reference and its control has no ID, use the referenced value as the control's new ID if available; otherwise follow the surrounding markup's convention. Give the label its own ID too, without changing the existing relationship.
- Use descriptive, valid IDs based on the page or template path and a per-file sequence, for example contact-form-email or account-notice-row-3. Use lowercase letters, digits, and hyphens only.
- In markup repeated by loops or includes, make generated IDs unique each time the markup appears in one rendered page. Use the project's existing unique-ID helper or a counter scoped to that rendered page. In WordPress PHP, use wp_unique_id() with a sanitized, file-specific prefix when supported by the plugin's declared WordPress minimum; escape the generated value with esc_attr(). Do not raise a platform requirement just to add IDs.
- A repeated row may share a descriptive prefix; let a counter distinguish each instance rather than hard-coding an index.
- Keep markup and template formatting consistent with the surrounding source.
- Keep IDs stable between edits where the element still has the same purpose. Changing an ID can break links, scripts, tests, accessibility references, and correction notes.

## Finish

Rescan the selected page's source and relevant includes. Confirm that each rendered content element has an ID, that IDs are unique in the rendered page, and that existing IDs and label/control relationships remain intact. Review the diff and run git diff --check. Follow the target project's validation instructions when they apply.

