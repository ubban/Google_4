# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small static web project. Its only real content is **Sky Fighter**, a
Raiden-style vertical shoot-em-up built as a single self-contained HTML5 canvas page:

- `index.html` (~58 KB) — all markup, CSS (`<style>`), and game logic (one inline
  `<script>` wrapped in an IIFE with `'use strict'`).
- `README.md` — a one-line placeholder. Keep it accurate if you change how the project runs.

There is no build step, no `package.json`, no bundler, no test suite, and no linter
configured. Do not introduce tooling unless the user asks for it.

## Running and verifying

- Open `index.html` directly in a browser, or serve the directory with any static server
  (e.g. `python3 -m http.server`).
- There are no automated tests. Verify changes by loading the page and playing it, or with
  a headless browser (Playwright/Chromium is pre-installed in the cloud environment).
- Check the browser console for errors after any change to the script.

## Code layout inside `index.html`

The game script is organized roughly in this order:

1. DOM lookups (`document.getElementById(...)`) and game state variables.
2. Persistence keys: `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`,
   `skyfighter.reducedMotion` (all via `localStorage`, wrapped in state variables at load).
3. Tuning tables: `DIFFICULTIES` (easy/normal/hard), `KILLS_PER_STAGE`, `THEMES`,
   `ENEMY_TYPES`, `BOSSES`, `BOSS_PATTERNS`.
4. Audio: `ensureAudio`, `beep`, `noiseBurst` (Web Audio, synthesized — no audio files).
5. HUD helpers: hearts, bombs, combo pops, stage banner, screen shake, flash.
6. Input: window `keydown`/`keyup`, touch joystick and fire/bomb buttons, canvas mouse
   handlers.
7. Game logic: `resetGame`, `spawnEnemy`, `spawnBoss`, `update(dt)`, `applyPowerUp`,
   `fireWeapon`, `useBomb`, `updateBoss`, `killBoss`, `loseLife`, `endGame`, `togglePause`.
8. Rendering: `draw()`, `drawPlane`, `drawBossShip`, `drawClouds`.
9. Main loop: `loop(now)` driven by `requestAnimationFrame`, with `dt` clamped to 0.05 s.

Keep new code in the matching section rather than appending it at the bottom.

## Conventions

- Keep everything in the single HTML file unless the user asks for a split. Do not add
  external dependencies or CDN links without asking.
- Game balance lives in the constant tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`,
  `BOSS_PATTERNS`). Prefer tuning those over hard-coding numbers in logic.
- Time-based motion multiplies by `dt` (seconds). Do not use per-frame increments that
  would vary with frame rate.
- Respect the reduced-motion setting: effects like screen shake and flashes should be
  skipped or reduced when `reducedMotion` is on.
- Audio must be started from a user gesture (`ensureAudio()` is called on start, key
  press, and touch). Keep that pattern for any new sound.
- Persisted values are read through `localStorage` with fallback defaults. Preserve the
  existing keys; renaming them would reset players' saved scores and settings.
- Keep the UI accessible: announcements go through the live region (`announce()` /
  `srLive`), and new buttons need labels.

## Controls (for reference when changing input code)

- Keyboard: arrow keys / WASD-style movement via `keys[e.code]`, `Space` to fire,
  `X` or `Shift` for a bomb, `P` or `Escape` to pause.
- Touch: left-side joystick zone to move, fire button (hold to fire), bomb button.
- Mouse: move over the canvas to steer toward the pointer; hold mouse button to fire.

## Git and workflow

- Default development branch for this session: `claude/gifted-tesla-g0hrom`. Commit and
  push there; do not push to other branches without explicit permission.
- Do not create pull requests unless the user explicitly asks for one.
- Commit messages should describe the gameplay or code change in plain language, matching
  the style of the existing history (imperative summary line, bullet details below).
- Do not commit secrets or local settings files.
