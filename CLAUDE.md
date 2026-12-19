# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

A small, dependency-free web project. Its only real content is **Sky Fighter**, a
Raiden-style vertical shoot-'em-up written as a single-page HTML5 canvas app.

- `index.html` — the entire game: markup, CSS (`<style>`), and JavaScript (`<script>`) in one file (~1,670 lines).
- `README.md` — placeholder; currently only a title.

There is no `package.json`, no bundler, no test suite, no linter, and no build step.

## Running it

Open `index.html` directly in a browser, or serve the directory with any static server
(for example `python3 -m http.server`) and load it from `localhost`. No install step is needed.

## Code layout inside `index.html`

- **Markup/CSS** (top of file through `</style>`): HUD pills (`#hud`, `#hearts`, `#bombs`, `#weaponStat`, `#multStat`), overlay card (`#overlay`), touch controls (`#touchControls`), boss bar (`#bossBarWrap`), vignette and flash layers. Colors and layout are inline; keep new styles in the same `<style>` block.
- **Single IIFE** (`(function () { 'use strict'; ... })();`) wraps all game code. Nothing is exposed on `window`; keep it that way unless there is a reason.
- **Config constants** near the top of the script:
  - `DIFFICULTIES` — `easy` / `normal` / `hard` tuning (spawn rates, enemy speed, shoot chance, lives, bombs, boss HP multiplier).
  - `KILLS_PER_STAGE` — kills needed to advance a stage.
  - `THEMES` — per-stage sky gradients, cloud and sun tints, and display names.
  - `ENEMY_TYPES` — `grunt`, `interceptor` (weaving), `tank` (4 HP, unlocks at stage 2).
  - `BOSSES` — six boss designs, each with colors and an `hpMul`.
  - `BOSS_PATTERNS` — bullet patterns (radial, aimed spread, columns, spiral, cross, homing, double ring).
- **Persistence** uses `localStorage` under keys prefixed `skyfighter.` (`bestScore`, `muted`, `difficulty`, `reducedMotion`). Every read/write is a plain `localStorage` call today; wrap new storage access in `try/catch` if it might run in a private window.
- **Game loop**: `update(dt)` → `draw()` → `loop(now)`. `trackPerf` adapts a `quality` level (0 full / 1 medium / 2 low) from frame times; respect it when adding expensive effects.
- **Audio** is synthesized with the Web Audio API (`beep`, `noiseBurst`, `sfx.*`). Audio is created lazily via `ensureAudio()` after a user gesture.
- **Accessibility**: `announce()` writes to the `#srLive` live region; `reducedMotion` (user toggle, defaults to `prefers-reduced-motion`) dampens screen shake (`screenShake`) and flashes; check it before adding new motion effects.

## Controls (keep the hint in sync)

The in-game hint lives in `#controlsHint`. Current bindings:

- Keyboard: Arrows/WASD move, Space fire, X or Shift bomb, P or Esc pause.
- Mouse: move to steer, click to fire.
- Touch: drag in the left zone to fly, FIRE and BOMB buttons on screen.

If you change a binding, update the handlers (`keydown`/`keyup`, mouse/touch listeners) **and** the hint text together.

## Conventions

- Keep it a single, dependency-free HTML file unless the user asks for a restructure. Do not add a framework or build tooling without being asked.
- Use `const`/`let`, ES2017+ syntax already in use, and the existing naming style (camelCase functions, `UPPER_CASE` for config tables).
- Game-balance numbers live in the config tables above. Prefer tuning them there over hard-coding values in logic.
- Frame-based logic uses `dt`; keep movement and timers in that scale so the game behaves the same across frame rates.
- Test changes by playing in a browser. Check at least: desktop keyboard, mobile/touch layout (the page is `overflow: hidden` and sized by `resize()`), pause/resume, bomb, a boss fight, and game over → restart.

## Git

- Development branch for automated work: `claude/gifted-tesla-rc7vtk`. Do not push to other branches without explicit permission.
- Do not open a pull request unless the user asks for one.
