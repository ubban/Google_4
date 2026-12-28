# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

A small, dependency-free browser game, **Sky Fighter**: a Raiden-style vertical shoot-'em-up. The whole game is a single self-contained file, `index.html`, with inline CSS and one inline `<script>` IIFE. There is no build step, no package manager, no test suite, and no external assets.

| Path | Purpose |
| --- | --- |
| `index.html` | The entire game (~1,670 lines): markup, CSS, and JavaScript. |
| `README.md` | Minimal project readme. |
| `CLAUDE.md` | This file. |

To run it, open `index.html` in a browser. Nothing needs to be installed.

## Layout of `index.html`

1. **`<head>` / `<style>`** (lines ~1–420): meta tags, viewport lock for mobile, and all CSS. Includes a `body.reduced-motion` class that turns off most animation.
2. **Markup** (lines ~360–420): a `<canvas id="gameCanvas">`, HUD elements (score, best, multiplier, weapon, hearts, bombs, boss bar), a start/pause/game-over overlay (`#overlay`), touch controls (`#touchControls`: joystick, FIRE, BOMB), mute/motion/pause buttons, and a hidden `aria-live` region (`#srLive`) for screen-reader announcements.
3. **Script** (lines ~422–1669): one `(function () { 'use strict'; ... })();` closure. Nothing is exposed globally.

### Key sections inside the script

- **Config tables** (top of script): `DIFFICULTIES` (easy / normal / hard: spawn rates, enemy speed, shoot chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE` (18), `THEMES` (six sky palettes, one per stage, cycling), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six bosses, one per stage).
- **Persistence**: `localStorage` keys `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`. Reads are at startup; writes happen on change and on new high score.
- **Audio**: a lazily created `AudioContext` (`ensureAudio`) with synthesized sound: `beep()` for tones and `noiseBurst()` for noise. No audio files.
- **Adaptive quality** (`trackPerf`): tracks a rolling average of frame time over 45 frames and steps a `quality` level (0 full, 1 medium, 2 low) to reduce effects when the frame rate drops.
- **Input** (`// ---------- Input ----------`): keyboard listeners on `window`, mouse steering and fire on the canvas, touch joystick and buttons, and a `keys` map keyed by `KeyboardEvent.code`.
- **Game state and simulation**: `resetGame`, `update(dt)`, `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, `applyPowerUp`, `fireWeapon`, `useBomb`, `addScore`/`breakChain` (combo multiplier), `loseLife`, `endGame`, `togglePause`.
- **Boss patterns**: `BOSS_PATTERNS` is an array of bullet-pattern functions (`fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`, `fireCross`, `fireHomingSeeded`, `fireDoubleRing`), driven by `updateBoss`. `killBoss` advances the stage.
- **Rendering**: `draw()` renders everything to the canvas each frame. Helpers: `drawPlane`, `drawBossShip`, `drawClouds`. `screenShake` is applied in the loop.
- **Main loop**: `loop(now)` clamps `dt` to 50 ms, runs `update` and `draw` only when running and not paused, and calls `requestAnimationFrame`.
- **Canvas sizing**: logical size is `BASE_W` × `BASE_H` = 480 × 720, scaled by `resize()` to fit the viewport.

### Controls (from the in-game hint)

- Mouse: move to steer, click to fire.
- Keyboard: arrows or WASD to move, Space to fire, X or Shift for bomb, P or Esc to pause.
- Touch: drag left side to fly, tap FIRE, tap BOMB.

## Conventions

- **Keep it a single file** unless the user asks for a split. Don't introduce a bundler, framework, or npm dependencies without an explicit request.
- **Keep the IIFE and `'use strict'`.** Helpers are module-private by design.
- **Config first.** Tune gameplay by editing the tables at the top of the script (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`, `KILLS_PER_STAGE`) rather than hard-coding numbers in the update or draw code.
- **Respect the accessibility hooks.** Any new visual effect should honor `reducedMotion` / `body.reduced-motion`. Announce important state changes through `announce()` so they reach `#srLive`.
- **Respect performance.** Per-frame code runs in `update`/`draw`. Before adding effects, check whether the adaptive `quality` level should gate them.
- **Preserve storage keys.** Renaming a `skyfighter.*` key silently resets players' saved settings and best score; only do it deliberately and mention it.
- **Mobile first-class.** Touch controls, the viewport lock, and `resize()` scaling are part of the product. Verify touch-path changes as well as keyboard/mouse.

## Verifying changes

There is no automated test suite or linter. To verify a change:

1. Open `index.html` in a browser (or serve the directory with any static server).
2. Play through at least one stage on each difficulty if you touched balance code.
3. Check pause (P / Esc), game over, and the best-score update.
4. For UI or input changes, check both keyboard and touch layouts, and toggle mute and reduced motion.
5. Confirm there are no console errors.

A quick syntax check of the inline script is also useful, for example by extracting the `<script>` body into a temp file and running `node --check` on it.

## Git

- Development branch for this work: `claude/gifted-tesla-x2ria6`.
- Commit messages: short imperative subject line, optional body explaining *why*.
- Don't open pull requests unless asked.
