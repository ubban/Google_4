# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

**Sky Fighter** is a Raiden-style vertical shoot-'em-up that runs entirely in the browser.
The whole game is a single self-contained file, `index.html`: markup, CSS, and JavaScript live
together with no external dependencies, no bundler, and no build step.

Other files:

- `README.md` — minimal project readme (currently placeholder text).
- `CLAUDE.md` — this file.

## Running and testing

- **Run:** open `index.html` directly in a browser, or serve the directory with any static server.
- **Build:** none. Edit `index.html` and reload.
- **Tests:** there is no test suite or linter configured. Verify changes by playing the game in a
  browser (keyboard, mouse, and touch controls all exist; see below). When a change touches
  rendering or input, check it visually at a desktop and a mobile viewport.
- **Dependencies:** none. Do not add npm packages or CDN links without a clear reason.

## Code layout (`index.html`)

| Section | Approx. location | Contents |
| --- | --- | --- |
| `<head>` | lines 1–9 | Meta tags, title, inline SVG favicon |
| `<style>` | ~line 10 | All CSS, including HUD, overlays, and touch controls |
| Markup | ~line 363 | `<canvas id="gameCanvas">`, overlay, HUD, touch controls |
| `<script>` | ~line 422 | One IIFE (`'use strict'`) containing the entire game |

Inside the IIFE, the code is organized roughly as:

1. **DOM references** — `const xxxEl = document.getElementById(...)` at the top.
2. **Config constants** — `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes),
   `ENEMY_TYPES`, `BOSSES` (name, colors, HP multiplier).
3. **Persistence and settings** — `localStorage` keys prefixed `skyfighter.`:
   `bestScore`, `muted`, `difficulty`, `reducedMotion`.
4. **Audio** — `ensureAudio()`, `beep()`, `noiseBurst()`, and sound effects built on the Web Audio API.
5. **UI helpers** — HUD rendering (`renderHearts`, `renderBombs`), flashes, combo pops, stage banners,
   screen shake, and an `announce()` helper for screen readers.
6. **Input** — keyboard listeners on `window`, a virtual joystick and fire/bomb buttons for touch,
   and mouse handlers on the canvas.
7. **Game state** — `resetGame()`, `update(dt)`, spawning (`spawnEnemy`, `spawnBoss`,
   `maybeSpawnPowerUp`), collisions (`rectsOverlap`), scoring (`addScore`, combo chain via `breakChain`).
8. **Weapons and bosses** — `fireWeapon()`, `applyPowerUp()`, and boss attack patterns in
   `BOSS_PATTERNS` (radial, aimed spread, columns, spiral, cross, homing, double ring).
9. **Rendering** — `drawPlane`, `drawBossShip`, and the main draw loop on the 2D canvas context.
10. **Lifecycle** — `loseLife()`, `killBoss()`, `endGame()`, and a `startBtn` click handler that
    kicks things off.

The canvas uses a fixed logical resolution of **480 × 720** (`BASE_W`, `BASE_H`), scaled to fit
the viewport by `resize()`.

### Adaptive performance

`trackPerf(dt)` monitors frame time and adjusts effects. Keep it in mind before adding expensive
per-frame work (particles, gradients, extra draw passes). Respect the `reducedMotion` setting for any
new screen shake, flashes, or motion effects.

## Conventions

- **Keep it in one file.** New features go into `index.html` unless there is a strong reason to split
  them out, and any split would need a deliberate decision about loading.
- **Match the existing style:** two-space indentation, `const` by default, `let` when reassigned,
  arrow functions for callbacks, and small named helper functions.
- **Tune gameplay through the constants** (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`) rather
  than hard-coding numbers in logic.
- **Persist settings** through the existing `skyfighter.*` `localStorage` keys. Do not rename a key
  without a migration, because it would reset players' saved best score and settings.
- **Accessibility:** announce important state changes through `announce()` / the `srLive` region,
  keep controls reachable from the keyboard, and honor `reducedMotion`.
- **Mobile:** the page is designed for touch. Keep the viewport meta and touch-control layout working
  when changing the HUD or overlays.

## Git workflow

- Develop on the branch assigned to the session (currently `claude/gifted-tesla-489v6r`). Do not push
  to other branches without explicit permission.
- Commit only when asked to, and keep commits focused on one change.
- Do not open a pull request unless explicitly asked.
