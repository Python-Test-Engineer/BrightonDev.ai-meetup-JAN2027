# Slide storyboard: <TITLE>

<!--
SCOPE: Use this timed storyboard only for existing SECOND BRAIN plugin decks when their `AGENTS.md` requires it. All new educational slides use the shared UDEMY tabbed-slide contract.
-->

<!--
DIRECTOR'S STORYBOARD TEMPLATE — MODE `landing`
==============================================
Copy this file to `index-NN-<slug>.md` next to the slide it describes, then
replace every `<…>` placeholder and delete nothing else.

Use this template when the storyboard's `Mode` is `landing`: a timed,
one-viewport animated slide that posts `sb-slide-done`. For a scrollable
reading page, use `template-info.md` and `starter-info.html` instead.

The matching HTML starter is `starter-landing.html`; the movie shell starter is
`starter-movie.html`; the build snippets are in `slide-deck-pattern.md` § 1–§ 8.
Use the 01 SETUP overview as the default layout and style reference: a branded
control bar, warm paper grid, ink outlines, offset shadows, pastel surfaces,
and a scene panel with a visual board beside a plain-language explanation.
Use its visual system, not its product-specific copy.

A storyboard is a film script, not an outline. It must be complete enough that
`skills/make-slides` can build `index-NN.html` from it without asking a single
question. Write in the imperative: what appears, in what order, when it moves,
what the caption says, when the scene ends.

Rules of a good storyboard:
- One slide = one idea. If the story needs two ideas, make two scenes.
- Every scene has a beginning, a beat list and a caption line.
- Times are in milliseconds and are the target duration at normal speed.
  The build runs at half speed (SLOW = 2), so write normal-speed values.
- Name on-screen elements by their role (editor card, five notes, PUBLISH
  button, book) — the builder turns them into ids and classes.
- The final caption is the tag shot. Write it exactly, word for word.
- No prose about "the viewer will feel…" in scene bodies; that belongs in
  § 2 Story. Scenes are directions.
-->

## 1. Meta

<!-- Required. This is what the builder uses for the shell, the top bar and the player. -->

| Field | Value |
|---|---|
| Mode | `landing` (timed animation, one viewport) |
| Output file | `index-NN.html` |
| Slide number | `NN` of `TT` |
| Chapter label (top-bar menu) | `<START>` |
| Audience | `<a smart student with no prior knowledge of this subject>` |
| Learning goal | `<what the student should be able to explain or predict after this slide>` |
| On-screen title (`h1`) | `<one sentence, max ~8 words>` |
| Lede (desktop only, hidden on phone) | `<one sentence>` |
| Transport controls | `Start · Pause · Stop` in the top bar (required — see `slide-deck-pattern.md` § 7.1) |
| Previous slide | `index-<NN-1>.html` |
| Next slide | `index-<NN+1>.html` |
| Style guide | `skills/anth-mother-html-style/SKILL.md` |
| Animation tech | `CSS + JS` (default) \| `SVG` \| `Canvas` — no external libraries |
| Done signal | `postMessage { type: 'sb-slide-done', slide: NN }` when the last hold ends |
| Storyboard for | `<what concept this slide proves>` |

> `Mode` is the switch the builder reads first. `landing` means the rules in
> `SKILL.md` → *Mode `landing`* and `slide-deck-pattern.md` § 1–§ 8 apply:
> fixed viewport, controls on top, timed scenes, fit-to-scale, no scroll.
> `info` means the `info.html` reading-page layout in
> `slide-deck-pattern.md` § 9 applies instead.

## 2. Story

<!-- One paragraph. The single idea, who it is for, and the takeaway. -->
<!-- Example: "A person writes ordinary notes. Publishing gathers them into one
     bound autobiography. Show gathering and binding, not the interface." -->

<Single idea in one paragraph. State the takeaway in the last sentence.>

## 3. Scenes

<!--
Repeat one block per scene. Scenes play in order; each scene gets the full
stage and the previous one fades out before the next one enters.
Keep 4–6 scenes per slide (plus the final tag shot). 2–3 is only right when the
idea genuinely resolves that fast; more explanatory beats is better than fewer,
but every beat must teach something.

A scene explains rather than documents: set up the state, change it, show the
result, and name the lesson. Do not put code, identifiers, file paths, payloads,
schema, commands or config keys on the stage. Use an everyday metaphor and one
concrete worked example, and define any unavoidable term in the caption.
-->

