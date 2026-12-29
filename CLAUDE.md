# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

A small static web project. Its only real content is **Sky Fighter**, a Raiden-style
vertical shoot-'em-up that runs in the browser as a single HTML file.

- `index.html` — the entire game: markup, CSS (`<style>`, ~lines 10–362), and one
  inline `<script>` IIFE (~lines 422–1669). There is no build step, no bundler, no
  framework, and no dependencies.
- `README.md` — a one-line placeholder. Keep it brief; don't pad it.
- `CLAUDE.md` — this file.

There is no `package.json`, no test suite, and no linter configured.

## Running and checking changes

- Open `index.html` directly in a browser, or serve the directory with any static
  server (e.g. `python3 -m http.server`). Nothing needs to be installed.
- Verify gameplay changes in a real browser, not only by reading the code. A
  headless Chromium with Playwright is usually available in this environment; do
  not run `playwright install`.
- If you change the script, at minimum confirm there are no console errors on load
  and that Start → play → game over still works.

## Code layout inside `index.html`

The script is wrapped in `(function () { 'use strict'; ... })();`. Everything is
private to that closure; nothing is exposed on `window`.

Key sections, in file order:

- **DOM references** — `document.getElementById(...)` lookups at the top. If you
  rename or remove an element id in the markup, update these too.
- **Storage keys** — `skyfighter.bestScore`, `skyfighter.muted`,
  `skyfighter.difficulty`, `skyfighter.reducedMotion` in `localStorage`. Changing
  these resets players' saved settings, so only do it deliberately.
- **Tuning tables** — `DIFFICULTIES` (spawn rate, enemy speed, shot chance, lives,
  bombs, boss HP multiplier), `THEMES` (per-stage sky palettes, cycled by stage),
  `ENEMY_TYPES` (grunt / interceptor / tank), `BOSSES` (six bosses, cycled), and
  `KILLS_PER_STAGE` (18). Balance changes usually belong here, not in the logic.
- **Audio** — `ensureAudio`, `beep`, `noiseBurst`, and an `sfx` object built on the
  Web Audio API. Audio is created lazily on the first user gesture (browser autoplay
  rules), so don't create an `AudioContext` at load time.
- **Adaptive quality** — `trackPerf` drops visual quality (0 full, 1 medium, 2 low)
  when average frame time is poor and restores it when it recovers.
- **Input** — keyboard (`keys[e.code]`), mouse/pointer steering and fire, and a
  touch joystick plus FIRE/BOMB buttons. Keyboard: arrows/WASD move, Space fires,
  X or Shift bombs, P or Esc pauses.
- **Game state and loop** — `resetGame`, `update(dt)`, `draw()`, and `loop(now)`
  driven by `requestAnimationFrame`. `dt` is clamped to 50 ms so tab switches
  don't cause big jumps.
- **Power-ups** — `maybeSpawnPowerUp` / `applyPowerUp`: `life`, `bomb`, and `weapon`.
  Weapons cycle VULCAN → LASER, with three levels each.
- **Bosses** — `BOSS_PATTERNS` (bullet-pattern functions), `updateBoss`, `killBoss`.
- **Pause / end** — `togglePause`, `loseLife`, `endGame`.

## Conventions

- Keep it a single self-contained file unless the user asks for a split. Don't add
  a build system, package manager, or external CDN dependency without asking.
- Match the existing style: 2-space indent, single quotes in JS, `const` by default,
  small named helper functions, and short section comments like `// ---------- X ----------`.
- Keep game logic frame-rate independent by multiplying by `dt` (seconds).
- Respect accessibility hooks that already exist: reduced-motion handling
  (`reducedMotion`, `body.reduced-motion`), the `#srLive` live region for
  announcements (use `announce(text)`), and the mute toggle for sound.
- Entities live in plain arrays (`bullets`, `enemies`, `enemyBullets`, `powerUps`,
  `particles`) that are cleaned up with `splice` or `filter` each frame. Follow that
  pattern; there is no object pooling, so don't introduce per-frame allocations in
  `update` or `draw` without a reason.
- Mind the adaptive-quality system: new particle or cloud effects should respect
  `quality` so low-end devices still hold frame rate.

## Git

- Develop on the branch assigned for the session (currently `claude/gifted-tesla-3htuck`).
  Don't push to other branches without explicit permission.
- Don't open a pull request unless the user asks for one.
- Commit messages: short imperative subject line describing the gameplay or code change.
