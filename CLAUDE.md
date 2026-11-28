# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small static web project. Its only app is **Sky Fighter**, a Raiden-style vertical shoot-'em-up: the player switches weapons, drops smart bombs, and fights stage bosses.

- `index.html` — the entire game: markup, CSS (inline `<style>`), and JavaScript (inline `<script>` starting around line 422). No build step, no dependencies.
- `README.md` — minimal project readme.

## Running and testing

- There is no build, package manager, or test suite. Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`).
- Verify gameplay changes in a real browser, not just by reading the code. Check desktop and a narrow phone-width viewport, since the game supports touch controls.

## Code conventions

- Keep the game in the single `index.html` file unless the user asks for a split. Do not add a bundler, framework, or npm dependencies without asking.
- Follow the existing style inside the `<script>` block: `const`/`let`, plain functions, and top-level DOM element references grabbed by ID.
- Game tuning lives in top-level constants (e.g. `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES`, `ENEMY_TYPES`, `BOSSES`). Prefer editing those over hard-coding numbers in logic.
- Persisted settings use `localStorage` through the `STORAGE_*` keys (best score, mute, difficulty, reduced motion). Keep those keys stable, since changing them resets players' saved data. Wrap storage access in try/catch if you add new reads or writes, because storage can be unavailable (private windows, blocked site data).
- Respect the existing accessibility and input handling: `prefers-reduced-motion` support, the screen-reader live region (`announce`), keyboard, and touch controls (joystick, fire, bomb).
- Performance: the render loop runs on `requestAnimationFrame` and adapts `quality` based on `trackPerf` frame timings. Avoid per-frame allocations in hot paths.

## Git workflow

- Develop on the branch assigned for the session. Do not push to other branches without explicit permission.
- Do not open a pull request unless the user asks for one.
- Keep commits focused, and write messages that describe the gameplay or code change.

## Keeping this file current

Update this CLAUDE.md when project structure, run instructions, or conventions change. Keep it short and factual, and do not record secrets or personal details in it.
