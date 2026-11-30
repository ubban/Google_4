# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small, dependency-free browser game called **Sky Fighter**: a Raiden-style vertical shoot-'em-up. The whole game is one file, `index.html` (~1,670 lines), with inline CSS in `<style>` and inline JavaScript in a single `<script>` block wrapped in an IIFE.

- `README.md` — placeholder title only.
- `index.html` — the entire game (markup, styles, and logic).

There is no package manager, build step, bundler, test suite, or linter. Do not add one unless asked.

## Running and verifying

- Open `index.html` directly in a browser, or serve the folder with any static server (e.g. `python3 -m http.server`).
- There are no automated tests. Verify changes by playing the game in a browser: start a run, check the affected mechanic, and check the console for errors.
- Keep the game working on both desktop (keyboard/mouse) and touch devices. The touch controls are shown only when `isTouchDevice` is true (`#touchControls.enabled`), so test both when changing input or HUD code.

## Code layout inside `index.html`

Within the IIFE, the code is organized roughly in this order:

1. **Constants and config** — `STORAGE_*` keys (localStorage: `skyfighter.*`), `DIFFICULTIES` (spawn rates, enemy speed, shot chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes; cycled as stages advance), `ENEMY_TYPES` (`grunt`, `interceptor`, `tank`), and `BOSSES` (six boss designs with HP multipliers).
2. **Persistent settings** — best score, mute, difficulty, and reduced-motion flag, all loaded from `localStorage`.
3. **Audio** — a lazily created `AudioContext` (`ensureAudio`) and synthesized sound helpers (`beep`, `noiseBurst`). Sound effects are generated in code; there are no audio files.
4. **Feedback and UI helpers** — HUD rendering (`renderHearts`, `renderBombs`), flashes, combo pops, stage banners, screen shake, and an accessibility announcer (`announce` → `#srLive`).
5. **Layout and input** — `resize()` scales a fixed `BASE_W × BASE_H` (480×720) logical canvas to the window. Input covers keyboard (`keys` map), mouse (`canvasPointFromEvent`), and touch (virtual joystick, FIRE, and BOMB buttons).
6. **Game state and spawning** — state variables (score, lives, bombs, stage, chain/multiplier), `resetGame`, `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`.
7. **Update** — `update(dt)` handles movement, firing, collisions (`rectsOverlap`), enemy and bullet lifetimes, and power-up pickup. `updateBoss(dt)` drives boss behavior.
8. **Weapons and boss patterns** — `fireWeapon` and `applyPowerUp` control player weapon levels. `BOSS_PATTERNS` is an array of bullet-pattern functions (`fireRadial`, `fireAimedSpread`, `fireCross`, `fireSpiralBurst`, `fireHomingSeeded`, `fireDoubleRing`, etc.) that bosses cycle through.
9. **Game flow** — `loseLife`, `killBoss`, `endGame`, `togglePause`.
10. **Rendering** — `draw()` plus drawing helpers (`drawPlane`, `drawBossShip`, `drawClouds`). Rendering is pure canvas 2D.
11. **Main loop and wiring** — `trackPerf(dt)` adjusts a `quality` level (0 full / 1 medium / 2 low) from the average frame time over the last 45 frames: it steps down when slow and back up when fast. `loop(now)` caps `dt` at 0.05 s, runs `update` and `draw` only when `running && !paused`, and is kicked off with `requestAnimationFrame`.

## Conventions

- **Single file, no modules.** Keep new code in `index.html` unless the user asks for a split. Do not introduce `import`/`export`, npm dependencies, or external CDN scripts without asking.
- **Keep the IIFE and `'use strict'`.** Game state stays private to the IIFE; expose nothing on `window`.
- **Tuning lives in constants.** Put balance values (speeds, spawn rates, HP, scores, colors) in the existing config objects (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`) rather than hard-coding them in logic.
- **Match the existing style.** Two-space indentation, single quotes, `const`/`let` (no `var`), arrow functions for callbacks, and short comments only where the logic is not obvious.
- **Performance matters.** The loop runs every frame. Avoid allocating new objects or arrays in hot paths where a reused array or in-place removal will do; keep the existing reverse-index `splice` pattern when removing entries from `enemies`, `bullets`, `enemyBullets`, and `powerUps`. Respect the `quality` level when adding particles or effects.
- **Respect reduced motion.** Flash and pulse effects check the `reducedMotion` flag (see `flashHit`/`flashBomb`); new motion effects should do the same.
- **Persist only through the existing keys.** New persistent settings should use the `skyfighter.*` prefix and be read/written through `localStorage` with a sensible default.
- **Accessibility.** Announce meaningful state changes through `announce()` and keep the `aria-live` region and button `title`/labels up to date.

## Controls reference (for testing)

- Desktop: mouse to steer and click to fire; Arrows/WASD to move; Space to fire; X or Shift for bomb; P or Esc to pause.
- Touch: drag left side to fly; FIRE and BOMB buttons on the right.
- Mute, reduced-motion, and pause toggles are in the top bar.

## Git workflow

- Develop on the branch assigned for the session (currently `claude/gifted-tesla-4e9v4s`). Do not push to other branches without explicit permission.
- Do not open pull requests unless the user asks.
