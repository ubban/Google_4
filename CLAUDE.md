# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small static web project. Its only real content is **Sky Fighter**, a
Raiden-style vertical shoot-'em-up written as a single self-contained HTML5 canvas page.

| File        | Purpose                                                                 |
|-------------|-------------------------------------------------------------------------|
| `index.html`| The entire game: markup, CSS (`<style>`), and JavaScript (`<script>`).  |
| `README.md` | Placeholder title only.                                                 |
| `CLAUDE.md` | This file.                                                              |

There is no build step, no package manager, no bundler, no test suite, and no
dependencies. Nothing is fetched from a CDN. Do not introduce any of these unless the
user asks for them.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server,
for example:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000/
```

## Code layout inside `index.html`

- **`<head>`**: meta tags (viewport is locked to `user-scalable=no`, `viewport-fit=cover`),
  a data-URI SVG favicon, and an inline `<style>` block.
- **CSS**: colors and layout for the canvas, the pill-style HUD, the glassmorphic
  overlay card, touch controls (joystick, fire, bomb), and a `.reduced-motion` class.
- **`<body>`**: `#container` wrapping `#gameCanvas`, the HUD elements, the overlay
  (title, difficulty buttons, stats), touch controls, and a `#srLive` ARIA live region.
- **`<script>`**: one IIFE (`'use strict'`) containing all game logic. Sections, in order:
  1. DOM lookups and `STORAGE_*` localStorage keys (`skyfighter.*`).
  2. `announce()` for screen-reader messages and `trackPerf()` adaptive quality.
  3. Tuning tables: `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES`, `ENEMY_TYPES`, `BOSSES`,
     and `BOSS_PATTERNS` (further down).
  4. Audio: `ensureAudio()`, `beep()`, `noiseBurst()`, and `EXPLODE_SFX`, built on the
     Web Audio API.
  5. HUD and effects: `renderHearts`, `renderBombs`, `flashHit`, `showComboPop`,
     `showStageBanner`, `screenShake`.
  6. Input: `keydown`/`keyup` handlers, pointer and touch joystick, fire and bomb buttons.
  7. Game state: `resetGame()`, `update(dt)`, `spawnEnemy`, `spawnBoss`,
     `maybeSpawnPowerUp`, `applyPowerUp`, `fireWeapon`, `useBomb`, `addScore`, `breakChain`.
  8. Bosses: `updateBoss`, `killBoss`, and the `fire*` pattern helpers.
  9. Rendering: `draw()`, `drawPlane`, `drawBossShip`, `drawClouds`.
  10. Loop: `loop(now)` driven by `requestAnimationFrame`, with `dt` clamped to 50 ms.

## Game controls (for reference when editing input code)

- Move: arrow keys or WASD, the mouse (move to steer), or the on-screen joystick on touch devices.
- Fire: hold Space or click the mouse, or the fire button on touch devices.
- Smart bomb: `X`, `Shift`, or the bomb button. Bombs are limited per difficulty.
- Pause: `P` or `Escape`.
- Mouse and touch pointer positions are mapped through `canvasPointFromEvent`.

## Conventions to keep

- **Keep it one file.** Game logic, styles, and markup stay in `index.html` unless the
  user asks for a split. Do not add a framework, a build tool, or new npm dependencies.
- **Coordinate space.** The game logic uses a fixed `BASE_W = 480` by `BASE_H = 720`
  coordinate system. `resize()` scales the canvas to fit the viewport. Keep new
  gameplay code in base coordinates and never read the CSS pixel size directly.
- **Time-based updates.** Movement and timers use `dt` in seconds, not frame counts.
  Keep that pattern so the game plays the same at any frame rate.
- **Persistence keys.** Use the `skyfighter.` prefix for every new localStorage key, and
  declare the key as a `STORAGE_*` constant next to the others. Wrap new storage access in
  try/catch if you add it, because storage can be blocked in private windows.
- **Accessibility.** Respect the reduced-motion setting (`reducedMotion`). Announce
  important state changes through `announce()` so they reach `#srLive`.
- **Audio** starts only after a user gesture. Call `ensureAudio()` from input handlers
  before playing sound, and do not autoplay.
- **Tuning changes** belong in the constant tables (`DIFFICULTIES`, `ENEMY_TYPES`,
  `BOSSES`, `THEMES`) rather than being hard-coded in the update logic.
- **Keep the mobile layout working.** Touch targets, safe-area insets, and
  `touch-action: none` on the canvas and controls are deliberate. Check phone-width
  layouts after CSS changes.
- Preserve the existing 2-space indentation and single-quoted JS strings used in the file.

## Verifying changes

There are no automated tests. For any gameplay or UI change:

1. Open `index.html` in a browser (or run a static server) and check the console for errors.
2. Play through at least one stage, including a boss fight, on the `normal` difficulty.
3. Check pause (`P`/`Escape`), game over, and the high-score save across a page reload.
4. For layout changes, test a narrow (phone-width) viewport as well as desktop.

If a headless browser is needed, Playwright with the pre-installed Chromium works, but
do not install Playwright again if it is already present.

## Git and commits

- Default working branch for automated sessions: `claude/gifted-tesla-1dv2ko`. Do not
  push to other branches without explicit permission.
- Do not create pull requests unless the user explicitly asks for one.
- Commit messages in this repo are short imperative summaries followed by an optional
  bulleted body describing user-visible changes (see the commit `c4dc8f6`).
- Do not commit secrets or local environment files.
