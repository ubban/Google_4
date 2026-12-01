# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

`Google_4` is a small, dependency-free static web project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in a single HTML file on an HTML5 `<canvas>`.

| Path | Purpose |
| --- | --- |
| `index.html` | The entire game: markup, CSS, and JavaScript (~1,670 lines, one inline `<style>` and one inline `<script>`). |
| `README.md` | Currently only a title line. |
| `CLAUDE.md` | This file. |

There is no build step, package manager, test suite, linter, or CI configuration. Do not add one unless asked.

## Running it

Open `index.html` directly in a browser, or serve the folder with any static server (for example `python3 -m http.server` and browse to `index.html`). Nothing needs to be installed.

## Architecture of `index.html`

Everything is in one IIFE (`(function () { 'use strict'; ... })();`) inside the main `<script>` tag. Keep it that way unless the user asks for a split; there are no modules and no bundler.

Major sections, in the order they appear in the script:

1. **DOM references**: `const` lookups for every element by id (`gameCanvas`, `overlay`, `hud` values, touch controls, buttons).
2. **Persistence keys**: `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion` in `localStorage`.
3. **Adaptive performance** (`trackPerf`): averages the last 45 frame times and steps a `quality` level (0 full, 1 medium, 2 low) up or down.
4. **Tuning tables**: `DIFFICULTIES` (easy/normal/hard), `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six bosses with colors and HP multipliers), and `BOSS_PATTERNS` (bullet patterns).
5. **Audio** (`ensureAudio`, `beep`, `noiseBurst`, `sfx`): a lazily created `AudioContext` that synthesizes all sound effects. No audio files are loaded.
6. **Input** (`keys`, `joystickStart/Move/End`, `canvasPointFromEvent`): keyboard, mouse, and touch.
7. **Game state and loop**: `resetGame`, `update(dt)`, `draw()`, `loop(now)`. `loop` clamps `dt` to 50 ms and runs `update` + `draw` only when `running && !paused`.
8. **Gameplay helpers**: spawning (`spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`), weapons (`fireWeapon`, `applyPowerUp`), bombs (`useBomb`), scoring and combo (`addScore`, `breakChain`), and life/end flow (`loseLife`, `endGame`, `killBoss`, `togglePause`).
9. **Rendering**: `drawPlane`, `drawBossShip`, `drawClouds`, `draw()`. All drawing is procedural canvas paths; there are no image assets.

### Conventions to keep

- **Canvas logical size is `BASE_W = 480`, `BASE_H = 720`.** `resize()` scales the canvas to fit the viewport. Write game coordinates in these units, not in CSS pixels.
- **Time-based motion.** Movement and timers use `dt` (seconds). Do not tie speeds to frame counts; the `frame` counter exists only for periodic patterns.
- **Difficulty is data-driven.** New difficulty tuning goes in `DIFFICULTIES`, not as inline numbers.
- **Accessibility hooks.** Status changes go through `announce()`, which writes to the `srLive` live region. Screen-shake, flashes, and pulses must respect `reducedMotion` (toggled via `motionBtn`, default from `prefers-reduced-motion`).
- **Audio is user-gesture gated.** `ensureAudio()` is called on start, key press, and touch. Do not create an `AudioContext` at load time.
- **Mute and best score persist.** Respect the existing `localStorage` keys and wrap any new storage access in try/catch, since storage can be blocked (private windows, some embedded contexts).

### Controls (keep README/overlay hint in sync if changed)

- Steer: mouse move, or arrows / WASD. Mobile: drag in the left zone.
- Fire: hold Space, or hold the mouse button, or tap FIRE.
- Bomb: `X`, `Shift`, or BOMB button.
- Pause: `P` or `Esc`, or the pause button.

The on-screen hint is `#controlsHint` in the overlay markup. Update it in the same change as any control change.

## Making changes

- Edit `index.html` directly. Keep the single-file structure; do not introduce frameworks, npm dependencies, or external CDN scripts or fonts without an explicit request.
- Keep the existing style: two-space indentation, `const`/`let`, arrow functions for callbacks, short helper functions, comments only where the intent is not obvious.
- Balance changes live in the tuning tables above. Prefer changing those over rewriting logic.
- Verify by loading the page in a browser and playing a few seconds on each affected difficulty. There is no automated test suite, so say explicitly in the summary what was and was not checked.
- Check the page at phone width (the touch layout is part of the game, not an afterthought).

## Git

- Development branch for this session: `claude/gifted-tesla-4d5arq`. Do not push to other branches without explicit permission.
- Commit messages are short and imperative, describing the gameplay or code change (for example: `Add Sky Fighter: Raiden-style vertical shoot-em-up game`).
- Do not create pull requests unless explicitly asked.

## Out of scope unless requested

- Adding a build system, package.json, or framework.
- Splitting `index.html` into separate asset files.
- Adding analytics, network calls, or third-party assets.
