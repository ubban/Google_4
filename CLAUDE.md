# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

`Google_4` is a small, single-page browser game called **Sky Fighter**: a Raiden-style vertical shoot-'em-up rendered on an HTML5 canvas.

The whole game lives in one file, `index.html` (~1,670 lines):

- `<style>` (lines ~10–362): all CSS, including HUD, overlays, and touch-control layout.
- `<body>` markup (lines ~363–421): HUD elements, start/pause overlays, touch controls, and the `<canvas id="gameCanvas">`.
- One inline `<script>` (lines ~422–1667): an IIFE containing all game logic, rendering, audio, and input.

`README.md` is a stub. There is no package manager, build step, bundler, test suite, linter, or CI configuration.

## Running and verifying

- **Run:** open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`). No install step is needed.
- **Verify changes:** there are no automated tests. After any change, load the page in a browser, start a game, and exercise the path you touched. For gameplay or rendering changes, check at least one desktop viewport and one narrow/mobile viewport, since touch controls and responsive scaling are part of the game.
- Keep the file self-contained. Do not add external script or stylesheet dependencies unless there is a clear reason; the game currently has none.

## Code layout inside `index.html`

The inline script is organized by section comments and `const`/`function` blocks. Roughly, in order:

1. **DOM references** (`const canvas = …`, `const startBtn = …`, etc.) and the `STORAGE_*` keys.
2. **Adaptive performance** (`trackPerf`, `quality` 0–2): lowers visual quality when average frame time gets slow, and restores it when there is headroom.
3. **Tuning tables:**
   - `DIFFICULTIES` — `easy` / `normal` / `hard`: spawn rates, enemy speed, enemy shoot chance, starting lives and bombs, boss HP multiplier.
   - `KILLS_PER_STAGE` (18) — kills needed before a boss warning.
   - `THEMES` — six background palettes, cycled per stage.
   - `ENEMY_TYPES` — `grunt`, `interceptor` (weaving), `tank` (4 HP, stage 2+).
   - `BOSSES` — six boss designs (`VANGUARD`, `BEHEMOTH`, `SPECTER`, `DREADNOUGHT`, `WRAITH`, `TITAN`) with HP multipliers.
   - `BOSS_PATTERNS` — bullet patterns (radial, aimed spread, columns, spiral, cross, homing, double ring).
4. **Audio:** Web Audio synthesis only (`beep`, `noiseBurst`, the `sfx` object). No audio files. `ensureAudio()` must run from a user gesture.
5. **Input:** keyboard (`keys`), mouse on canvas, a virtual joystick and fire/bomb buttons for touch. Pause is `P` or `Esc`.
6. **Game state:** `resetGame()` initializes the `let` variables (`score`, `lives`, `bombCount`, `stage`, `player`, the entity arrays such as `bullets`, `enemies`, `powerUps`).
7. **Simulation:** `update(dt)` advances everything, including spawning, collisions (`rectsOverlap`), scoring/combos (`addScore`, `breakChain`), bombs (`useBomb`), weapons (`fireWeapon`), power-ups (`applyPowerUp`), and bosses (`updateBoss`, `killBoss`).
8. **Rendering:** `draw()` plus helpers `drawPlane`, `drawBossShip`, `drawClouds`, and the screen-shake/flash effects.
9. **Loop and boot:** `loop(now)` runs on `requestAnimationFrame` with `dt` clamped to 50 ms. The start button calls `resetGame()`.

### Game-state conventions

- `dt` is in seconds. Speeds in entity definitions are pixels per second, and movement is multiplied by `dt`.
- Logical resolution is `BASE_W × BASE_H` = 480 × 720. `resize()` scales the canvas to fit the window; game logic should use the logical coordinates, not CSS pixels.
- Power-ups: `life`, `bomb`, and `weapon`. Weapon power-ups raise the weapon level (1–3) first, then toggle between `vulcan` and `laser`.
- Stages advance (`stage++`) in `killBoss()` after a boss is defeated. Themes are chosen with `THEMES[(stage - 1) % THEMES.length]`.

### Persistence

Only `localStorage` is used, under the `skyfighter.*` keys:

- `skyfighter.bestScore`
- `skyfighter.muted`
- `skyfighter.difficulty`
- `skyfighter.reducedMotion`

Every access should stay tolerant of storage being unavailable (private mode, blocked storage). Keep new keys namespaced under `skyfighter.`.

### Accessibility

- Respect `prefers-reduced-motion` (the `reducedMotion` flag and its toggle button). Any new screen shake, flash, or large motion effect should honor it.
- Status changes are announced through the `srLive` live region via `announce()`. Use it for important game events that are not otherwise visible.

## Conventions for editing

- Match the existing style: 2-space indentation, single quotes in JS, `const` by default, `'use strict'` inside the IIFE, and section comments in the `// ---------- Name ----------` form.
- Keep tuning numbers in the existing tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`) rather than scattering magic numbers through the logic.
- Do not split the game into multiple files or introduce a build step unless the user asks for it. The single-file layout is intentional.
- Do not change the `STORAGE_*` key names; doing so would silently reset players' saved best score, mute, and difficulty settings.

## Git workflow

- Development branch for automated work: `claude/gifted-tesla-3ajy0d`. Commit and push there; do not push to other branches without explicit permission.
- Do not open pull requests unless the user asks for one.
