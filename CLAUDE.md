# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small, dependency-free browser game: **Sky Fighter**, a Raiden-style vertical shoot-'em-up. The entire game is a single self-contained file:

- `index.html` (~1,670 lines) — inline `<style>`, markup, and one `<script>` block (an IIFE with `'use strict'`).
- `README.md` — a one-line title only.

There is no build step, no package manager, no bundler, no test suite, and no linter configured. Nothing needs to be installed.

## Running and verifying

- Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`).
- Verify changes by playing the game in a browser. There are no automated tests, so say so explicitly if you could not exercise a change in a browser.
- Syntax-check the inline script after edits, for example by extracting the `<script>` block and running `node --check` on it.

## Code layout inside `index.html`

The script is organized into commented sections, roughly in this order:

1. **DOM references and storage keys** — `STORAGE_BEST`, `STORAGE_MUTE`, `STORAGE_DIFF`, `STORAGE_REDUCED` (all `skyfighter.*` in `localStorage`).
2. **Adaptive performance** — `trackPerf()` samples frame time and steps a `quality` level (0 full / 1 medium / 2 low).
3. **Config tables** — `DIFFICULTIES` (easy / normal / hard: spawn rates, enemy speed, shoot chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE` (18), `THEMES` (sky palettes cycled per stage), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six boss designs, cycled by stage).
4. **Audio** — `ensureAudio()`, `beep()`, `noiseBurst()`, and an `sfx` object. Audio is created lazily on the first user gesture.
5. **HUD and feedback** — hearts, bombs, combo pops, stage banner, screen shake, hit/bomb flashes, `announce()` for screen-reader live text.
6. **Canvas sizing** — `BASE_W = 480`, `BASE_H = 720`; `resize()` scales the canvas to fit the window (capped at 1.6×).
7. **Input** — keyboard (`keys`), touch joystick and FIRE/BOMB buttons, and mouse steering/firing on the canvas.
8. **Game state and logic** — `resetGame()`, `update(dt)`, `fireWeapon()`, `useBomb()`, `applyPowerUp()`, spawning helpers, `loseLife()`, `endGame()`, `togglePause()`.
9. **Bosses** — `spawnBoss()`, `updateBoss(dt)`, `killBoss()`, and `BOSS_PATTERNS` (radial, spread, spiral, cross, homing, double-ring bullet patterns).
10. **Rendering** — `drawPlane()`, `drawBossShip()`, `drawClouds()`, `draw()`.
11. **Main loop and start** — `loop(now)` is driven by `requestAnimationFrame`; `dt` is clamped to 50 ms. The IIFE ends by starting the loop.

Global state is kept in `let` variables inside the IIFE (e.g. `score`, `stage`, `kills`, `player`, `bullets`, `running`, `paused`, `gameOver`). Keep new code inside the IIFE; do not add globals.

## Game rules worth knowing

- Stage progression: a stage ends after `KILLS_PER_STAGE` kills, then a boss spawns. Boss HP is `(70 + stage × 35) × design.hpMul × difficulty.bossHpMul`. Bosses cycle through `BOSSES` by `(stage - 1) % BOSSES.length`.
- Enemy types unlock by `minStage` (tanks from stage 2).
- Weapons: `vulcan` (spread shots, wider at higher levels) and `laser` (paired/triple lanes, pierce). Weapon level rises with power-ups.
- Score multiplier and combo chain are tracked with `addScore()` and `breakChain()`.
- Best score is saved to `localStorage` only when a game ends with a new high score (`endGame()`).

## Conventions

- **Single file.** Keep the game in `index.html` unless the user asks for a split. Do not introduce a build tool, framework, or npm dependency without asking.
- **Plain JavaScript, ES2015+.** Match the existing style: 2-space indentation, single quotes, `const`/`let`, arrow functions for callbacks, section banners as `// ---------- Name ----------`.
- **Tune through the config tables.** Balance changes (speeds, HP, spawn rates, scores) belong in `DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, and the constants above rather than scattered magic numbers.
- **Accessibility and motion.** Respect the reduced-motion setting (`reducedMotion`, the `body.reduced-motion` class, and the `prefers-reduced-motion` media query). New visual effects that shake, flash, or pulse should be gated by it. Announce important state changes through `announce()`.
- **Mobile.** The UI must work with touch: keep the joystick and FIRE/BOMB controls usable, and keep the layout within the viewport (`touch-action: none` is set on the page; do not add page scrolling).
- **Persisted state.** Only use the four existing `skyfighter.*` localStorage keys unless you add a new one and document it here. Wrap storage access so the game still runs if storage is unavailable.
- **No external assets.** Graphics are drawn on canvas and sound is synthesized with the Web Audio API. Do not add remote images, fonts, or scripts without asking.

## Git

- Development branch for this work: `claude/gifted-tesla-083dwc`. Commit and push there; do not push to other branches without explicit permission.
- Do not create a pull request unless the user asks for one.
- Keep commits focused. Describe gameplay changes in terms of player-visible behavior (e.g. "Make stage 2 tanks slower").
