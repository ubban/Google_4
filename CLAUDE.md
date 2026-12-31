# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

`Google_4` is a small static web project containing **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in the browser on a single `<canvas>`.

Files:

- `index.html` — the entire game: markup, CSS (`<style>`, starts ~line 10), and JavaScript (`<script>`, starts ~line 422). There is no build step, no bundler, and no dependencies.
- `README.md` — a one-line placeholder. Keep it short if you edit it.
- `CLAUDE.md` — this file.

## Running and testing

- No install or build. Open `index.html` directly in a browser, or serve the folder with any static server (for example `python3 -m http.server`).
- There is no test suite, linter, or CI configured. Verify changes by playing the game in a browser (desktop keyboard/mouse and, if possible, touch emulation).
- Keep the file a single self-contained HTML document unless the user asks for a split. Do not introduce a build tool or npm dependencies without being asked.

## Code layout inside `index.html`

The whole script is one IIFE (`(function () { 'use strict'; ... })();`). Within it, roughly in order:

1. **DOM references** — `const xxxEl = document.getElementById(...)`. IDs used by the markup: `gameCanvas`, `hud`, `bossBarWrap`, `comboPop`, `stageBanner`, `topBar`, `srLive`, `touchControls`, `moveZone`, `joystickBase`, `fireBtn`, `bombBtn`, `overlay`, `overlayCard`, `statsRow`, `diffRow`, `muteBtn`, `motionBtn`, `pauseBtn`.
2. **Storage keys** — `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion` in `localStorage`. Changing a key orphans players' saved settings; avoid unless intended.
3. **Adaptive quality** — `trackPerf` samples frame time and steps `quality` (0 full, 1 medium, 2 low) to reduce effects under load.
4. **Config tables** — `DIFFICULTIES` (easy/normal/hard: spawn rates, enemy speed, shoot chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE` (18), `THEMES` (six stage palettes, cycled per stage), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six bosses, cycled by stage).
5. **Audio** — created lazily via `ensureAudio()` on first user gesture (browsers require this). Sound effects are synthesized with `beep()` and `noiseBurst()`; there are no audio files.
6. **HUD helpers** — hearts, bombs, combo pop, stage banner, screen shake, flash, mute/motion toggles, difficulty selection.
7. **Layout and input** — `resize()` scales a fixed `BASE_W × BASE_H` (480 × 720) logical canvas to the viewport. Keyboard (`keys[e.code]`), mouse/pointer steering and firing, and a touch joystick plus FIRE/BOMB buttons.
8. **Game state** — `resetGame()` initializes everything. `update(dt)` runs one simulation step; `draw()` renders one frame. `loop(now)` calls both each `requestAnimationFrame`, clamping `dt` to 0.05 s.
9. **Weapons and bosses** — `fireWeapon()` plus per-weapon behavior; `BOSS_PATTERNS` is an array of bullet-pattern functions (radial, aimed spread, columns, spiral, cross, homing, double ring) used by `updateBoss()`.
10. **Lifecycle** — `applyPowerUp`, `loseLife`, `killBoss`, `endGame`, `togglePause`.

Drawing is immediate-mode Canvas 2D: `drawPlane`, `drawBossShip`, `drawClouds`, and explosions/particles are drawn each frame from plain state objects. Stick to this pattern rather than adding a rendering library.

## Controls (keep the hint in sync)

- Move: mouse (steer), Arrow keys or WASD
- Fire: mouse click, or Space (hold to keep firing)
- Bomb: `X` or Shift
- Pause: `P` or Esc
- Mute and reduced-motion toggles are in the HUD.
- Mobile: drag left side to fly, tap FIRE, tap BOMB.

The on-screen hint is `#controlsHint` in the markup. If you change a binding, update that text too.

## Conventions

- Plain ES2017+ JavaScript, no modules, no frameworks, no transpilation.
- Constants in `UPPER_SNAKE_CASE`; config objects are declared near the top of the script.
- Keep the game responsive to `prefers-reduced-motion` and to the mute and difficulty settings when adding effects or sounds.
- Use `announce()` to update the `aria-live` region for meaningful state changes (stage clears, game over, pause).
- Keep changes focused. Don't reformat unrelated code, and don't split the file without being asked.

## Git

- Default development branch for this work is `claude/gifted-tesla-rw1f53`. Do not push to other branches without explicit permission.
- Do not open pull requests unless the user asks for one.
