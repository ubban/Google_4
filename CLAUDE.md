# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a Raiden-style vertical shoot-'em-up built as a single-file HTML5 canvas game.

- `index.html` — the entire game: inline `<style>`, markup, and one IIFE `<script>` (no build step, no dependencies).
- `README.md` — minimal placeholder.

There is no package manager, bundler, test suite, or linter configured. Nothing needs to be installed.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server, e.g.:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000
```

Test on both desktop (keyboard/mouse) and a touch device or touch emulation, since the touch HUD is only enabled when a touch device is detected.

## Code layout inside `index.html`

- **CSS** (`<style>`, ~lines 10–360): theme variables, HUD pills, overlay card, touch controls, reduced-motion and mobile rules.
- **Markup** (~lines 360–420): canvas `#gameCanvas`, HUD elements, overlay, touch controls, `#srLive` live region for screen readers.
- **Script** (`<script>`, ~line 422 onward), wrapped in `(function () { 'use strict'; ... })()`:
  - DOM references and `STORAGE_*` keys.
  - Tuning constants: `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES` (per-stage palettes), `ENEMY_TYPES`, `BOSSES`.
  - Audio: `ensureAudio`, `beep`, `noiseBurst` (Web Audio, synthesized, no asset files).
  - Input: keyboard (`keys` map), mouse/pointer, and virtual joystick/buttons.
  - Game state: `resetGame`, `update(dt)`, `spawnEnemy`, `spawnBoss`, `fireWeapon`, `useBomb`, `applyPowerUp`, `loseLife`, `endGame`, `togglePause`.
  - Boss attacks: `BOSS_PATTERNS` and the `fire*` helpers, driven by `updateBoss`.
  - Rendering: `draw()`, `drawPlane`, `drawBossShip`, `drawClouds`.
  - Main loop: `loop(now)` uses `requestAnimationFrame`, clamps `dt` to 0.05 s, and calls `trackPerf` for adaptive quality.

## Conventions

- **Keep it a single file** unless the user asks for a split. Do not introduce a build step, framework, or external CDN dependency without asking.
- **Vanilla JS, ES2015+ syntax**, in the existing IIFE and `'use strict'` style. Prefer `const`/`let`, arrow functions, and template literals as the surrounding code does.
- **Frame-rate independence**: game logic takes `dt` in seconds. New movement or timers should scale by `dt`, not by frame count.
- **Tune through the constant tables** (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`) rather than hard-coding numbers in logic.
- **Audio is synthesized** with Web Audio. Do not add audio files unless asked.
- **Respect reduced motion and mute**: visual effects such as screen shake and flashes should honor the `reducedMotion` flag, and all sound should go through the mute check.
- **Adaptive quality**: `quality` (0 full, 1 medium, 2 low) drops automatically on slow frames. Effects that are expensive should check it.
- **Accessibility**: announce important state changes through `announce()` (writes to `#srLive`). Keep buttons keyboard-reachable and labeled.
- **Persistence** uses `localStorage` under the `skyfighter.*` keys (`bestScore`, `muted`, `difficulty`, `reducedMotion`). Preserve those key names so saved data survives.

## Gotchas

- The `localStorage` reads near the top of the script (best score, mute, difficulty, reduced motion) are not wrapped in `try/catch`. In browsers with storage blocked (some private modes or strict settings) these will throw and stop the script. If you touch that block, wrap the reads and writes.
- `resize()` computes scale from `BASE_W × BASE_H` (480 × 720). Keep game coordinates in that logical space; the canvas is scaled for display.
- Space's default action is suppressed in `keydown` to avoid page scrolling. Keep that when adding keys.
- Pausing is toggled by `P` or `Esc` through `togglePause()`. Starting from the start button also resumes a paused game; keep that path working.

## Git workflow

- Develop on the branch assigned to the session (currently `claude/gifted-tesla-vv854a`). Do not push to other branches without explicit permission.
- Do not open a pull request unless the user asks for one.
- Commit messages: short imperative summary line, optional body explaining the why.

## Verifying changes

There are no automated tests. For any gameplay or UI change:

1. Load the page in a browser and check the browser console for errors.
2. Start a game, then exercise the changed path (movement, firing, bombs, a stage transition, a boss fight, game over, pause/resume).
3. Check the layout at phone width and at desktop width, since `resize()` and the touch controls depend on viewport size.
4. Confirm the HUD, best-score, and mute state still persist across a reload.
