# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small repo containing **Sky Fighter**, a Raiden-style vertical
shoot-'em-up written as a single-file HTML5 canvas game.

- `index.html` — the entire game: markup, CSS (inline `<style>`), and JavaScript
  (one inline `<script>` wrapped in an IIFE with `'use strict'`).
- `README.md` — placeholder; no real documentation yet.

There is no build step, no package manager, no bundler, and no test suite.
Nothing needs to be installed.

## Running and verifying

- Open `index.html` directly in a browser, or serve the directory with any
  static server (e.g. `python3 -m http.server`) and visit it.
- There are no automated tests or linters configured. Verify changes by loading
  the page and playing through the affected behaviour (menu → start → play →
  pause → game over) in a real browser. Check the browser console for errors.
- For touch-layout changes, test at phone-sized viewports as well as desktop.

## Code layout (inside `index.html`)

The script is organised roughly in this order; search for these names to find
things quickly:

- **Config constants**: `DIFFICULTIES` (spawn rates, enemy speed, lives, bombs,
  boss HP multiplier), `KILLS_PER_STAGE`, `THEMES` (sky palettes per stage),
  `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six bosses, cycled by stage),
  `BOSS_PATTERNS` (bullet-pattern functions).
- **Persistence keys**: `STORAGE_BEST`, `STORAGE_MUTE`, `STORAGE_DIFF`,
  `STORAGE_REDUCED` (all `skyfighter.*` in `localStorage`). Keep the prefix when
  adding new keys.
- **Audio**: `ensureAudio`, `beep`, `noiseBurst`, and the `EXPLODE_SFX` map.
  Audio is created lazily on the first user gesture; keep it that way to satisfy
  browser autoplay rules.
- **Input**: keyboard handlers (`keydown`/`keyup` on `e.code`), touch joystick
  and buttons (`moveZone`, `fireBtn`, `bombBtn`), and mouse/pointer
  (`canvasPointFromEvent`).
- **Game state and loop**: `resetGame`, `update(dt)`, `draw()`, and the
  `requestAnimationFrame` `loop`. `dt` is clamped to 50 ms.
- **Combat and progression**: `fireWeapon`, weapon/power-up handling
  (`applyPowerUp`), kill-chain multiplier (`addScore`, `breakChain`), bombs
  (`useBomb`), stage progression, `updateBoss` / `killBoss`, `loseLife`, `endGame`.
- **Rendering helpers**: `drawPlane`, `drawBossShip`, `drawClouds`, explosions
  and screen shake.
- **Layout**: `resize()` scales the canvas to fit a fixed logical size
  `BASE_W = 480`, `BASE_H = 720`. Gameplay coordinates use these units.

## Conventions

- Keep everything in `index.html` unless the user asks for a split. Do not add
  build tooling, frameworks, or external dependencies without asking first.
- Use `const`/`let`, camelCase identifiers, and the existing 2-space indentation.
- Game tuning lives in the config constants at the top of the script. Prefer
  changing those over hard-coding magic numbers in update/draw code.
- Accessibility features are part of the game and should be preserved: the
  `srLive` live region for announcements (`announce`), the reduced-motion toggle
  (which also respects `prefers-reduced-motion`), and the mute toggle.
- Preserve the mobile experience: `touch-action: none`, the on-screen joystick
  and fire/bomb buttons, and `viewport-fit=cover` / safe-area insets.
- Do not put secrets or external network calls in the page. The game is fully
  client-side and has no backend.

## Git workflow

- Development branch: `claude/gifted-tesla-qzcibb`. Commit and push there.
- Do not open a pull request unless the user explicitly asks for one.
- Do not force-push to shared branches.
