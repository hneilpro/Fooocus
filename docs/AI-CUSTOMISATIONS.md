# Customisations registry — this fork vs upstream

Every customisation the owner carries on top of upstream Fooocus is
listed here, so any AI working in this repo knows which files are "ours",
how much upstream-conflict risk they carry, and what tests protect them.
Add a row for every new customisation in the same change that lands it.
Upstream is LTS (bug fixes only), so this list should grow slowly.

## 1. Mask editor toolbar

- Commit: 044a2ba — "Mask editor: clickable toolbar for
  zoom/fullscreen/brush/undo/clear"
- What: a visible clickable toolbar overlay on the inpaint canvases
  (zoom in/out, fullscreen, reset view, brush bigger/smaller, undo
  stroke, clear mask), driving the same code paths as the existing
  hotkeys. Also fixes the zoom state init (`zoom` -> `zoomLevel`) and
  refactors `changeZoomLevel` to share a `doZoom` helper.
- Files touched (both upstream files — HIGH conflict risk):
  - `javascript/zoom.js` (bulk of the change)
  - `css/style.css` (toolbar styles)
- Upstream-conflict risk: HIGH. Any upstream change to the inpaint
  canvas, `zoom.js`, or the mask editor will likely conflict here.
  Resolve by re-applying the toolbar behaviour onto upstream's new
  `zoom.js`, not by taking either side wholesale.
- Test coverage: no automated test in `tests/` yet. Behaviour was
  verified manually at the time. A JS harness test for the toolbar
  actions is owed before the next change to `zoom.js`.

## 2. Inpaint eraser pen

- Commit: 2f6ad9b — "Add eraser pen to inpaint mask toolbar"
- What: a second pen button next to the paint pen on both inpaint
  canvases. Eraser strokes render with `destination-out` on the mask
  canvas; a per-stroke journal mirrors Gradio's internal lines array so
  native Undo replays mixed paint/eraser histories correctly; Clear and
  upload/resize/mount paths reset the journal; the cursor ring inverts
  in eraser mode.
- Files touched (both upstream files — HIGH conflict risk):
  - `javascript/zoom.js` (depends on customisation 1 — the toolbar)
  - `css/style.css` (cursor/toolbar styles)
- Upstream-conflict risk: HIGH, and stacked on customisation 1: resolve
  1 first, then re-apply the eraser journal on top.
- Test coverage: validated at the time with a jsdom + node-canvas
  harness driving the real `zoom.js` through Gradio's exact
  canvas-method sequences — 27/27 pixel-level checks passed (paint,
  erase, mixed undo x2, clear, upload-path journal reset, canvas
  remount, toDataURL contract). That harness is not yet committed to
  this repo; committing it under `tests/` is owed before the next
  `zoom.js` change.

## 3. AI guidance files (no code change)

- Files added (all new files — NO upstream conflict unless upstream
  adds the same paths):
  - `AGENTS.md` — AI working rules for this fork
  - `SOURCE.md` — fork/upstream provenance, following the pattern of
    the owner's other forks
  - `docs/AI-CUSTOMISATIONS.md` — this registry
- Upstream-conflict risk: LOW (new files only).

## Environment note — dependency pins (machine-local, not a code change)

Fooocus 2.5.5 pins its direct dependencies in
`requirements_versions.txt`, but its transitive web-stack dependencies
are unpinned. On a modern pip resolver they land on versions that break
Gradio 3.41.2 at startup (the UI page fails to render and Gradio aborts
with "localhost is not accessible"). The local virtual environment
therefore also pins, machine-locally only:

- fastapi==0.104.1, starlette==0.27.0, pydantic==1.10.13,
  uvicorn==0.23.2, anyio==3.7.1, jinja2==3.1.4

Do not "fix" this by upgrading Gradio or editing upstream requirements
in the fork; the pins live in the local environment, not the repo.
