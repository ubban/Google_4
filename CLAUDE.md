# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Sky Fighter is a Raiden-style vertical shoot-'em-up that runs in the browser. The whole game is a single self-contained file, `index.html` (about 1,670 lines): inline CSS in `<style>`, the HUD and overlay markup in `<body>`, and one IIFE in a single `<script>` block that holds all game logic. `README.md` is a placeholder.

There is no build step, no package manager, no external dependencies, and no test suite. Do not add any of these unless the user asks.

## Running the game

- Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`).
- To check changes in a real browser, use the pre-installed Playwright/Chromium. Launch it with `require('playwright').chromium.launch()`, and do not run `playwright install`.

## Code layout (inside `index.html`)

- **Markup**: `#container` holds the game `<canvas id="gameCanvas">`, the `#hud` stats (score, best, multiplier, weapon, hearts, bombs), `#bossBarWrap`, the top-bar buttons (`#muteBtn`, `#motionBtn`, `#pauseBtn`), `#touchControls`, and `#overlay` (title, difficulty buttons, start button, and controls hint).
- **Config constants** near the top of the script:
  - `BASE_W = 480`, `BASE_H = 720`. The canvas has a fixed logical size and is scaled by CSS in `resize()`, capped at 1.6x.
  - `DIFFICULTIES` (easy / normal / hard): spawn rates, enemy speed, shoot chance, lives, bombs, and boss HP multiplier.
  - `KILLS_PER_STAGE = 18`.
  - `THEMES`: background palettes cycled per stage.
  - `ENEMY_TYPES` (grunt, interceptor, tank) and `BOSSES` (six bosses, each with its own HP multiplier and colors).
- **Persistence**: `localStorage` keys `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, and `skyfighter.reducedMotion`. Every access must tolerate storage being unavailable.
- **Audio**: a Web Audio graph built lazily by `ensureAudio()`. It must run from a user gesture (click, touch, or key), because browsers block audio otherwise. Sound effects are the `beep`, `noiseBurst`, and `sfx.*` helpers.
- **Game loop**: `loop(now)` at the bottom of the script calls `update(dt)` then `draw()`, with `dt` clamped to 50 ms. `trackPerf` lowers the `quality` level (0 full, 1 medium, 2 low) when frame times are slow.
- **Core systems**: `spawnEnemy`, `spawnBoss`, `updateBoss` and the boss pattern helpers (`fireRadial`, `fireAimedSpread`, `fireCross`, and so on), `fireWeapon` (vulcan and other weapons, with levels), `useBomb`, `endGame`, `draw` and its `draw*` helpers, and `resetGame`.

## Controls (keep the hint text in sync if these change)

- Keyboard: Arrows or WASD to move, Space to fire, X or Shift for a bomb, P or Esc to pause.
- Mouse: move to steer, click to fire.
- Touch: drag in the left zone to fly with the joystick, tap FIRE, tap BOMB.

Input is handled in the `keys` map and the `keydown`/`keyup` listeners, the joystick functions, and the `fireBtn` and `bombBtn` handlers.

## Conventions

- Keep everything in `index.html` unless the user asks for a split. Do not introduce a bundler, framework, or CDN dependency.
- Use vanilla JS and DOM APIs, and keep the single IIFE scope. Do not add globals.
- Respect the reduced-motion setting. It comes from both the OS `prefers-reduced-motion` query and the in-game toggle (`body.reduced-motion` class). When it is on, `screenShake()` scales shake down (and `flashHit()` returns early), and CSS pulses and banners are suppressed. Preserve this behavior for any new effect.
- Keep touch support working. `touch-action: none` and `user-select: none` are set on purpose, and the touch controls are shown on touch devices.
- Keep the layout usable at phone width. The page uses safe-area insets, and the HUD wraps.
- Accessibility: announce important state changes through `#srLive` (see the `announce()` helper).
- Match the existing style: two-space indent, single quotes in JS, and short descriptive function names.

## Verifying changes

There is no automated test suite. After a gameplay or UI change:

1. Load the page in a headless browser and confirm there are no console errors.
2. Start a game and exercise the affected path: movement, firing, a bomb, a stage transition, a boss, or game over.
3. Check the layout at a phone-sized viewport and at desktop size.

Say clearly in the final report which of these checks were run and which were not.

## Git

- Development branch: `claude/gifted-tesla-dnwrq4`. Push there with `git push -u origin <branch>`.
- Do not create a pull request unless the user asks for one.
