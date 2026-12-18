# Saurabh Jaju — Kinetic Portfolio (drag & throw variant)

A single-file, playful portfolio variant for **Saurabh Jaju**, Senior Software Engineer at
Emirates, Dubai (10+ years; Java / Spring / AI Agents / MCP). Portfolio cards can be
grabbed, dragged and **thrown** around the stage — they carry momentum, slow down with
friction, and bounce off the walls. A calm **list view** is always one tap away.

## Files

- `index.html` — everything inline (CSS + JS in the one file, no external assets, no build step)
- `README.md` — this file

Open `index.html` in any browser, or serve the folder with any static host.

## What's on the cards

About (Emirates, Dubai, 10+ years) · **Beacon** — https://beacon-ctm.pages.dev/ ·
**VaultFind** — https://vaultfind.pages.dev/ · Java & Spring · AI Agents & MCP ·
**330** LeetCode Java solutions · CodeWithJazz · GitHub (github.com/saurabhjaju2418).
All claims are kept honest and plain; status is labelled as-is (live projects are marked
"Live project").

## Interaction

- **Drag & throw:** pointer events with velocity tracking; on release the card keeps its
  momentum, decays with friction (`×0.94`/frame) and bounces off all four walls
  (restitution `0.72`), with a slight tilt from horizontal velocity.
- **Scatter cards** (primary action): throws every visible card in a random direction.
- **Reset layout:** returns every card to its starting position.
- **Keyboard:** Tab to a card, arrow keys move it (Shift = bigger step).
- **List view:** the accessibility alternative — cards flow in reading order as a normal
  grid; nothing needs dragging. Links inside cards always stay clickable (dragging only
  starts off-link, and a click after a real drag is suppressed).
- **Filter:** narrows cards by keyword; a guiding empty state explains the fix and offers
  a one-tap clear.
- **Progress:** "Cards explored" bar fills as cards are opened/moved (8 total).

## Standing rules implemented

- **i18n:** English default, plus हिन्दी (Hindi) and العربية (Arabic, full RTL via
  `dir="rtl"`). Choice persisted in `localStorage` (`kinetic-lang`). Device locale is
  **never** auto-detected — first visit is always English.
- **Theme:** Dark / System / Day (light), persisted (`kinetic-theme`); System follows
  `prefers-color-scheme` live. View choice also persisted (`kinetic-view`).
- **10 UX rules:** (1) primary action ("Scatter cards") in one consistent position;
  (2) labels above every field/control group; (3) filter/empty messages explain the fix;
  (4) scroll position preserved across view switches; (5) visible explored-cards progress;
  (6) selected states use ✓ + underline + `aria-pressed`, never colour alone;
  (7) destructive Reset is separated from the primary action with a dashed divider;
  (8) empty state guides the next step with a clear-filter button;
  (9) disabled Reset explains why in its hint text (list view / already home);
  (10) readable line lengths (`max-width: 65ch`).
- **Touch targets:** all buttons, selects, inputs and card links are ≥ 48px tall.
- **Reduced motion:** `prefers-reduced-motion` disables throw inertia, tilt, smooth
  scroll and transitions (cards simply stay where dropped; Scatter repositions instantly).
- **Responsive:** fluid stage and cards (`min(300px, 84vw)`), taller stage and stacked
  controls on small screens, cards clamped inside the stage on resize.

## Verification

Static checks run at build time: JS syntax checked with Node, no external resources,
all i18n keys present in EN/HI/AR, required links/content present, 48px targets and
reduced-motion handling present in CSS/JS. Not pushed anywhere — local variant only.
