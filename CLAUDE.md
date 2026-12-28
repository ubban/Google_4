# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

**Sky Fighter** is a Raiden-style vertical shoot-'em-up that runs entirely in the browser. The whole game is a single self-contained file, `index.html` (inline CSS, inline JavaScript, canvas rendering, no build step). `README.md` is a placeholder and carries no project documentation.

There is no `package.json`, no bundler, no test suite, and no linter configuration. Do not add tooling unless the user asks for it.

## Running and checking changes

- Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`).
- Verify changes by playing the game in a browser. For scripted checks, Playwright with the pre-installed Chromium works well.
- Syntax-check the inline script after edits, for example by extracting the `<script>` block and running `node --check` on it.

## File layout of `index.html`

1. `<head>`: meta tags, theme color, and an inline SVG favicon.
2. `<style>`: all CSS. Uses `:root { color-scheme: dark; }`, a fixed full-screen `#container`, and a `#gameCanvas` that scales to fit the viewport.
3. `<body>` markup: `#hud` (score, best, multiplier, weapon, hearts, bombs), `#bossBarWrap`, `#comboPop`, `#stageBanner`, `#topBar` (mute, reduced-motion, pause buttons), `#srLive` (screen-reader live region), `#touchControls` (joystick and FIRE/BOMB buttons), and `#overlay` (title card, difficulty buttons, start button, controls hint).
4. One `<script>` block wrapped in an IIFE with `'use strict'`. It is organized by section:
   - DOM references and `STORAGE_*` keys (localStorage keys are prefixed `skyfighter.`).
   - Adaptive performance: `trackPerf` lowers or raises a `quality` level (0–2) based on frame time.
   - Tuning tables: `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES`, `BOSSES`.
   - Audio: `ensureAudio`, `beep`, `noiseBurst`, and the `sfx` helpers. Audio is created lazily on the first user gesture.
   - Rendering helpers and effects: `drawPlane`, `drawBossShip`, `drawClouds`, `spawnExplosion`, `screenShake`, HUD renderers.
   - Input: keyboard (`keys` map keyed by `KeyboardEvent.code`), touch joystick, mouse steering on the canvas.
   - Game state and logic: `resetGame`, `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, `applyPowerUp`, `fireWeapon`, `useBomb`, `update(dt)`, `updateBoss`, `killBoss`, `loseLife`, `endGame`, `togglePause`.
   - Boss attack patterns: the `BOSS_PATTERNS` array and the `fire*` helpers it calls.
   - Rendering and main loop: `draw()`, `loop(now)` (driven by `requestAnimationFrame`, with `dt` clamped to 50 ms).

## Gameplay facts to keep in sync with code

- Controls: mouse moves and clicks to fire, Arrow keys or WASD move, Space fires, X or Shift detonates a bomb, P or Esc pauses. Touch uses a left-side drag joystick plus FIRE and BOMB buttons. The on-screen hint in `#controlsHint` should match these bindings.
- Difficulties (`easy`, `normal`, `hard`) set spawn rates, enemy speed, enemy fire chance, starting lives and bombs, and boss HP multiplier.
- A stage's boss warning fires once `stageKills` reaches `KILLS_PER_STAGE` (18). The boss is `BOSSES[(stage - 1) % BOSSES.length]`, and the background theme is `THEMES[(stage - 1) % THEMES.length]`. Defeating the boss increments `stage`. Tank enemies appear from stage 2 (`minStage`).
- Power-ups: `life`, `bomb`, and `weapon`. Weapon power-ups raise the level of the current weapon up to 3, then switch between `vulcan` and `laser` at level 1.
- Best score is stored in `localStorage` under `skyfighter.bestScore`.

## Conventions

- Keep everything in `index.html` unless the user asks for a split. Do not introduce external dependencies, CDNs, or network calls.
- Keep the code style already in use: 2-space indentation, single quotes in JavaScript, `const`/`let` only, and section comments in the `// ---------- Name ----------` form.
- Tuning values live in the constant tables near the top of the script. Prefer changing those over hard-coding numbers in logic.
- Keep the game playable on both desktop and touch devices. Any new input must have a touch path, and any new HUD text must be reflected in the `#srLive` announcements where it matters to screen-reader users.
- Respect the reduced-motion setting: effects that shake the screen or flash the display must check `reducedMotion`.
- Do not reference model names or tool attribution in code comments or committed text.

## Git

- Develop on the branch assigned for the session (currently `claude/gifted-tesla-wfjll1`). Do not push to other branches without permission.
- Commit messages should describe the gameplay or code change in the imperative mood.
