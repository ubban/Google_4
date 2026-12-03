# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in the browser.

- `index.html` — the entire game: markup, CSS, and JavaScript in one self-contained file (~1,670 lines).
- `README.md` — minimal placeholder; no setup instructions yet.

There is no build step, no package manager, no bundler, and no test suite. Nothing needs to be installed.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server, for example:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000/index.html
```

## File layout of `index.html`

1. `<head>` — meta tags, an inline SVG favicon, and a single `<style>` block.
2. `<body>` — HUD, overlay card, touch controls, and a `<canvas id="gameCanvas">`.
3. One `<script>` block wrapped in an IIFE with `'use strict'`. Its sections, roughly in order:
   - DOM references and `STORAGE_*` localStorage keys.
   - Adaptive performance (`quality` level driven by frame-time sampling).
   - Tunable data tables: `DIFFICULTIES`, `THEMES` (stage backdrops), `ENEMY_TYPES`, `BOSSES`, plus `KILLS_PER_STAGE`.
   - Audio: `ensureAudio`, `beep`, `noiseBurst`, and the `sfx` helpers. Audio is synthesized with WebAudio; there are no audio files.
   - HUD and feedback helpers: hearts, bombs, combo pops, stage banner, screen shake, vignette, flash.
   - Input: keyboard, on-screen joystick and buttons for touch, and mouse aiming on the canvas.
   - Game logic: `resetGame`, `update(dt)`, spawning, collisions, power-ups, weapons (`fireWeapon`), bombs (`useBomb`), and bosses (`BOSS_PATTERNS`, `updateBoss`, `killBoss`).
   - Rendering: `draw()` and the drawing helpers (`drawPlane`, `drawBossShip`, `drawClouds`).
   - `loop(now)` — the `requestAnimationFrame` loop, with `dt` clamped to 50 ms.

## Conventions

- **Keep it a single file.** The project is deliberately one HTML file with no dependencies. Do not add a build system, npm packages, or external CDN scripts unless the user asks for that change.
- **Keep the IIFE.** New code goes inside the existing `(function () { ... })();` wrapper, not in the global scope.
- **Tune gameplay through the data tables.** Balance changes (enemy stats, difficulty multipliers, boss HP, stage palette) should edit `DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, and `THEMES` rather than hard-coding numbers in logic.
- **Persisted settings use the `skyfighter.*` prefix.** Existing keys are `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, and `skyfighter.reducedMotion`. Read and write them with `localStorage`, and keep the existing defaults working when the key is absent.
- **Respect reduced motion and accessibility.** The game honors `prefers-reduced-motion` and has a toggle for it. Screen shake, flashes, and pulsing should stay gated behind `reducedMotion`. Announcements for screen readers go through `announce()` into the `srLive` region.
- **Mobile must keep working.** The layout uses `touch-action: none`, safe-area insets, and a touch joystick. Test any HUD or control change at phone-sized viewports, and do not introduce horizontal page scroll.
- **Match the existing style.** Use `const`/`let`, arrow functions for callbacks, two-space indentation, and single quotes in JS. Keep comment banners in the `// ---------- Name ----------` form.
- **Use `dt` for movement.** Per-frame motion should be multiplied by `dt` (seconds), so game speed does not depend on frame rate.

## Verification

There are no automated tests or linters. To verify a change:

1. Load `index.html` in a browser and check the browser console for errors.
2. Exercise the affected path: start a game, fire, use a bomb, collect power-ups, reach a stage boss, pause and resume, and game over.
3. For layout or input changes, check both desktop and a narrow phone-width viewport, using keyboard and touch controls where relevant.
4. If a headless browser is needed, Playwright with the pre-installed Chromium works well for loading the page and capturing screenshots or console errors.

Report what was actually run. If a change was checked only by reading the code, say so.

## Git

- Development branch for this repo: `claude/gifted-tesla-csbebp`. Push there with `git push -u origin <branch>`.
- Do not open a pull request unless the user explicitly asks for one.
- Commit messages should describe the gameplay or code change in the imperative mood, with a short body when the change is non-trivial.
