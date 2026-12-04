# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this project is

**Sky Fighter** is a Raiden-style vertical shoot-'em-up that runs in the browser. The whole game is a single self-contained file, `index.html` (~1,670 lines): HTML markup, inline CSS in `<style>`, and one inline `<script>` IIFE containing all game logic, rendering, audio, and input. `README.md` is a placeholder.

There is no build step, package manager, bundler, test suite, or linter. Do not add one unless asked.

## Running and verifying

- Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`).
- Verify changes by playing the game in a browser. Check at least: starting a game, shooting, bombs, pause (`P`/`Esc`), stage transitions, boss fights, and game over with a best-score update.
- Check the layout at phone width as well as desktop. Touch controls are shown on touch devices.

## Code layout (inside `index.html`)

- **`<style>`**: HUD, overlays, touch controls, and the `heartBeat` animation. Keep the layout responsive: the HUD wraps and uses `clamp()` sizing.
- **Markup** (`#container`): `#gameCanvas`, `#hud` (score, best, multiplier, weapon, hearts, bombs), `#bossBarWrap`, `#comboPop`, `#stageBanner`, `#topBar` (mute, motion, pause), `#touchControls` (joystick, fire, bomb), and `#overlay` (start, pause, and game-over cards with difficulty buttons `.diffBtn`).
- **Script** (one `'use strict'` IIFE; nothing is global):
  - Config constants: `DIFFICULTIES`, `KILLS_PER_STAGE` (18), `THEMES` (one per stage; cycled), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six bosses, one per stage cycle).
  - Persistence keys (`localStorage`): `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`. Wrap storage access so the game still works if storage is unavailable.
  - Audio: Web Audio API synth (`ensureAudio`, `beep`, `noiseBurst`, the `sfx` table). Audio is created lazily on the first user gesture.
  - Rendering: `drawPlane`, `drawBossShip`, `drawClouds`, `draw()`. Drawing happens on the canvas 2D context.
  - Simulation: `update(dt)`, `updateBoss(dt)`, `spawnEnemy`, `spawnBoss`, `spawnExplosion`, `fireWeapon`, `endGame`.
  - Main loop: `loop(now)` clamps `dt` to 50 ms, runs `update` and `draw` only when `running && !paused`, then re-schedules with `requestAnimationFrame`.
  - Input: `keydown`/`keyup` on `window` fill a `keys` map by `KeyboardEvent.code`; touch handlers drive the joystick and fire/bomb buttons.

## Controls

| Action | Keyboard | Touch |
|---|---|---|
| Move | Arrow keys or `WASD` | Joystick (left zone) |
| Fire (hold) | `Space` | Fire button (right zone) |
| Smart bomb | `X` or `Shift` | Bomb button |
| Pause / resume | `P` or `Esc` | Pause button |
| Mute | (on-screen button) | (on-screen button) |

## Gameplay rules to keep consistent

- Difficulty (`easy` / `normal` / `hard`) sets spawn timing, enemy speed, enemy fire chance, starting lives, starting bombs, and boss HP multiplier. Change balance in `DIFFICULTIES`, not in scattered call sites.
- Stages: after `KILLS_PER_STAGE` (18) kills a boss spawns; defeating it advances `stage`. Bosses and themes cycle with `(stage - 1) % length`. Tanks appear from stage 2 (`minStage`).
- Scoring: a kill chain drives the multiplier, `1 + min(9, floor(chain / 5))` (max ×10). It resets to 1 on the reset path near `multiplier = 1`. Best score is saved only when it is beaten at game over.
- Keep the `Space`-as-fire and `KeyP`/`Escape` pause bindings working; the page calls `preventDefault` on Space to stop scrolling.

## Conventions

- Keep everything in `index.html` unless the user asks for a split. Keep new code in the existing IIFE and in the existing naming style (camelCase functions, `UPPER_CASE` for config tables, `sfx.*` for sounds).
- Prefer small, targeted edits. Do not reformat unrelated code.
- Accessibility features to preserve: `#srLive` announcements (`announce()`), `prefers-reduced-motion` handling (`reducedMotionPreferred`, motion toggle), and `sr-only` text.
- Do not add external dependencies, CDN scripts, or network calls. The game must run offline from one file.
- Keep the `<meta name="viewport">` and `touch-action` settings; the game disables page zoom and scrolling on purpose.

## Git

- Development branch: `claude/gifted-tesla-fy92u7`. Do not push to other branches without explicit permission.
- Do not create pull requests unless the user explicitly asks.
