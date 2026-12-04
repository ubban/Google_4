# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small static web project. Its only app is **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in the browser on a single HTML5 canvas.

- `index.html` (~1,670 lines) is the entire game: inline `<style>`, markup, and one inline `<script>` wrapped in an IIFE with `'use strict'`.
- `README.md` is a placeholder with no setup instructions.
- There is no build step, no package manager, no bundler, and no test suite. Do not add `package.json`, a framework, or a build pipeline unless the user asks.

## Running the game

Open `index.html` directly in a browser, or serve the folder with any static server, for example:

```bash
python3 -m http.server 8000
```

## Code layout inside `index.html`

- **Styles**: a `<style>` block in `<head>`. Dark color scheme (`color-scheme: dark`). Fixed-position HUD and overlay elements use `pointer-events: none` where they should not block the canvas.
- **Markup**: `#container` wraps `<canvas id="gameCanvas">`, the HUD (`#hud`, score, best, multiplier, weapon, hearts, bombs), the overlay card (`#overlay`, start/pause/game-over), the boss bar, and the touch controls (`#touchControls`: joystick, FIRE, BOMB).
- **Script**: one IIFE. Top-level sections, in rough order:
  - `STORAGE_*` keys and `localStorage` persistence (best score, mute, difficulty, reduced motion).
  - Audio: a lazily created `AudioContext` (`ensureAudio`) with `beep` and `noiseBurst` helpers. Audio starts only after a user gesture.
  - Tuning tables: `DIFFICULTIES` (easy/normal/hard), `THEMES` (six sky palettes, one per stage), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six bosses), `KILLS_PER_STAGE` (18).
  - Input: keyboard (`keys` map), mouse, and touch (joystick and buttons). Handlers are attached on `window` or on the control elements.
  - Game objects and logic: `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, `fireWeapon`, `useBomb`, `update(dt)`, `applyPowerUp`, `BOSS_PATTERNS` (bullet-pattern functions), `updateBoss`, `killBoss`, `loseLife`, `endGame`, `togglePause`.
  - Rendering: `draw()` and its helpers (`drawPlane`, `drawBossShip`, `drawClouds`). Rendering reads game state and does not change it.
  - Main loop: `loop(now)` drives `update` and `draw` with a delta-time value.

Keep new code inside the existing IIFE. Do not add globals.

## Gameplay rules to preserve

- **Controls.** Mouse: move to steer, click to fire. Arrows or WASD: move. Space: fire. X or Shift: bomb. P or Esc: pause. Touch: drag left side to fly, tap FIRE, tap BOMB. Keep the on-screen hint (`#controlsHint`) in sync with any control change.
- **Difficulty.** Three presets. Each sets spawn rate, enemy speed, enemy fire chance, starting lives, starting bombs, and a boss HP multiplier. When tuning one preset, check that the other two still form a sensible progression.
- **Stages.** After `KILLS_PER_STAGE` (18) kills, a boss spawns about 1.2 s later. Defeating the boss increments `stage`. Stage themes cycle through `THEMES` by `(stage - 1) % THEMES.length`, and bosses cycle through `BOSSES` the same way.
- **Scoring.** Kills add score through a kill-chain multiplier. `breakChain()` resets it, and it is also called when the player loses a life.
- **Lives and bombs.** `loseLife()` ignores hits during the 1.5 s invulnerability window (`player.invuln`). Bombs clear the screen and damage bosses.
- **Persistence.** The best score and settings are stored under `skyfighter.*` keys in `localStorage`. Every read and write must tolerate storage being unavailable, such as in private browsing.
- **Accessibility.** Respect `prefers-reduced-motion` (it sets the default for `reducedMotion`, which the user can toggle). Keep the `srLive` live region updated for important announcements.

## Conventions

- Plain HTML, CSS, and JavaScript (ES2017 or later). No TypeScript, no transpilation, no external libraries. Use only the Web APIs already in use: canvas 2D, Web Audio, Pointer/Touch events, `localStorage`.
- Use `const` by default and `let` when reassignment is needed. Do not use `var`.
- Keep the existing naming style: `camelCase` for functions and variables, `UPPER_SNAKE_CASE` for tuning constants and storage keys, `skyfighter.` prefix for storage keys.
- Balance changes belong in the tuning tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `BOSS_PATTERNS`, `THEMES`) rather than hard-coded in logic.
- Game logic must use the `dt` delta-time value. Do not tie speeds to frame counts.
- Canvas size: `resize()` scales the canvas to the viewport from the logical size `BASE_W × BASE_H` (480 × 720). Convert pointer and touch input to logical coordinates with `canvasPointFromEvent`.
- Mobile first: the layout must work at phone widths. The page disables pinch zoom and uses `touch-action: none` on the game.

## Working in this repo

- Default development branch: `claude/gifted-tesla-g8hjtb`. Commit and push there unless the user says otherwise.
- Before committing, open the game in a browser (or run it with a headless browser) and check that it loads with no console errors, that the title overlay appears, and that a round can start and end.
- Commit messages should be short and imperative, with a body that explains the why when it isn't obvious.
- Do not commit local-only files or secrets. Do not create pull requests unless the user asks.

## Notes for future changes

- Because everything lives in one file, keep edits focused. Avoid large unrelated reformatting of `index.html`, since it makes diffs hard to review.
- If the project grows beyond one game, split the CSS and JS into separate files and update this document to describe the new layout.
- Update this file when the controls, stages, difficulty model, or storage keys change.
