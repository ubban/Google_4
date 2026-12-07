# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 currently contains one thing: **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in the browser.

- `index.html` — the entire game: markup, CSS, and JavaScript in one file (~1,670 lines).
- `README.md` — a stub; the project has no real documentation yet.

There is no build step, no package manager, no bundler, no tests, and no linter. Do not add any of these unless asked.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server, for example:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000
```

## Code layout inside `index.html`

- **`<style>` (about lines 10–361):** all CSS, including the HUD, overlays, touch controls, and the `reduced-motion` class.
- **`<body>` markup (about lines 362–421):** the canvas (`#gameCanvas`), HUD elements, start/pause overlays, difficulty buttons, and touch controls. Element IDs here are referenced by the script.
- **`<script>` (about lines 422–1668):** one IIFE (`'use strict'`) containing all game logic. Nothing is exported to `window`. Key sections, in file order:
  - DOM lookups and `STORAGE_*` keys (`localStorage` keys are prefixed `skyfighter.`).
  - Adaptive quality: `trackPerf()` steps a `quality` level (0–2) based on frame times.
  - Tuning tables: `DIFFICULTIES`, `THEMES` (sky palettes per stage), `ENEMY_TYPES`, `BOSSES`, `KILLS_PER_STAGE`.
  - Audio: `ensureAudio()`, `beep()`, `noiseBurst()`, and the `sfx` object. All sound is synthesized with the Web Audio API; there are no audio files.
  - Input: keyboard (`keys`), mouse on the canvas, and touch joystick/fire/bomb controls.
  - Game state and rules: `resetGame()`, `spawnEnemy()`, `spawnBoss()`, `update(dt)`, `applyPowerUp()`, `fireWeapon()`, `useBomb()`, `loseLife()`, `endGame()`.
  - Boss attacks: `BOSS_PATTERNS` and the `fire*` helpers (radial, spread, columns, spiral, cross, homing, double ring).
  - Rendering: `draw()`, `drawPlane()`, `drawBossShip()`, `drawClouds()`. Drawing uses 2D canvas primitives only.
  - Main loop: `loop(now)` uses `requestAnimationFrame`, clamps `dt` to 0.05 s, and calls `update` then `draw` only while running and not paused.

## Gameplay facts worth knowing before editing

- Canvas logical size is `BASE_W × BASE_H` = 480 × 720, scaled by `resize()`.
- Three difficulties (`easy`, `normal`, `hard`) set spawn rate, enemy speed, enemy fire chance, starting lives and bombs, and a boss HP multiplier.
- A boss spawns once `KILLS_PER_STAGE` (18) kills are reached in a stage. Bosses are picked from `BOSSES`, and the background theme comes from `THEMES`.
- Power-ups: `life`, `bomb`, and `weapon`. The weapon power-up upgrades the current weapon up to level 3, then switches between `vulcan` and `laser`.
- Score multiplier is chain-based (`addScore`, `breakChain`): `1 + min(9, floor(chain / 5))`, so it caps at ×10.
- Persisted state in `localStorage` (best score, mute, difficulty, reduced-motion preference) is read and written directly, with no try/catch. If you add storage access, guard it so private-browsing or blocked-storage cases don't throw.

## Controls (for manual testing)

- Keyboard: Arrows/WASD move, Space fires, X or Shift uses a bomb, P or Esc pauses.
- Mouse: move to steer, click to fire.
- Touch: drag left side to fly, FIRE and BOMB buttons.

## Conventions

- Keep everything in `index.html` unless the user asks for a split. Preserve the single-file, no-dependency design.
- Keep the IIFE wrapper and `'use strict'`. Add new tuning values to the existing tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`) rather than hard-coding magic numbers in logic.
- Match the existing style: 2-space indentation, single quotes in JS, `const`/`let`, arrow functions for callbacks, and short helper functions.
- Respect `reducedMotion` for any new screen shake, flash, or particle effects, and keep the touch controls working when adding UI.
- Keep new DOM element IDs unique and consistent with the existing naming (camelCase).
- Do not use external CDNs, fonts, or assets unless the user asks; the game currently works fully offline from a single file.

## Verifying changes

No automated tests exist. After editing gameplay or rendering code:

1. Open `index.html` in a browser (or use the pre-installed Playwright Chromium) and confirm the page loads with no console errors.
2. Start a run, play through a few kills, pause/resume, use a bomb, and trigger at least one power-up.
3. For boss changes, reach a boss (or temporarily lower `KILLS_PER_STAGE` locally, without committing) and confirm the HP bar and attack patterns work.
4. Check a narrow mobile viewport, since layout and touch controls are part of the game.

## Git

- Development branch for this work: `claude/gifted-tesla-dybyv3`. Push there with `git push -u origin <branch>`.
- Write commit messages that describe the gameplay or code change in the imperative mood.
