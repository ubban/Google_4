# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a single-file HTML5 game, **Sky Fighter**: a Raiden-style vertical shoot-em-up rendered on a `<canvas>`. The entire app lives in `index.html` (inline `<style>` and one inline `<script>`). There are no external assets, no bundler, no package manager, and no framework. Audio is synthesized with the WebAudio API.

Files:

- `index.html` — the whole game (markup, CSS, JS). About 1.7k lines.
- `README.md` — minimal project readme.
- `CLAUDE.md` — this file.

## Running and verifying

- There is no build step, dependency install, linter, or test suite configured.
- To run: open `index.html` in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`).
- Verify changes by loading the page and playing; check the console for errors. For automated checks, Playwright with the pre-installed Chromium works well (see the environment notes), but none is committed to the repo.

## Code structure (inside `index.html`)

The game script is a single IIFE (`(function () { 'use strict'; ... })()`). Major sections, in file order, marked by `// ---------- ... ----------` comments:

- **DOM refs and constants** — cached element handles (`scoreEl`, `heartsEl`, `overlay`, etc.) and `STORAGE_*` localStorage keys.
- **Adaptive performance** — `trackPerf()` lowers a `quality` level (0–2) when frame time is poor.
- **Tuning data** — `DIFFICULTIES` (spawn rates, enemy speed/shoot chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six boss designs).
- **Audio** — `ensureAudio()`, `beep()`, `noiseBurst()`, and named SFX. Audio is created lazily on first user gesture.
- **HUD and effects** — `renderHearts`, `renderBombs`, `flashHit`, `showComboPop`, `showStageBanner`, `screenShake`.
- **Input** — keyboard map in a `keydown`/`keyup` listener, plus touch joystick and fire/bomb buttons shown on touch devices.
- **Game state and logic** — `resetGame()`, `update(dt)`, `spawnEnemy`, `spawnBoss`, `fireWeapon`, `useBomb`, `applyPowerUp`, collision via `rectsOverlap`, scoring and kill-chain multiplier (`addScore`, `breakChain`).
- **Boss patterns** — `BOSS_PATTERNS` array of bullet-pattern functions (radial, aimed spread, columns, spiral, cross, homing, double ring) plus `updateBoss` / `killBoss`.
- **Lifecycle** — `loseLife`, `endGame`, `togglePause`.
- **Rendering** — `drawPlane`, `drawBossShip`, `drawClouds`, `draw()`.
- **Main loop** — `loop(now)` runs under `requestAnimationFrame`; `dt` is clamped to 50 ms.

## Controls (for reference when testing)

- Move: arrow keys or WASD. Touch: left-side joystick.
- Fire: hold Space (or the FIRE button).
- Bomb: `X` or either Shift (or the BOMB button). Bombs are limited per difficulty.
- Pause: `P` or `Escape` (or the pause button).
- Mute, reduced-motion, and difficulty are toggled from the UI and persisted to localStorage.

## Persisted state

localStorage keys, all prefixed `skyfighter.`:

- `skyfighter.bestScore`
- `skyfighter.muted` (`'1'` / `'0'`)
- `skyfighter.difficulty` (`easy` | `normal` | `hard`)
- `skyfighter.reducedMotion` (`'1'` / `'0'`; defaults to the OS `prefers-reduced-motion` setting if unset)

If you rename or change the meaning of a key, consider the existing saved data for players.

## Conventions

- Keep everything in `index.html` unless the user asks for a split. Don't introduce a build step or external dependencies without asking.
- Match the existing style: two-space indentation, `const`/`let`, arrow functions for callbacks, section-divider comments, and no semicolon-less code.
- Keep the game self-contained: no network requests, no external fonts or images.
- Accessibility matters here: respect `reducedMotion` for any new screen shake, flashes, or pulses, and announce important state changes through the existing `announce()` helper (`srLive` region).
- Performance: the render loop runs every frame. Prefer reusing arrays and avoiding per-frame allocations in hot paths (`update`, `draw`), and honor the `quality` level for expensive effects.
- Gameplay numbers live in the tuning tables near the top of the script (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`). Prefer editing those over hard-coding values in logic.

## Git

- Default branch: `main`. Active development branch for automated work: `claude/gifted-tesla-zastzj`.
- Write commit messages in the imperative mood with a short summary line, followed by a body explaining the why when it is not obvious.
- Don't commit unless asked, and don't open pull requests unless explicitly requested.
