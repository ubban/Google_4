# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a Raiden-style vertical shoot-em-up built as a single self-contained HTML5 canvas page.

- `index.html` — the entire game: markup (~lines 1–360), CSS (`<style>`, ~lines 10–360), and a single IIFE-wrapped `<script>` (~lines 422–1669) with all game logic, rendering, audio, and input.
- `README.md` — placeholder; contains no real project docs.

There is no build step, bundler, package manager, framework, or test suite. Do not introduce one unless asked.

## Running and verifying

- Open `index.html` directly in a browser, or serve the folder with any static server (e.g. `python3 -m http.server`).
- There are no automated tests or linters configured. Verify changes by loading the page and playing: start a run, fire, use a bomb, pause/resume, lose a life, and check the game-over screen.
- Use a Playwright/Chromium check only when you need to confirm behavior that cannot be verified by reading the code.

## Code layout inside `index.html`

The script is one IIFE with `'use strict'`. Sections are marked with `// ---------- Name ----------` comments. Key areas, in file order:

- **DOM refs and storage keys** — `getElementById` lookups; `STORAGE_*` constants (`skyfighter.bestScore`, `.muted`, `.difficulty`, `.reducedMotion`).
- **Adaptive performance** — `trackPerf` samples frame times and steps a `quality` level (0–2) up or down.
- **Config tables** — `DIFFICULTIES` (easy/normal/hard: spawn rate, enemy speed, shot chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES` (sky palettes cycled per stage), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (ordered list, one per stage).
- **Audio** — `ensureAudio`, `beep`, `noiseBurst`, and an `sfx` object built on the Web Audio API. Audio is created lazily on first user gesture.
- **HUD helpers** — `renderHearts`, `renderBombs`, `flashHit`, `showComboPop`, `showStageBanner`, `screenShake`.
- **Input** — keyboard (`keys` map keyed by `KeyboardEvent.code`), touch joystick and buttons, and mouse steering on the canvas. `resize()` scales a fixed `BASE_W × BASE_H` (480×720) logical canvas to the viewport.
- **Game state and mechanics** — `resetGame`, `update(dt)`, `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, `addScore`/`breakChain` (kill-chain multiplier), `useBomb`, `fireWeapon` (Vulcan/Laser, 3 power levels), `applyPowerUp`, `loseLife`, `endGame`, `togglePause`.
- **Boss patterns** — `BOSS_PATTERNS` and `fire*` helpers (radial, spread, columns, spiral, cross, homing, double ring) driven by `updateBoss`.
- **Rendering** — `draw()` and helpers `drawPlane`, `drawBossShip`, `drawClouds`. Called from `loop(now)` via `requestAnimationFrame`.

Entry point: the Start button handler at the bottom of the script.

## Conventions

- Keep everything in `index.html` unless the user asks for a split. Match the existing style: `const` by default, arrow functions for callbacks, section comment banners, and no external dependencies.
- Gameplay numbers live in the config tables near the top of the script. Prefer tuning there over hard-coding values inside update/draw logic.
- Any new persisted setting should use a `skyfighter.*` localStorage key and be read/written in a `try`-safe way consistent with existing code.
- Keep the game playable on touch and keyboard. If you add a control, update the `#controlsHint` text in the overlay and the touch layout as needed.
- Respect `reducedMotion`: new screen shake, flashes, or large animations should check the flag.
- Keep the 480×720 logical resolution. Draw in logical coordinates; `resize()` handles scaling.

## Controls (for reference when editing input)

- Move: arrow keys / WASD, or mouse-move on the canvas, or left-side drag on touch.
- Fire: Space (held), or left-click / hold on canvas, or FIRE button.
- Bomb: X or Shift, or BOMB button.
- Pause: P or Esc.
- Mute and reduced-motion toggles and the difficulty buttons are in the HUD/overlay.

## Git

- Development branch: `claude/gifted-tesla-o6yr7a`. Do not push to other branches without explicit permission.
- Do not create pull requests unless explicitly asked.
- Commit messages should be short imperative summaries, with a body when the change needs context.
