---
name: make-slides
description: Create or update educational HTML slide decks using the shared full-screen, manually tabbed design system. Keep scrollable reading pages separate.
---

# make-slides

Use this skill for educational slide decks. The shared process and visual
design are maintained in
[make-udemy-skill](../../UDEMY/make-udemy-skill/SKILL.md) and
[its tabbed-slide design reference](../../UDEMY/make-udemy-skill/references/tabbed-slide-design.md).

## Create or update a slide deck

1. Read the target repository's AGENTS.md and relevant source material. Follow
   project-specific content, accuracy, file-location, and privacy rules.
2. Choose one learner outcome. Organize a small set of related teaching states
   around that outcome.
3. Use the shared tabbed-slide design reference and copy the reusable
   [HTML starter](../../UDEMY/make-udemy-skill/assets/tabbed-slide-starter/index.html),
   [stylesheet](../../UDEMY/make-udemy-skill/assets/tabbed-slide-starter/styles-01.css),
   and
   [storyboard template](../../UDEMY/make-udemy-skill/assets/tabbed-slide-starter/storyboard.md).
4. Write the storyboard first or alongside the slide. For each tab, keep its
   label, on-screen heading, visual, narration points, and caption consistent.
5. Build and review the slide and its local files. Keep the deliverables
   together and link the deck from its surrounding curriculum or reading
   material.

## Shared slide contract

- Make index.html the slide itself: one full-viewport page, no movie shell or
  iframe.
- Put styles in a sibling stylesheet named styles-0X.css using the lesson
  folder's two-digit prefix. Link with a relative URL; do not use an inline
  style block.
- Use the shared editorial look: cool-gray canvas, navy type, white rounded
  cards, blue and rust accents, simple diagrams, a visible caption band, and
  restrained soft shadows. Adapt the panel composition to the lesson.
- Use manually selected native-button tabs. Selecting one immediately shows
  its complete matching panel and caption; panels can be visited in any order.
- Use an accessible tablist, role=tab buttons, labelled role=tabpanel
  elements, correct aria-selected and roving tabindex, and Arrow Left/Right
  plus Home/End keyboard support.
- Do not autoplay or add playback, transport, timed-wait, end-hold, or
  player-message controls.
- Fit the title, tab row, active panel, caption, and optional footer metadata
  in a desktop viewport. Review at 1280×720 and a shorter desktop size. Respect
  prefers-reduced-motion and visible keyboard focus. Do not spend time on
  phone layouts unless requested.
- Keep the storyboard or narration outline beside the deck. Include the learner
  outcome, exact caption for each tab, narration points, and a small practice
  action when useful.
- Make important meaning available without color, sound, animation, or emoji
  alone.

When extending an existing deck, preserve its working content and integration
unless the request asks for a redesign. Use the shared tabbed model for new
slides and when a user requests this design.

## Product-specific accuracy

For SECOND BRAIN content, read the published user guide and current
implementation before stating how a screen or feature behaves. Use fictional
data and plain language. Explain current product boundaries accurately; do not
turn a plausible model response into a promised result.

For course resources under UDEMY/, also read
[UDEMY/AGENTS.md](../../UDEMY/AGENTS.md) and follow the course-specific
audience, source, privacy, and handoff guidance.

For course-only work, do not change plugin runtime code or rebuild plugin
packages.

## Reading pages

A reading page is separate from the slide deck and may scroll. For a page
linked from an existing plugin deck, use
[references/template-info.md](references/template-info.md),
[references/starter-info.html](references/starter-info.html), and the
reading-page portion of
[references/slide-deck-pattern.md](references/slide-deck-pattern.md). Do not
force reading content into the one-screen tabbed slide.

## OpenRouter Decisions API

When the task explicitly uses typed scoring, classification, or extraction,
read [references/decisions-api.md](references/decisions-api.md). It documents
the API contract; it is independent of slide layout and interaction.

## Handoff

Summarize the slide, stylesheet, storyboard, and supporting files changed.
State which content, captions, keyboard behavior, and viewport sizes you
reviewed, and disclose any review you could not perform.
