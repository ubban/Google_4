# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a Raiden-style vertical shoot-'em-up built as a single-file HTML5 canvas game.

- `index.html` — the entire game: markup, CSS (`<style>`), and JavaScript (`<script>`). No build step, no dependencies, no bundler.
- `README.md` — minimal project readme.

To play, open `index.html` in a browser (or serve the directory with any static server).

## Repository layout

```
index.html   # whole game (~1,670 lines): <style> at ~L10, <body> at ~L361, <script> at ~L422
README.md
```

There is no `package.json`, test suite, linter, or CI configuration. Verify changes by loading the page in a browser and playing it.

## Code structure (inside the `<script>` IIFE)

The script is wrapped in a single `(function () { 'use strict'; ... })();`. Nothing is exposed on `window`. Key sections, in file order:

| Section | Purpose |
| --- | --- |
| DOM lookups | Cached references to all elements by id (`canvas`, `overlay`, HUD elements, touch controls, boss bar). |
| Storage keys | `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion` in `localStorage`. |
| Adaptive performance | `trackPerf` samples frame time and steps a `quality` level (0 full / 1 medium / 2 low). |
| Config tables | `DIFFICULTIES` (easy/normal/hard), `THEMES` (per-stage sky palettes), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six stage bosses), `KILLS_PER_STAGE`. |
| Audio | `ensureAudio`, `beep`, `noiseBurst`, and the `sfx` helpers, built on the Web Audio API. Audio is created lazily on the first user gesture. |
| HUD / feedback | `renderHearts`, `renderBombs`, `showComboPop`, `showStageBanner`, `screenShake`, `flashHit`, `flashBomb`, `announce` (screen-reader live region). |
| Layout | `resize()` scales a `BASE_W × BASE_H` (480 × 720) logical canvas to the viewport. |
| Input | Keyboard (`keys` map), mouse-on-canvas, virtual joystick + fire/bomb buttons for touch. |
| Game state | `resetGame()`, `update(dt)`, `applyPowerUp`, `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, `addScore`/`breakChain` (kill-chain multiplier), `useBomb`, `fireWeapon`, `loseLife`, `endGame`, `togglePause`. |
| Boss AI | `BOSS_PATTERNS` (radial, aimed spread, columns, spiral, cross, homing, double ring) driven by `updateBoss` / `killBoss`. |
| Rendering | `draw()`, `drawPlane`, `drawBossShip`, `drawClouds` (parallax layers). |
| Loop | `loop(now)` uses `requestAnimationFrame`, clamps `dt` to 50 ms, and only updates/draws when `running && !paused`. |

### Game rules worth knowing

- Stages advance after `KILLS_PER_STAGE` (18) kills; each stage cycles the `THEMES` palette and ends in a boss fight with a health bar.
- Tanks appear from stage 2 (`minStage: 2`); grunts and interceptors from stage 1.
- Power-ups (`applyPowerUp`): `weapon` raises the weapon level up to 3; past level 3 it toggles between `vulcan` and `laser` and resets to level 1. `bomb` adds a bomb (capped at `maxBombs`). `life` adds a life (capped at `maxLives`).
- Vulcan spread widens with level (1 shot, 2 shots, 3 shots). Laser fires faster (0.10 s vs 0.15 s delay).
- Bombs clear the screen and damage bosses. Bomb count and lives come from the selected difficulty.
- Score uses a kill-chain multiplier that resets via `breakChain`.

### Controls

| Action | Keyboard | Touch |
| --- | --- | --- |
| Move | Arrow keys or WASD | Left-side joystick (`moveZone`) |
| Fire (hold) | Space | Fire button |
| Bomb | X or Shift | Bomb button |
| Pause | P or Esc | Pause button |
| Aim | — | Mouse position over canvas |

## Conventions

- **Keep it a single file.** Don't split `index.html` into modules or add a build step unless the user asks for it. Keep CSS in the `<style>` block and JS in the `<script>` block.
- **Vanilla JS only.** No frameworks or external libraries. Use `const`/`let`, arrow functions, and the existing `'use strict'` IIFE style.
- **Match the existing naming.** Config tables are `UPPER_SNAKE_CASE`; functions and state are `camelCase`; `localStorage` keys use the `skyfighter.` prefix.
- **Preserve accessibility hooks.** Keep `announce()` calls for state changes, the `reduced-motion` body class, and `prefers-reduced-motion` handling.
- **Preserve touch support.** Any new input should have a touch equivalent in `touchControls`.
- **Use `dt` for movement and timers**, not frame counts, so gameplay stays consistent across refresh rates.
- **Respect the performance tier.** Heavy effects should consider `quality` and `reducedMotion` before drawing.

## Verification

There are no automated tests. For any gameplay or rendering change:

1. Open `index.html` in a browser and start a run.
2. Check the affected path (e.g., a new weapon, boss pattern, or HUD element) at each difficulty.
3. Confirm there are no console errors, and that pause, mute, reduced-motion, and difficulty toggles still work.
4. For layout changes, check both desktop and a narrow/mobile viewport, including touch controls.

When a headless browser is needed, Playwright with the pre-installed Chromium works well for loading the page and capturing errors or screenshots.

## Git workflow

- Develop on the branch assigned for the session (currently `claude/gifted-tesla-nxo6s2`). Don't push to `main` without explicit permission.
- Keep commits focused. Write messages in the imperative mood, with a short subject line and a body that explains the why when it isn't obvious.
- Don't create pull requests unless the user asks for one.
- Don't commit secrets or local settings files.