### Scene NN.1 — <name>

| Field | Value |
|---|---|
| Phase / state name | `<type>` (used as `data-phase="<type>"`) |
| Entry | `<what is already on screen when this scene starts>` |
| Exit | `<what is hidden/faded before the next scene>` |
| Target duration | `<ms>` (normal speed) |
| Caption during scene | `<exact caption line>` |

**Beats** (in order):

1. `<Action: element appears / element moves / text types / panel swaps>` — `<element role>` — `<ms>` — `<start, duration or hold>`
2. `<…>`
3. `<…>`

**Visuals:** `<layout: two columns / one poster / diagram / cards>`,
`<elements and their content: e.g. "editor card with title line and story line">`,
`<motion: typewriter, fly-to-button, page flip, SVG path draw, node pop>`.

**Evidence:** `<the few numbers, labels or quotes that must appear, kept
illustrative and non-technical>`.

## 4. Caption script

<!--
The captions are the spoken track. They change with the scenes and are the
last child of the slide, below the animation slot. First line shows at reset,
each scene sets its own, the last line is the tag shot.
-->

1. `<idle / reset line>`
2. `<scene 1 line>`
3. `<scene 2 line>`
4. `<final tag line>` ← tag shot, exact wording

## 5. Final tag shot

<!-- The closing state, held on screen. No modal, no end card. -->

- **Tag line (verbatim):** `<the one sentence the audience leaves with>`
- **Supporting line (optional):** `<one sentence under the tag line>`
- **Hold:** `<ms>` before posting `sb-slide-done`
- **Visual:** `<full-viewport statement / single card / diagram resolving>`

## 6. Visual direction

| Token | Use |
|---|---|
| Paper / surface | `#f0eee6` / `#fbfaf7` unless another style is requested |
| Ink | `#1f1e1d` for headlines, borders and labels |
| Accent | `#d97757` for primary highlights and caption rule |
| Pastel A/B/C | Sky `#e8f4ff`, peach `#fde9d8`, mint `#dff7f2`; use sparingly |
| Diagram | `<SVG viewBox: landscape and portrait>` |
| Typography | `<bold system-sans headline and body; mono for small labels only>` |

**Must not:** `<anything that breaks the deck rules — overflow, scroll, end
modal, caption re-wrap, animated content under the caption>`; `<any code,
identifier, file path, payload, schema, command or unexplained jargon>`.

## 7. Build contract

<!--
For `skills/make-slides`. The storyboard is the source; these are the fixed
HTML shapes each field maps to. Keep them in sync with
skills/make-slides/references/slide-deck-pattern.md.
-->

| Storyboard field | HTML / JS shape |
|---|---|
| Meta → shell | `.deck` + `.slide` + `.slide-inner`, top bar first |
| Meta → top bar | dots, `Slide NN / TT`, prev/next links, **Start**, **Pause**, **Stop**, Movie link |
| Meta → visual shell | warm paper grid, compact branded bar, ink outlines, offset shadows and selective pastel surfaces |
| Transport → controls | Start = `play()`; Pause = pause gate + `setPaused()` on CSS animations, label Resume while frozen; Stop = `runId += 1` + `reset()`, idle (no replay) |
| Scene → phase | `<div class="stage" data-phase="<name>">` |
| Scene → section | one `.panel` per scene in the same grid cell (`grid-area: 1 / 1`); inactive panels are `display: none` |
| Scene → composition | `.panel-head`; `.panel-content` with `.visual-board` and a plain-language `.explain-card`; stack the two on phones |
| Scene → panel swap | add `.is-active` to the next panel and remove it from the previous one in the same tick, then wait ~300 ms |
| Beat → reveal | add `.is-on` to the element (or type into it) |
| Caption script | `CAPTIONS` array + `setCaption()`, `is-new` re-animation |
| Final tag shot | last caption gets `.is-final`, then `notifyDone()` |
| Reset | remove every `.is-on` / `is-active`, clear typed text, restore caption 1 |
| Cancel | `runId` token checked after every `await`; replay never interleaves |
| Fit | `fitToViewport()` on load, width change and height change >64 px |
| Reduced motion | `prefers-reduced-motion` skips typing and collapses durations |
| Timer | every wait through `pace(ms)`, every CSS animation at `SLOW = 2` |

## 8. Acceptance checklist

