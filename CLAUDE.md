# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small static web project. Its only game is **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in the browser.

- `index.html` is the entire game: inline `<style>`, markup, and one inline `<script>` that drives a 2D canvas. There are no external assets, no build step, and no dependencies.
- `README.md` is a placeholder (title only).

## Running and testing

- There is no package manager, build, lint, or test tooling in the repo. Do not add a `package.json`, bundler, or framework unless the user asks for one.
- To run the game, open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`).
- Verify changes by loading the page and playing it. A headless Chromium is available in the cloud environment; use it for smoke tests when a visual or behavioral check is needed.

## Code conventions in `index.html`

- Keep everything in the single file unless there is a clear reason to split it. Do not introduce external CDN scripts or stylesheets.
- Persistent state uses `localStorage` with keys prefixed `skyfighter.` (`skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`). Reuse these keys rather than inventing new ones, and wrap storage access so the game still works when storage is unavailable.
- Game tuning lives in top-level constants near the start of the script (`DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES`, `ENEMY_TYPES`, `BOSSES`). Prefer changing these over hard-coding numbers in logic.
- Audio is generated with the Web Audio API (`beep`, `noiseBurst`, `sfx`). Audio context creation is deferred until a user gesture via `ensureAudio()`; keep that behavior.
- Accessibility features are part of the game and should be preserved: a reduced-motion toggle (`reducedMotion`, which also respects `prefers-reduced-motion`), an `aria-live` region (`#srLive`) fed through `announce()`, and `title`/labelled controls.
- Touch support is first-class: the joystick, FIRE, and BOMB controls in `#touchControls` must keep working on phone-sized viewports. Keep `viewport-fit=cover` and `env(safe-area-inset-*)` handling intact.
- Performance: the game tracks frame times (`trackPerf`) and steps down a `quality` level under load. New visual effects should respect that quality setting.

## Working style

- Keep changes minimal and scoped to the request. This is a single-file project, so prefer small, targeted edits over restructuring.
- Do not change the game's public-facing identity (title, meta description, theme color) unless asked.
- Match the existing style: 2-space indentation and single quotes in JavaScript.

## Git

- Development branch: `claude/gifted-tesla-jx8r3f`. Commit and push there; do not push to other branches without explicit permission.
- Do not create a pull request unless the user explicitly asks for one.
