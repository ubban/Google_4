# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small, dependency-free front-end project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-'em-up rendered on an HTML5 `<canvas>`, shipped as a single self-contained file:

- `index.html` (~1,670 lines): all markup, CSS (`<style>` block, starting around line 10), and JavaScript (`<script>` block, starting around line 422).
- `README.md`: placeholder only.

There is no build step, package manager, test suite, or linter configured. Do not add one unless asked.

## Running and verifying

- Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`).
- Verify gameplay changes by actually running the game (start screen, a stage, a boss, game over). Syntax checks alone are not enough for canvas and timing code.
- For headless checks, Playwright with the pre-installed Chromium works; do not reinstall Playwright.

## Code layout inside `index.html`

The script is one IIFE (`(function () { … })();`) containing plain functions and closure-level state. Major sections, in source order:

- **DOM references** (`getElementById` calls, around lines 440–470).
- **Storage keys**: `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`. Changing a key orphans players' saved data, so treat renames as breaking.
- **Adaptive performance** (`trackPerf`): averages frame time over 45 frames and steps a `quality` level (0 full, 1 medium, 2 low).
- **`DIFFICULTIES`**: `easy`, `normal`, `hard`. Each sets spawn timing, enemy speed, shoot chance, lives, bombs, and boss HP multiplier. Balance changes belong here rather than in the update loop.
- **`KILLS_PER_STAGE`** (18) and **`THEMES`** (six stage palettes, cycled per stage).
- **Audio**: a Web Audio synth (`ensureAudio`, `beep`, `noiseBurst`, and an `sfx` object). No audio files are loaded. Audio starts only after a user gesture.
- **Input**: keyboard (`keys` map, `keydown`/`keyup`), a touch joystick and fire/bomb buttons for mobile, and mouse/pointer control on the canvas. Optional motion controls are wired through `motionBtn`.
- **Game state and flow**: `resetGame`, `update(dt)`, `draw()`, `loop(now)`, `loseLife`, `endGame`, `togglePause`. `update(dt)` advances game logic each frame; `draw` is render-only and must not mutate game state.
- **Weapons and bombs**: `fireWeapon` (Vulcan/Laser, three power levels), `useBomb`, `applyPowerUp`.
- **Enemies and bosses**: `spawnEnemy`, `spawnBoss`, `updateBoss`, `killBoss`, plus boss attack patterns (`fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`, `fireCross`, `fireHomingSeeded`, `fireDoubleRing`).
- **Drawing helpers**: `drawPlane`, `drawBossShip`, `drawClouds`, and the parallax background.
- **HUD and feedback**: `renderHearts`, `renderBombs`, `showComboPop`, `showStageBanner`, `screenShake`, `flashHit`, `flashBomb`, and the `announce` helper for screen readers (`#srLive`, `aria-live`).

## Conventions

- **Keep it a single file** unless the user asks for a split. Styles and script stay inline with the HTML.
- **No external dependencies or CDN links.** The game must run offline from a single file.
- **Respect the existing names and constants.** Use the `DIFFICULTIES` and `KILLS_PER_STAGE` tables for tuning and the `STORAGE_*` constants for persistence.
- **Accessibility**: honor `prefers-reduced-motion` (via `reducedMotion`) when adding screen shake, flashes, or other motion effects. Announce important state changes through `announce()`.
- **Mobile**: keep touch targets and the joystick working. Check layout at phone width after changing HUD or overlay CSS.
- **Keep `update` and `draw` separate.** Physics, spawning, and scoring go in `update`; rendering only in `draw`.

## Git and workflow

- Default development branch for this environment: `claude/gifted-tesla-4sjx6v`. Commit and push there.
- Do not open a pull request unless the user explicitly asks for one.
- Keep commits focused. The existing history uses descriptive subject lines plus a bulleted body.