<!-- Tick when true. If any is false, the slide is not done. -->

- [ ] The slide teaches one idea a newcomer can restate after one viewing.
- [ ] Every scene changes something for a reason; no decoration-only motion.
- [ ] No code, identifiers, file paths, payloads, schema, commands or config
      keys appear on the stage.
- [ ] Jargon is defined on first use and every caption stands on its own.
- [ ] Every claim on screen matches the art: highlighted rows, scores, names and
      counts agree with what the copy asserts.
- [ ] The stage is sized by the active scene; no large empty panel area after a
      scene settles.
- [ ] Reviewed at rest on desktop and an emulated 360 px phone (not a narrow
      desktop window), with no clipped right edge.
- [ ] Slide number, count, prev/next links and player menu label all agree.
- [ ] All beats fit a single viewport on desktop and on a 360 px phone.
- [ ] The caption is the last child of the slide; nothing animates under it.
- [ ] The visual board and explanation card use the default two-part layout on desktop and stack on phones where the storyboard suits it.
- [ ] Captions wrap only when the line is genuinely full (no `ch`, no balance).
- [ ] Start, Pause and Stop are present, work, and Stop holds the first frame.
- [ ] Start restarts cleanly from the first beat.
- [ ] Final tag shot holds; no end modal, no prompt.
- [ ] `prefers-reduced-motion: reduce` skips typing and holds the final state.
- [ ] `index.html` player fades to this slide and receives `sb-slide-done`.
- [ ] The branded bar, paper grid, ink outlines, offset shadows and pastel accents follow the default layout or the requested style guide.

---

## Appendix — worked example

<!-- Copy the shape, not the content. -->

```markdown
# Slide storyboard — Notes become a book

## 1. Meta
| Output file | `index-01.html` |
| Slide number | 1 of 4 |
| Chapter label | START |
| On-screen title | One small note becomes a whole book. |
| Lede | A user writes a note in WordPress, writes a few more, then clicks PUBLISH. |
| Style guide | `skills/anth-mother-html-style/SKILL.md` |
| Animation tech | CSS + JS |
| Done signal | `sb-slide-done`, slide 1 |

## 2. Story
Ordinary notes become one bound life story. A person types a memory, adds five
more, presses PUBLISH, and the notes fly together into a book. Publishing is
gathering, not uploading.

## 3. Scenes

### Scene 1.1 — Write the note
| Phase | `type` |
| Entry | Empty WordPress editor, cursor bottom-right |
| Exit | Editor fades, notes appear |
| Target duration | 3600 ms |
| Caption | A small note in WordPress… |

Beats:
1. Cursor glides to the editor — cursor — 400 ms
2. Title types: "The summer I learned to swim" — title line — 36 ms/char
3. Story types: "The dock was cold…" — story line — 18 ms/char
4. Caption becomes "…then a few more."

Visuals: two columns; editor card left, notes right; typewriter motion.
Evidence: none in this scene.

### Scene 1.2 — Gather the notes
| Phase | `notes` |
| Entry | Editor holds typed text, five notes start hidden |
| Exit | Notes fly to PUBLISH, book cover appears |
| Target duration | 3200 ms |
| Caption | …then a few more. |

Beats:
1. Five note cards appear one at a time — notes — 170 ms apart
2. Cursor moves onto PUBLISH — button — 500 ms
3. Notes fly to the button — notes — 620 ms
4. Book cover rises — book — 900 ms

### Scene 1.3 — Bind the book
| Phase | `book` |
| Entry | Book cover closed |
| Exit | Page flip settles; caption becomes tag line |
| Target duration | 2600 ms |
| Caption | One click, whole life. |

Beats:
1. Cover opens on Chapter One — book — 700 ms
2. Leaf flips to Chapter Two — leaf — 600 ms
3. Sparks pulse around the book — sparks — 900 ms

## 4. Caption script
1. A small note in WordPress…
2. …then a few more.
3. One click, whole life.
4. Every small note is a page of your life.

## 5. Final tag shot
- Tag line: Every small note is a page of your life.
- Supporting line: (none)
- Hold: 3000 ms
- Visual: book open, caption full width

## 6. Visual direction
Paper `#f0eee6`, ink `#1f1e1d`, accent `#d97757`, pastels sky/peach/mint/melon/sun.
Must not: let notes or the book draw behind the caption.

## 7. Build contract — as above
## 8. Acceptance checklist — as above
```
