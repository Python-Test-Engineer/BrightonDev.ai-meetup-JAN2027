# Page storyboard — <TITLE>

<!--
PAGE STORYBOARD TEMPLATE — MODE `info`
======================================
Use this template when the brief is an `info` page: a scrollable reading page
in the `info.html` style and layout, not a timed slide.

Copy this file to `index-NN-<slug>.md` (or `index/<slug>.md` when the page
lives beside the slides), then replace every `<…>` placeholder and delete
nothing else.

The matching HTML starter is `starter-info.html`. The layout rules are in
`SKILL.md` → *Mode `info`* and `slide-deck-pattern.md` § 9. The page may scroll:
the one-viewport and fit-to-scale rules in this skill belong to `landing`, not
to `info`.

A good info page is read, not played, and it teaches a newcomer the idea:
- One idea per section. Sections are numbered `01`, `02`, `03` and carry a
  heading and a one-sentence sub-line.
- Cards hold a name, one short paragraph and two or three tags. Four cards per
  section is the sweet spot; six is the maximum.
- The hero carries the page title, the lede and one distinctive note card.
- The closing band is the action or takeaway, with a numbered handover list.
- The page opens from the deck's pages menu and from `?page=<slug>`; it never
  auto-advances and posts no `sb-slide-done`.
- Explain rather than document: no code, identifiers, file paths, payloads,
  schema, commands or config keys. Use plain words, an everyday comparison and
  one concrete example, and define any unavoidable term on first use. More
  explanatory detail is better than less, but every card must add an idea.
-->

## 1. Meta

<!-- Required. The builder reads `Mode` first. -->

| Field | Value |
|---|---|
| Mode | `info` (scrollable reading page) |
| Output file | `index/<slug>.html` |
| Page label (pages menu) | `<INFO>` |
| Browser title (`<title>`) | `<Second Brain — INFO · one-line title>` |
| Kicker | `<Second Brain · Info>` |
| Audience | `<a smart student with no prior knowledge of this subject>` |
| Learning goal | `<what the student should be able to explain after reading>` |
| On-screen title (`h1`) | `<one sentence, max ~8 words>` |
| Lede (desktop and phone) | `<one or two sentences setting up the page>` |
| Hero note | `<the single premise sentence in the yellow note>` |
| Section count | `<3>` |
| Closing band | `<the takeaway and handover list>` |
| Style guide | `skills/anth-mother-html-style/SKILL.md` |
| Animation tech | `CSS + JS` reveal on scroll — no external libraries |
| Done signal | None — the page is static and idempotent on reload |
| Deck wiring | pages menu `<INFO>` and `?page=<slug>` open this file; `HOME` returns to the movie |
| Storyboard for | `<what this page explains>` |

> `Mode` values: `landing` = timed animated slide (`template-landing.md`);
> `info` = the `info.html` reading-page layout (this template). Do not mix
> them: an info page has no deck bar, no track, no auto-advance and no done
> signal.

## 2. Story

<!-- One paragraph. The single idea, who it is for, the takeaway. -->

<Single idea in one paragraph. State the takeaway in the last sentence.>

## 3. Sections

<!--
Repeat one block per section, in page order. Three is the default; use four
only when the last one is genuinely a different audience or step.
Colour is a card modifier: `sky`, `paper`, `mint`, `peach` or `melon`.
-->

### Section NN — <heading>

| Field | Value |
|---|---|
| Section id | `<slug>` (used as `id="<slug>"` and the jump link `#<slug>`) |
| Number | `NN` |
| Heading | `<3–5 words>` |
| Sub-line | `<one sentence: what this section covers>` |
| Jump label | `<Short label>` (top-right pill; keep it under ~14 characters) |
| Cards | `<4>` |

**Cards** (in order):

1. `<Card name>` — `<one or two sentences>` — tags `<Tag A>`, `<Tag B>` — `<sky>`
2. `<Card name>` — `<one or two sentences>` — tags `<Tag A>`, `<Tag B>` — `<paper>`
3. `<Card name>` — `<one or two sentences>` — tags `<Tag A>`, `<Tag B>` — `<mint>`
4. `<Card name>` — `<one or two sentences>` — tags `<Tag A>`, `<Tag B>` — `<peach>`

**Visuals:** `<three- or four-across card grid; each card has a heading, a
body line and a tag row; optional hairline diagram or icon>`

**Evidence:** `<numbers, labels, quotes that must appear verbatim>`

## 4. Page copy

<!-- Every plain sentence in page order, so copy can be reviewed without HTML.
     The hero note and section sub-lines may repeat a sentence from here. -->

1. `<kicker>`
2. `<h1>`
3. `<lede>`
4. `<hero note>`
5. `<section 01 heading> — <section 01 sub-line>`
6. `<section 02 heading> — <section 02 sub-line>`
7. `<section 03 heading> — <section 03 sub-line>`
8. `<closing heading> — <closing body>`

## 5. Closing band

<!-- The page's last card row: a takeaway on the left, numbered steps on the right. -->

- **Heading (verbatim):** `<the one sentence the reader leaves with>`
- **Supporting line:** `<one sentence under the heading>`
- **Steps (in order):**
  1. `<step one>`
  2. `<step two>`
  3. `<step three>`
  4. `<step four>`
  5. `<step five>`
- **Foot:** `Second Brain · <Label>` + “← Back to the movie” to `../index.html`

## 6. Visual direction

