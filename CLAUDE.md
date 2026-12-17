# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small static web project. Its only real content is **Sky Fighter**, a
Raiden-style vertical shoot-'em-up written as a single-page HTML5 canvas game.

| File | Purpose |
| --- | --- |
| `index.html` | The entire game: markup, CSS, and JavaScript in one file (~1,670 lines). |
| `README.md` | One-line placeholder. Not documentation. |
| `CLAUDE.md` | This file. |

There is no build step, no package manager, no bundler, no test suite, and no
linter configuration. Do not introduce any of these without being asked.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static
server (for example `python3 -m http.server`) and visit it. No install is needed.

## Code layout inside `index.html`

- **`<head>`**: meta tags (viewport, theme colour), an inline SVG favicon, and
  an inline `<style>` block. All styling is inline; there are no external
  stylesheets or fonts.
- **`<body>`**: a `<canvas id="gameCanvas">` plus DOM overlays for the HUD (score,
  best, multiplier, weapon, hearts, bombs, stage banner, combo pop, boss bar),
  the start/game-over overlay, touch controls (joystick, fire, bomb), and an
  `aria-live` region (`srLive`) for screen readers.
- **`<script>`**: one IIFE with `'use strict'`. Nothing is exposed on `window`.
  Roughly in order:
  1. DOM lookups and `STORAGE_*` key constants (`localStorage`).
  2. Audio: a lazily created `AudioContext`, with `beep()` and `noiseBurst()`
     for synthesized sound effects. `ensureAudio()` must run from a user gesture.
  3. HUD helpers and visual effects: `renderHearts`, `renderBombs`,
     `flashHit`, `screenShake`, `showComboPop`, `showStageBanner`.
  4. Input: keyboard (`keys` map), a virtual joystick and buttons for touch,
     and mouse on the canvas.
  5. Game data tables: `DIFFICULTIES`, `THEMES` (per-stage sky palettes),
     `ENEMY_TYPES`, `BOSSES`, plus `KILLS_PER_STAGE`.
  6. Game state and lifecycle: `resetGame`, `update(dt)`, `draw()`, `loop(now)`,
     `loseLife`, `endGame`, `togglePause`, `useBomb`, `fireWeapon`.
  7. Spawning and combat: `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`,
     `applyPowerUp`, `addScore`/`breakChain` (kill-chain multiplier), and the
     boss attack patterns (`fireRadial`, `fireAimedSpread`, `fireColumns`,
     `fireSpiralBurst`, `fireCross`, `fireHomingSeeded`, `fireDoubleRing`).
  8. Rendering: `drawPlane`, `drawBossShip`, `drawClouds`, and the main `draw()`.
  9. Adaptive quality: `trackPerf(dt)` lowers or raises a `quality` level when
     the average frame time drifts.

### Persisted settings

These `localStorage` keys are the only persistence. Keep the names stable,
because changing them silently resets players' saved data.

| Key | Holds |
| --- | --- |
| `skyfighter.bestScore` | High score (number). |
| `skyfighter.muted` | `'1'` when sound is muted. |
| `skyfighter.difficulty` | `easy`, `normal`, or `hard`. |
| `skyfighter.reducedMotion` | `'1'` or `'0'`. Defaults to the OS `prefers-reduced-motion` setting. |

All reads and writes of `localStorage` should tolerate it being unavailable
(for example in private browsing).

## Controls

- **Move**: Arrow keys or WASD.
- **Fire**: Space (hold), or the fire button on touch.
- **Bomb**: X or Shift. Clears the screen and damages bosses. Limited per run.
- **Pause**: P or Escape.
- **Touch**: a floating joystick on the left, with fire and bomb buttons.

## Game rules worth knowing

- Difficulty changes enemy spawn rate, enemy speed, enemy fire chance, starting
  lives and bombs, and boss HP multiplier.
- Each stage has `KILLS_PER_STAGE` (18) kills, then a boss fight. The boss
  presents a health bar, and each stage picks a boss from `BOSSES` and a sky
  theme from `THEMES`.
- Weapons (Vulcan and Laser) have three power levels, raised by power-ups.
- The kill-chain multiplier builds with consecutive kills and resets on a break.
- Frame time is clamped (`dt` capped at 0.05 s), so long pauses in the tab do
  not teleport entities.

## Conventions

- **Single file.** Keep the game in `index.html` unless the user asks for a split.
  Do not add external CDN scripts or fonts; the page is self-contained.
- **No dependencies.** Use plain browser JavaScript (ES2017+ is already in use).
  Do not add a framework or build tool.
- **Style.** Match the existing code: 2-space indentation, single quotes in JS,
  `const`/`let` (no `var`), arrow functions for callbacks, and the `'use strict'`
  IIFE wrapper.
- **Tuning values** live in the data tables (`DIFFICULTIES`, `ENEMY_TYPES`,
  `BOSSES`, `THEMES`). Prefer changing those over hard-coding numbers in logic.
- **Accessibility.** Preserve the `aria-live` announcements, the reduced-motion
  toggle, and keyboard controls when changing UI.
- **Mobile.** The layout must keep working at phone width with touch controls.
  Test any HUD or layout change at a small viewport.

## Verifying changes

There is no automated test suite. For gameplay or rendering changes:

1. Open the game in a browser and start a run.
2. Check the affected path: movement, firing, a bomb, a power-up, a stage
   transition, and the boss fight, as relevant to the change.
3. Confirm the console shows no errors.
4. For layout changes, check a narrow (phone-width) viewport as well as desktop.

Say in your summary when a check was not run.

## Git

- Development branch for this work: `claude/gifted-tesla-tlsts8`. Commit and push
  there, and do not push to other branches without explicit permission.
- Write short, imperative commit subjects. Recent history uses descriptive
  subjects with a body explaining the change.
- Do not open a pull request unless the user asks for one.
