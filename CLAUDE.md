# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small, self-contained front-end project. It contains one game, **Sky Fighter**, a Raiden-style vertical shoot-em-up built as a single-page HTML5 canvas app.

| File | Purpose |
| --- | --- |
| `index.html` | The entire game: markup, CSS (`<style>`, ~lines 10–361), canvas/HUD/overlay markup (~lines 362–421), and all game logic (`<script>`, ~lines 422–end). |
| `README.md` | Placeholder title only. |
| `CLAUDE.md` | This file. |

There is no build step, no package manager, no bundler, no framework, and no test suite. Nothing needs to be installed.

## Running and testing

- **Run:** open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`).
- **Test:** there is no automated test suite. Verify changes by loading the page and playing it. For headless checks, Playwright with the pre-installed Chromium works well (see the environment notes for the browser path).
- **Lint/format:** none configured. Keep the existing style (2-space indent, single quotes in JS, `const`/`let`, `'use strict'` inside the IIFE).

## Architecture of `index.html`

The game script is one IIFE (`(function () { 'use strict'; ... })();`). Everything is private to it; nothing is exported to `window`.

Major sections, in the order they appear in the script:

1. **DOM references** — `getElementById` lookups for every HUD, overlay, and touch-control element.
2. **Storage keys and persistence** — `skyfighter.*` keys in `localStorage` for best score, mute, difficulty, and reduced-motion. Read at startup, written on change.
3. **Accessibility helpers** — `announce()` writes to the `#srLive` live region; `trackPerf()` monitors frame time.
4. **Tuning tables** — `DIFFICULTIES` (spawn rates, enemy speed, shoot chance, starting lives/bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes and names), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six boss designs), `BOSS_PATTERNS` (bullet patterns).
5. **Audio** — a lazily created `AudioContext` (`ensureAudio()`), with `beep()` and `noiseBurst()` synthesizers. Audio starts only after a user gesture.
6. **HUD effects** — `renderHearts`, `renderBombs`, `flashHit`, `flashBomb`, `showComboPop`, `showStageBanner`, `screenShake`.
7. **Input** — keyboard (`keys` map keyed by `e.code`), mouse/pointer steering and click-to-fire via `canvasPointFromEvent`, and a touch joystick plus FIRE/BOMB buttons.
8. **Game state** — `resetGame()` initialises all state. `resize()` scales the canvas to the `BASE_W` × `BASE_H` (480 × 720) logical playfield.
9. **Simulation** — `update(dt)` advances the world: movement, firing (`fireWeapon`), spawning (`spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`), collisions (`rectsOverlap`), scoring (`addScore`, kill-chain multiplier via `breakChain`), bombs (`useBomb`), and power-ups (`applyPowerUp`).
10. **Bosses** — `updateBoss`, `killBoss`, and the pattern helpers (`fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`, `fireCross`, `fireHomingSeeded`, `fireDoubleRing`).
11. **Life and flow** — `loseLife()`, `endGame()` (saves best score), `togglePause()`.
12. **Rendering** — `draw()` renders the frame; `drawPlane`, `drawBossShip`, and `drawClouds` are the sprite/background helpers. There are no image assets; everything is drawn with canvas primitives.
13. **Main loop** — `loop(now)` clamps `dt` to 50 ms, calls `update` and `draw` when running and not paused, then re-queues itself with `requestAnimationFrame`.

### Controls (keep the hint text in sync)

- Keyboard: Arrows / WASD move, Space fire, X or Shift bomb, P or Esc pause.
- Mouse: move to steer, click to fire.
- Touch: drag left zone to fly, tap FIRE, tap BOMB.

The on-screen hint lives in `#controlsHint` in the markup. If you change a binding, update that text and the `keydown` handler together.

## Conventions and guidelines

- **Single file.** Keep the game in `index.html` unless the user asks for a split. Do not introduce a build step or dependencies without a clear reason.
- **Game-feel constants belong in the tuning tables** (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`), not scattered as magic numbers in logic.
- **Persist with the `skyfighter.` prefix.** Any new stored setting should use a new `STORAGE_*` constant following the same naming.
- **Respect reduced motion.** Effects such as screen shake, flashes, and vignette pulses must check `reducedMotion` (toggle: `#motionBtn`).
- **Respect mute.** Every sound must go through the existing synth helpers so `muted` is honoured.
- **Pause-safe.** Anything time-based should use `dt` from the loop, so pausing and tab switches don't cause jumps.
- **Mobile and desktop.** Test both input paths when touching controls, the canvas-point mapping, or the layout. The `resize()` function handles scaling.
- **Accessibility.** Announce significant state changes (stage clear, game over, new best) through `announce()`.
- **Keep the HTML valid and self-contained.** No external scripts, fonts, or images unless the user explicitly asks for them.

## Git workflow

- Development branch for this work: `claude/gifted-tesla-h2tam5`. Default branch: `main`.
- Commit messages in this repo use a short imperative subject line, followed by a body of bullet-style paragraphs describing the change (see `git log`).
- Do not push to other branches without explicit permission, and do not open a pull request unless asked.

## When making changes

1. Read the relevant section of `index.html` before editing; the file is large, so use line-range reads.
2. Make the smallest change that meets the request.
3. Load the page in a browser (or headless Chromium) and confirm there are no console errors and that the affected behaviour works on both keyboard and touch paths.
4. Update this file if you change the architecture, controls, storage keys, or the section layout above.