| Token | Use |
|---|---|
| Paper / surface | `<body background, grid and soft glows>` |
| Ink | `<headline, outline and border colour>` |
| Terra | `<section numbers, jump accents, closing list numbers>` |
| Pastel A/B/C | `<card fills: sky, peach, mint, melon>` |
| Type | `<display h1, eli5 body, mono kicker, numbers and tags>` |
| Motion | `<section head, cards and closing band reveal once on scroll>` |

**Must not:** put the deck chrome (chapter menu, playback controls, track) on
the page, auto-advance, add a bottom caption, add a final tag shot, or hide
content behind an entrance animation that never fires without JS.

## 7. Build contract

<!--
For `skills/make-slides`. These are the fixed HTML shapes each field maps to;
the snippets live in `slide-deck-pattern.md` § 9.
-->

| Storyboard field | HTML / JS shape |
|---|---|
| Meta → page shell | `<main class="info" id="<slug>">` with `info-top`, `hero`, sections, `closing`, `info-foot` |
| Meta → back link | `.back-link` to `../index.html` with `target="_top"` |
| Meta → jump links | `.info-jumps` → `.jump-link` per section, `href="#<slug>"` |
| § 1 hero | `.hero` grid: `#hero-copy` (`kicker`, `h1`, `lede`) + `#hero-note` |
| § 3 section | `.section` > `.section-head` (num, `h2`, `.section-sub`) + `.cards` |
| § 3 card | `.card.card--<colour>` with `h3`, `p`, `.tags` > `.tag` |
| § 3 reveal | `.reveal` on heads, cards and the closing band; observer adds `.is-on` once |
| § 5 closing | `.closing` grid: copy + `.hand-on` numbered `ol` |
| § 5 foot | `.info-foot` with brand and back link |
| Back to top | `.to-top` button, shown after 320 px of scroll |
| Reduced motion | every `.reveal` starts visible; no observer delays |
| Print | hide `to-top` and glows, drop shadows, show every `.reveal` |
| Deck wiring | `PAGES` map entry, menu button, `showPage(name)`, `?page=<slug>` |
| Reset | none — the page is static and idempotent on reload |

## 8. Acceptance checklist

<!-- Tick when true. If any is false, the page is not done. -->

- [ ] `Mode` is `info`; there is no done signal and no auto-advance.
- [ ] The page teaches its idea to a newcomer in plain language.
- [ ] No code, identifiers, file paths, payloads, schema, commands or config
      keys appear; jargon is defined on first use.
- [ ] The page opens from the deck's pages menu and from `?page=<slug>`.
- [ ] Hero, every section head, every card and the closing band render.
- [ ] Cards reveal once on scroll and are fully visible with JS disabled.
- [ ] Every `p`, `div`, `article`, `section`, `ol`/`ul` and `li` has a unique `id`.
- [ ] Jump links land on their section with the fixed top bar clear of the heading.
- [ ] The page fits a 360 px phone without horizontal scroll.
- [ ] `prefers-reduced-motion: reduce` shows all content immediately.
- [ ] Print drops the back-to-top button and shows all revealed content.
- [ ] Style tokens come from the named style guide.

---

## Appendix — worked example

<!-- Copy the shape, not the content. -->

```markdown
# Page storyboard — Built for a life, not a quarter

## 1. Meta
| Mode | `info` |
| Output file | `index/info.html` |
| Page label | INFO |
| Browser title | Second Brain — INFO · A brain that can be handed on |
| Kicker | Second Brain · Info |
| On-screen title | Built for a life, not a quarter. |
| Lede | A reviewed, searchable record of what one person knows… |
| Hero note | Answers are only useful if you can find them, trust them, and hand them on. |
| Section count | 3 |
| Closing band | Self-contained, owned totally by you. |
| Animation tech | CSS + JS reveal on scroll |
| Done signal | None |
| Deck wiring | pages menu INFO and ?page=info |
| Storyboard for | Who a Second Brain is for |

## 2. Story
A Second Brain is kept, not emptied at the end of a project. Show three
audiences — individual, family, generations — then hand the archive on.

## 3. Sections

### Section 01 — For an individual
| Section id | `individual` |
| Number | 01 |
| Heading | For an individual |
| Sub-line | A working memory for one person. |
| Jump label | Individual |
| Cards | 4 |

1. Personal research vault — Sources you return to for years. — tags Research, Search — sky
2. Craft & career record — Decisions and the reasoning behind them. — tags Work, Decisions — paper
3. Learning companion — Books and courses connected by subject. — tags Study, Chat — mint
4. A log of how you think — Reviewed links record why ideas connect. — tags Provenance, Writing — peach

## 4. Page copy
1. Second Brain · Info
2. Built for a life, not a quarter.
3. A reviewed, searchable record of what one person knows…
4. Answers are only useful if you can find them, trust them, and hand them on.
5. For an individual — A working memory for one person.
6. For a family — The knowledge a household runs on.
7. Across generations — Knowledge that survives the software.
8. Self-contained, owned totally by you. — Keep the domain, the site and the knowledge.

## 5. Closing band
- Heading: Self-contained, owned totally by you.
- Supporting line: Keep the domain, the site and the knowledge.
- Steps: pick a domain; install the plugin; start posting; chat and rate; hand it on.

## 6. Visual direction
Paper `#f0eee6`, ink `#1f1e1d`, terra `#d97757`, pastels sky/peach/mint/melon.
Must not: deck chrome, auto-advance, caption, or hidden content without JS.
```
