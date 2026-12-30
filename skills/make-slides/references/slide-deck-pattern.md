# Slide and info page pattern

> Scope: This timed-slide pattern is for existing SECOND BRAIN plugin decks when their `AGENTS.md` requires it. All new educational slides use the shared UDEMY tabbed-slide contract.

The layout rules in `SKILL.md` expressed as a build pattern. It is
dependency-free and covers both deck modes.

| `Mode` | What it builds | Sections | Starter |
|---|---|---|---|
| `landing` | A timed, one-viewport animated slide plus the optional movie player | § 1–§ 8 (and § 8's pages-menu notes) | `starter-landing.html` and `starter-movie.html` |
| `info` | A scrollable reading page in the `info.html` style and layout | § 9 | `starter-info.html` |

Read the storyboard's `Mode` first and use only that mode's sections. The
one-viewport, fit-to-scale, scene-panel and caption rules are `landing` rules;
they must not be applied to an `info` page. Neither mode scrolls sideways.

Visual tokens come from `skills/anth-mother-html-style` (warm paper, ink
outlines, hard offset shadows, pastel accents) unless the user names another
style skill. The [01 SETUP overview](../../../UDEMY/01-setup-overview/index.html)
is the concrete reference for the preferred landing composition and style; reuse
its visual language, not its product-specific tab labels or copy.

## 0. From storyboard to build

The storyboard (`template-landing.md` or `template-info.md`, filled as
`index-NN-<slug>.md` or `index/<slug>.md`) is the source of truth. Read its
`Mode` first, then read it top to bottom before writing code; each field has
one HTML shape. The table below is the `landing` mapping — § 9 maps the
`info` fields:

| Storyboard | Markup / JS |
|---|---|
| § 1 Meta → output file, slide N of T, chapter label | file name, `.deck-count`, player `CHAPTERS` entry |
| § 1 Meta → prev/next, movie | `.deck-nav` links and the player menu |
| § 1 Meta → done signal | `notifyDone()` posts `{ type: 'sb-slide-done', slide: N }` |
| § 2 Story | the `h1`, lede and the final tag line — not extra copy |
| § 3 Scene → phase | `data-phase="<name>"` on the stage, CSS keyed to it |
| § 3 Scene → panel | one `.panel` per scene in the same grid cell |
| § 3 Beats | the `play()` timeline, one `await`/reveal per beat, token-guarded |
| § 3 Visuals | element ids/classes and the CSS animation on `.is-on` / `.is-active` |
| § 3 Evidence | illustrative labels and numbers; keep them non-technical |
| § 4 Captions | a `CAPTIONS` array, `setCaption()`, first entry is the reset line |
| § 5 Tag shot | last caption gets `.is-final`, then a final hold and `notifyDone()` |
| § 6 Visual direction | the `:root` token block and component rules |
| § 7 Build contract | this file's snippets |
| § 8 Checklist | pre-delivery review; every box must hold |

If the storyboard and the built file disagree, fix the storyboard first and
rebuild — do not let the HTML drift into an undocumented timeline.

### 0.1 Educational check

Every deck teaches a concept to a student; it is not implementation
documentation. Before building, confirm from the storyboard:

- **Audience and learning goal** are written down, and the copy is written for
  that newcomer.
- **Every scene explains.** Each one sets up a state, changes it for a reason,
  and leaves the learner with a point they could restate. Motion that does not
  teach is cut or given a job.
- **Detail serves understanding.** 4–6 scenes is normal; add the intermediate
  state, the contrast and the caveat rather than compressing the mechanism.
  Do not pad with trivia.
- **No code or implementation surface** on the stage: no source listings,
  function or class names, file paths, payloads, JSON, SQL, config keys,
  commands or exact schema. Describe things by what they do.
- **Jargon is defined** on first use (on the slide or in the caption), and
  every acronym is expanded once.
- **One concrete worked example** with named actors carries the idea; a second
  example is the limit test, not a second lesson.
- **Numbers illustrate**, they do not specify. Keep the few that make the point
  and leave out thresholds, limits and version numbers.
- **Simplified, never false.** Leave detail out, not truth; put caveats in a
  caption or the closing scene.

If a storyboard fails these checks, fix the storyboard before writing HTML.

## 1. Shell: one viewport, controls on top

```css
html, body { height: 100%; }

body { overflow: hidden; }

.deck {
	height: 100vh;              /* fallback first */
	height: 100dvh;             /* then the dynamic unit */
	display: flex;
	flex-direction: column;
	overflow: hidden;
}

.deck-nav {                  /* every control lives in this top bar */
	flex: none;
	order: -1;                 /* or place it first in the markup */
	border-bottom: 2px solid var(--ink);
}

.slide {
	flex: 1 1 auto;
	min-height: 0;
	display: flex;
	align-items: center;
	justify-content: center;
	padding: clamp(12px, 2vh, 26px) clamp(16px, 2.6vw, 40px);
	overflow: hidden;
}

.slide-inner {
	width: 100%;
	max-width: 1240px;
	margin: 0 auto;
	display: flex;
	flex-direction: column;
	gap: clamp(8px, 1.3vh, 18px);
	transform-origin: center center;
}
```

- Controls at the top only: dots, count, prev/next links, **Start**, **Pause**
  and **Stop** (all three are mandatory — see § 7.1).
- Follow the default look from `starter-landing.html`: a compact branded bar,
  paper-grid background, ink outlines, small offset shadows, a focused accent
  colour and restrained pastel cards. Use readable system sans for teaching
  copy; reserve mono text for small labels.
- The usual scene panel has a heading row and a two-part content area: a larger
  visual board for the animation and a smaller explanation card. Keep the
  explanation in view after the motion so the learner can read the point. A
  full-width illustration can replace this split when it teaches the idea
  better.
- No `position: fixed` bars and no `padding-bottom` reserving room for one.
- Never let a slide rule set `overflow-y: auto`; scrolling is a failure state.

## 2. Sections: one slot, swap in place

Every section shares one grid cell, so the page never grows. Lay out only the
active panel (`display: none` for the rest) and fade/slide the incoming one
in. If every panel keeps its content laid out, the cell is as tall as the
tallest scene, so a phone answer scene inherits the height of a long stacked
upload scene and leaves a large empty stage under its content.

```css
.scene {
	display: grid;
	grid-template-columns: minmax(0, 1fr);
	min-height: clamp(200px, 34vh, 340px);
}

.panel {
	grid-area: 1 / 1;
	display: none;
	flex-direction: column;
	justify-content: center;
	gap: 10px;
	overflow: hidden;
}

.panel.is-active {
	display: flex;
	animation: panelIn 420ms cubic-bezier(.2, 1, .3, 1) both;
}

.panel-head {
	display: flex;
	align-items: flex-start;
	justify-content: space-between;
	gap: 16px;
}

.panel-content {
	display: grid;
	grid-template-columns: minmax(0, 1.2fr) minmax(220px, .8fr);
	align-items: center;
	gap: 20px;
}

.visual-board, .explain-card {
	border: 2px solid var(--ink);
	border-radius: 14px;
	box-shadow: 3px 3px 0 var(--ink);
}

.visual-board { padding: 18px; background: var(--raised); }
.explain-card { padding: 16px; background: var(--sky); }

@keyframes panelIn {
	from { opacity: 0; transform: translateY(16px) scale(.985); }
	to { opacity: 1; transform: none; }
}
```

Swap both classes in the same tick so there is never a frame with no panel:

```js
nextPanel.classList.add('is-active');
previousPanel.classList.remove('is-active');
await sleep(pace(300));
```

Do not remove `is-active` and then wait ~450 ms before activating the next
panel: the caption jumps while the stage has only its `min-height`. The
incoming `panelIn` animation covers the hand-off. Key per-panel animations on
`.panel.is-active` (not on a one-shot class) so a replay re-triggers them after
`reset()` removes the class.

Because the cell now follows the active scene, the fit scale measured at load
is based on the first scene. Keep later scenes no taller than the first (or
re-fit only when the viewport width changes), so a tall later scene cannot
exceed the scale that was already applied.

Reveal helpers that stay cancellable:

```js
var runId = 0;

function sleep(ms) {
	return new Promise(function (resolve) { window.setTimeout(resolve, ms); });
}

function pace(ms) {
	return reduceMotion ? Math.min(ms, 60) : ms;
}

async function revealAll(elements, step, token) {
	for (var i = 0; i < elements.length; i += 1) {
		if (token !== runId) { return false; }
		elements[i].classList.add('is-on');
		await sleep(pace(step));
	}
	return token === runId;
}
```

`play()` starts with `var token = runId + 1; runId = token; reset();` and
returns as soon as `token !== runId`, so a replay never interleaves.

## 3. Fit to viewport (desktop and phone)

The column keeps its natural size and is scaled down uniformly when it is
taller than the free space. This is the safety net that replaces scrolling.

```js
var fitScale = 0;

function fitToViewport() {
	var box = window.getComputedStyle(slide);
	var padY = parseFloat(box.paddingTop) + parseFloat(box.paddingBottom);
	var available = slide.clientHeight - padY;

	slideInner.style.transform = '';        /* measure unscaled */
	var natural = slideInner.scrollHeight;

	if (available <= 0 || natural <= 0) { return; }

	var scale = Math.min(1, available / natural);
	scale = Math.round(scale * 1000) / 1000;
	if (scale === fitScale) { return; }

	fitScale = scale;
	slideInner.style.transform = scale >= 1 ? '' : 'scale(' + scale + ')';
}

window.addEventListener('resize', fitToViewport);
window.setInterval(fitToViewport, 300);   /* follows typed text growing */
```

- Run it on **every** viewport — do not add a `window.innerWidth <= 900`
  bail-out with a stacked, scrolling mobile layout. Phone parity is the point.
- With `display: none` panels only the first scene contributes height at
  load, so measure that one (it is usually the tallest once format cards or
  lists stack on a phone) and keep later scenes within it.
- **Measure the worst case, then hold the scale.** Typed text, a caption that
  changes mid-slide or a panel that grows will otherwise shrink the column
  step by step, which reads as margins creeping in and the slide getting
  smaller. Pre-fill the longest state while measuring — the full answer, the
  full typed body, and every caption string in turn — keep the maximum
  `scrollHeight`, restore the text, and only re-fit when the viewport *width*
  changes or the height changes by more than about 64px (a phone's URL bar
  must not trigger a re-fit). No 300ms polling interval.
- Anything positioned from `getBoundingClientRect()` (a cursor, a fly-in
  vector) is in scaled screen units: divide the numbers by `fitScale` before
  writing them into a transform inside the scaled column.
- Cap full-width diagrams on phones (`max-height`), or the poster-sized SVG
  alone pushes the column past the screen and forces a small scale.
- A CSS diagram of absolutely positioned nodes and edges needs **fixed pixel
  coordinates derived from the node centres**, not percentages. With 52px
  nodes at `left: 6px / 198px` and `top: 48px / 4px / 92px`, the edge from
  `(31,73)` to the Dock node is `left: 31px; top: 73px; width: 198px;
  transform: rotate(-12deg)`. Percentage edges drift away from their nodes at
  other widths and read as random lines. Keep the graph box a fixed size and
  let the fit scale shrink it.

## Half-speed playback

When the deck should run at half speed, do not rewrite every CSS duration:

```js
var SLOW = 2;                       /* every JS wait and typing interval × SLOW */

function slowAnimations() {
	if (reduceMotion || typeof document.getAnimations !== 'function') { return; }
	var rate = 1 / SLOW;
	document.getAnimations().forEach(function (anim) {
		if (anim.playbackRate !== rate) { anim.playbackRate = rate; }
	});
}

document.addEventListener('animationstart', slowAnimations);
document.addEventListener('transitionrun', slowAnimations);
window.setInterval(slowAnimations, 60);
```

`document.getAnimations()` exposes CSS animations and transitions, so halving
their `playbackRate` slows the whole slide — including keyframed delays and
per-element `animation-delay` — while `pace(ms)` returning `ms * SLOW` and
`typeInto` using `speed * SLOW` slow the JS timeline to match. Reduced motion
still skips both.

## 4. Phone rules (`max-width: 900px`)

```css
@media (max-width: 900px) {
	.slide {
		align-items: flex-start;       /* never centre: centring a scaled
		                                  column leaves a big top gap */
		padding: 5px 12px 8px;         /* ~5px under the top bar */
	}

	.slide-inner {
		gap: 8px;
		transform-origin: top center;  /* scaling keeps the top pinned */
	}

	.slide h1 { font-size: clamp(1.2rem, 6.2vw, 1.6rem); max-width: 100%; }

	.lede { display: none; }           /* secondary copy goes first */

	.deck-hint, .deck-count { display: none; }

	.deck-link, .replay { padding: 6px 11px; font-size: 0.6rem; }
}
```

Then compact the components: smaller paddings, type, chips and hit rows; stack
`.panel-content` into one column; keep the diagram full width; and let the fit
scale absorb the rest. Hide secondary brand copy or the count when needed, but
keep Start, Pause, Stop and chapter navigation visible. Trim the top bar so it
fits in one or two rows.

## 5. Text that must not break early

A caption or statement line spans the full column and wraps only when the line
is full:

```css
.caption {
	width: 100%;
	max-width: none;            /* no ch cap: it would break sentences short */
	min-height: 2.5em;
	padding-left: 16px;
	border-left: 4px solid var(--terra);
	font-size: clamp(1.1rem, 1.7vw, 1.45rem);
	line-height: 1.3;
	color: var(--ink);
	white-space: normal;
	overflow-wrap: normal;
	word-break: normal;
	hyphens: none;
	text-wrap: pretty;          /* clean last line, never re-balance lines */
}
```

Do not use `text-wrap: balance` on these: balancing shortens earlier lines even
when the line could have been full.

**The caption is the last child of the slide, after the animation slot, and
nothing animated may spill into it.** Clip the slot that holds the moving
parts — a book, a fan of notes, flying cards, a cursor — to its own box
(`overflow: hidden` on the container, with `padding` + matching negative
`margin` when the cards' hard shadows need room), and size the moving element
from that box (for example `height: min(300px, calc(100% - 26px)); width: auto;
aspect-ratio: 4 / 3;`) instead of from viewport units, so it can never grow
past its slot at another window size. A section grid that swaps panels in one
cell gets the same treatment so its entry `translateY` cannot touch the
caption. The caption itself stays in normal flow as the final child of the
slide column.

## 6. SVG diagrams on a phone

A landscape diagram scaled to a 360px screen renders its labels at ~4px. Keep
one SVG and re-lay it out instead of scaling it:

- Swap the `viewBox` to a portrait box (for example `0 0 720 270` →
  `0 0 360 350`).
- Reposition each node with the CSS `translate` property
  (`node.style.translate = dx + 'px ' + dy + 'px'`), which composes with the
  `transform: scale()` pop animation the keyframes already use.
- Rewrite edge coordinates with `setAttribute('x1', …)` on the existing lines.
- Switch layouts from `fitToViewport()` using `window.innerWidth <= 900`, and
  early-return when the breakpoint state has not changed.

## 7. Ending and chrome

- No end modal or "The End" dialog. The last section holds on screen; the top
  bar's Start/Pause/Stop controls and the chapter menu are the way back.
- `prefers-reduced-motion: reduce` collapses every animation and transition to
  1 ms and skips typing (set the text immediately).
- Print: drop the top bar and overlays, unhide every panel, set scale to none.

### 7.1 Start, Pause and Stop (required)

Every `landing` slide carries three transport buttons in its top bar:

| Control | Behaviour |
|---|---|
| **Start** | Cancels any open run and plays the slide from its reset frame. |
| **Pause** | Freezes the timeline and every running CSS animation at the current frame. The same button resumes and is labelled **Resume** while frozen. |
| **Stop** | Cancels the run, resumes any frozen CSS animation long enough to unwind it, resets to the first frame and holds there. Stop must not auto-replay. |

Pausing needs a gate in the wait helper, not just `animation.pause()`: the JS
timeline also has to stand still. A pause-aware sleep times only the unpaused
slice, so `pace(ms)` keeps its meaning after a resume:

```js
var paused = false;
var stopped = false;

function sleep(ms) {
	return new Promise(function (resolve) {
		var remaining = ms;
		var last = Date.now();
		var id = window.setInterval(function () {
			var now = Date.now();
			if (!paused) { remaining -= (now - last); }
			last = now;
			if (remaining <= 0) {
				window.clearInterval(id);
				resolve();
			}
		}, 16);
	});
}

function setPaused(next) {
	paused = next;
	pauseButton.textContent = paused ? 'Resume' : 'Pause';
	pauseButton.setAttribute('aria-pressed', paused ? 'true' : 'false');

	if (typeof document.getAnimations !== 'function') { return; }
	document.getAnimations().forEach(function (anim) {
		if (paused && anim.playState === 'running') { anim.pause(); }
		if (!paused && anim.playState === 'paused') { anim.play(); }
	});
}

function stopSlide() {
	stopped = true;
	runId += 1;          /* cancel the open timeline */
	setPaused(false);    /* let frozen animations unwind */
	reset();             /* first frame, idle */
	fitToViewport(true);
}

/* Start clears the stopped flag, and the initial autostart checks it, so
   Stop pressed before the first beat still holds the reset frame. */
window.setTimeout(function () {
	if (!stopped) { play(); }
}, 240);

startButton.addEventListener('click', play);
pauseButton.addEventListener('click', function () { setPaused(!paused); });
stopButton.addEventListener('click', stopSlide);

window.addEventListener('message', function (event) {
	var data = event.data || {};
	if (data.type === 'sb-slide-start') { play(); }
	if (data.type === 'sb-slide-pause') { setPaused(!paused); }
	if (data.type === 'sb-slide-stop') { stopSlide(); }
});
```

- `play()` sets `stopped = false`, then `setPaused(false)` before `reset()`,
  so Start from a frozen or stopped slide always runs.
- Stop increments `runId`, which makes the open `play()` return at its next
  guard; the pending `sleep()` calls then resolve harmlessly.
- Only pause animations whose `playState` is `running`, and only resume ones
  that are `paused`; calling `play()` on a finished CSS animation replays it.
- Own keys: `R` or `Enter` = Start, `Space` = Pause/Resume, `Esc` = Stop. In
  the player the keys are forwarded (see § 8).

## 8. Movie player (`index.html`)

To play several slide files as one film:

- Start the player from `starter-movie.html`. Keep its visual language aligned
  with the slides: branded compact top bar, pill-shaped controls, framed stage,
  warm paper surfaces, ink outlines and offset shadows. The player is the
  course transport, not a second teaching panel.
- One `<iframe class="frame">` in a `flex: 1` stage under the top bar; fade the
  frame out (`opacity: 0`, `transform: scale(1.012)`), swap `src`, and fade it
  back in on the `load` event.
- The player carries **Start**, **Pause** and **Stop** buttons that post
  `{ type: 'sb-slide-start' }`, `{ type: 'sb-slide-pause' }` and
  `{ type: 'sb-slide-stop' }` into the frame. Start loads the current chapter
  if the frame is empty or stopped; Pause forwards the toggle and its label
  mirrors the slide's Pause/Resume; Stop clears the auto-advance timer and
  leaves the frame on the slide's first frame.
- Each slide detects embedding with `window.parent !== window`, adds
  `body.is-embedded` (CSS hides its own nav bar), and posts
  `{ type: 'sb-slide-done', slide: N }` at the end of `play()`.
- The player schedules the next slide a moment after `sb-slide-done` when
  auto-play is on, and listens for `sb-slide-key` so keys pressed inside the
  frame (`Space`, arrows, `R`, `Esc`) drive the same player handlers. A
  slide that is paused or stopped never posts `sb-slide-done`.
- Menu items map to chapters: `01 START`, `02 SEARCH`, `03 GRAPH` → the slide
  files (`index-01.html`, `index-02.html`, `index-03.html`), with the active
  one filled and its shadow collapsed. Keep those file names, the chapter list
  and each slide's own prev/next links in agreement whenever a file is renamed.
- Slide changes are a fade, never a scroll; the player has no end card — the
  final slide simply holds.

### Pages menu (shared by both modes)

Reading pages ride in the same player but are not chapters: they do not appear
in the slide menu or the track, never auto-advance and post no done signal.

- Add a `.page-link` button to the player's pages menu (`HOME`, `INFO`,
  `PROCESS`, …) and list the page in a `PAGES` map:
  `{ info: { file, line, title }, … }`.
- Route both the button and `?page=<slug>` through one `showPage(name)` that
  sets a `showingPage` flag, fades the frame, swaps `src`, and updates the
  frame title and reading line.
- While a page is open, hide the slide chrome (`.movie.is-info .menu, .now,
  .controls, .track`) and keep the chapters' active state untouched, so `HOME`
  returns to the chapter the viewer left.
- `PAGES[key].file` is `index/<slug>.html` beside the slides; keep the menu
  label, page label, file name and `?page=` value in agreement.

## 9. `info` reading page

The `info` mode is the `info.html` style and layout: a scrollable page, not a
slide. Use `starter-info.html` as the skeleton and `template-info.md` for the
content. The page may scroll vertically; horizontal scroll is still a failure.

### 9.1 Shell

```css
.info {
	position: relative;
	z-index: 1;
	width: 100%;
	max-width: 1160px;
	margin: 0 auto;
	padding: clamp(20px, 3.2vw, 44px) clamp(16px, 3vw, 40px) clamp(48px, 6vw, 88px);
}

.info-top {
	display: flex;
	flex-wrap: wrap;
	align-items: center;
	justify-content: space-between;
	gap: 12px;
}
```

Markup order: `.info-top` (back link + jump pills), `.hero`, one `.section`
per numbered block, `.closing`, `.info-foot`, then the fixed `.to-top` button.
The back link targets `../index.html` with `target="_top"` so it escapes an
iframe. Do not add the deck bar, track, controls, count or caption.

### 9.2 Hero

```html
<header class="hero" id="hero">
	<div id="hero-copy">
		<p class="kicker" id="hero-kicker">Second Brain · Info</p>
		<h1 id="hero-title">Built for a life, not a quarter.</h1>
		<p class="lede" id="hero-lede">…</p>
	</div>
	<aside class="hero-note" id="hero-note">
		<p class="note-tag" id="hero-note-tag">The premise</p>
		<p id="hero-note-text">…</p>
	</aside>
</header>
```

The hero is a two-column grid (copy 1.35fr, note 1fr) that collapses to one
column at 820px; the note loses its rotation there. The note is the yellow
`.hero-note` card — one premise sentence, not a second lede.

### 9.3 Sections and cards

```html
<section class="section" id="individual" aria-labelledby="individual-title">
	<header class="section-head reveal" id="individual-head">
		<span class="section-num" id="individual-num">01</span>
		<h2 id="individual-title">For an individual</h2>
		<p class="section-sub" id="individual-sub">…</p>
	</header>
	<div class="cards" id="individual-cards">
		<article class="card card--sky reveal" id="card-research">
			<h3 id="card-research-name">Personal research vault</h3>
			<p id="card-research-text">…</p>
			<ul class="tags" id="card-research-tags">
				<li class="tag" id="card-research-tag-a">Research</li>
				<li class="tag" id="card-research-tag-b">Search</li>
			</ul>
		</article>
	</div>
</section>
```

- `.cards` is `repeat(auto-fit, minmax(260px, 1fr))`; one column at 520px.
- Card colours are `sky`, `paper`, `mint`, `peach`, `melon`. Alternate them
  within a row so the grid reads as chapters, not decoration.
- `.section-num` is a mono kicker; `.section-sub` spans the full width under
  the heading and is capped at 72ch.
- Every card needs a title, one or two sentences and two or three tags.

### 9.4 Reveal once on scroll

```css
.js .reveal {
	opacity: 0;
	transform: translateY(14px);
	transition: opacity 420ms ease, transform 520ms cubic-bezier(.2, 1, .3, 1);
}

.js .reveal.is-on {
	opacity: 1;
	transform: none;
}

@media (prefers-reduced-motion: reduce) {
	.js .reveal { opacity: 1; transform: none; }
}
```

```js
var reveals = Array.prototype.slice.call(document.querySelectorAll('.reveal'));

if (reduceMotion || typeof window.IntersectionObserver !== 'function') {
	reveals.forEach(function (el) { el.classList.add('is-on'); });
} else {
	var observer = new IntersectionObserver(function (entries) {
		entries.forEach(function (entry) {
			if (!entry.isIntersecting) { return; }
			entry.target.classList.add('is-on');
			observer.unobserve(entry.target);
		});
	}, { rootMargin: '0px 0px -8% 0px', threshold: 0.08 });

	reveals.forEach(function (el) { observer.observe(el); });
}
```

Stagger cards 90ms inside their own grid only. Add `is-on` once; never re-hide.
The page needs no `runId`, no `reset()` and no timeline.

### 9.5 Closing band, foot and back to top

```html
<section class="closing reveal" id="closing">
	<div id="closing-copy">
		<h2 id="closing-title">Self-contained, owned totally by you.</h2>
		<p id="closing-text">…</p>
	</div>
	<ol class="hand-on" id="closing-steps">
		<li id="step-one">Pick a domain name.</li>
		<li id="step-two">We install and configure the plugin.</li>
	</ol>
</section>

<footer class="info-foot" id="info-foot">
	<span id="foot-brand">Second Brain · Info</span>
	<a class="back-link" id="back-to-movie-foot" href="../index.html" target="_top">&larr; Back to the movie</a>
</footer>
```

`.hand-on` is a `counter-reset` list; each `li::before` is the terra numbered
badge. `.to-top` is `position: fixed`, shows after 320px of scroll, uses
smooth scrolling (auto under reduced motion), and is hidden in print.

### 9.6 Wiring the page into the player

1. Add `<button class="page-link" id="nav-<slug>" aria-current="false">LABEL</button>`
   inside `#pages`, after `HOME`.
2. Add the file to the player's map:
   `process: { file: 'index/process.html', line: 'Reading: PROCESS — …', title: 'PROCESS · …' }`.
3. Replace the INFO-only flag with `showingPage` (`null` or a page key) so one
   `showPage(name)` serves every page.
4. Style the page links in `paint()`: `link.id === 'nav-' + showingPage`, and
   toggle `.movie.is-info` while any page is open (the existing CSS name hides
   the slide chrome; a page is still a reading page).
5. Parse `?page=(info|process|…)` on load and call `showPage()`; otherwise
   start at slide 1. A page load must call `clearHold()` so auto-play does not
   fire behind it.
6. Keep `showSlide()` setting `showingPage = null`, and guard every auto-advance
   with `showingPage === null`.

## 10. Reviewing the deck in a browser

A deck is not done when the timeline code looks right; watch every scene
settle. The review is part of the build, like the acceptance checklist.

### 10.1 Capture scenes at rest

- Open the slide and let each scene finish its beats before judging it. A
  frame grabbed mid-transition proves nothing: faded cards, an empty tray and
  a half-typed equation are normal for a few hundred milliseconds.
- `--virtual-time-budget` screenshots are unreliable for timed decks — the
  captured frame often lags the budget and repeated runs can return the same
  early frame. Drive Chrome over the DevTools protocol instead, in real time.
- Chrome headless clamps `--window-size` to about 500 px wide, so
  `--window-size=390,844` is a cropped desktop layout, not a phone. Use
  `Emulation.setDeviceMetricsOverride` with `mobile: true` for a true 360 px
  viewport (an iframe of 360 px wide inside a larger window works too).

Node 22+ ships a global `WebSocket`, so the harness needs no dependencies:

```js
// chrome --headless=new --remote-debugging-port=9223 about:blank
const list = await (await fetch('http://127.0.0.1:9223/json/list')).json();
const page = list.find((t) => t.type === 'page');
const ws = new WebSocket(page.webSocketDebuggerUrl);
// send Page.enable, Emulation.setDeviceMetricsOverride, Page.navigate
// wait real seconds per scene, then Page.captureScreenshot per scene
```

Emulate the phone with
`{ width: 360, height: 800, deviceScaleFactor: 2, mobile: true }`, and the
desktop with `{ width: 1440, height: 900, deviceScaleFactor: 1 }`.

### 10.2 What to check at rest

- **No horizontal clipping** — right borders, captions and chip rows are all
  inside the viewport; a clipped right edge means the stage is wider than the
  screen.
- **Slot height** — no large empty area inside the panel after the scene
  settles. If there is, the hidden-panel layout is sizing the cell (see § 2).
- **Claims match the art** — if the caption says both lists point to the same
  note, the highlighted rows must be that note. Check every score, count and
  name the copy asserts against the element that is actually lit.
- **Phone bar** — Start, Pause, Stop and the movie link fit in one or two rows;
  buttons and file chips do not wrap to two lines.
- **Transport** — Start replays from the reset frame, Pause freezes and
  relabels, Stop holds the first frame without replaying.
- **Reduced motion** — the final state renders immediately and is readable.
- **Player** — the slide loads inside the frame, its own bar is hidden, and
  the player's Start, Pause and Stop forward to it.

Take review screenshots outside the deck folder, or delete them afterwards;
ship only the storyboard, the slide files and the player.
