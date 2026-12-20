# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small static web project. Its only app is **Sky Fighter**, a
Raiden-style vertical shoot-'em-up that runs as a single HTML5 canvas page.

Files:

- `index.html` — the entire game: markup, CSS (`<style>`), and JavaScript (`<script>`) in one file (~1,670 lines).
- `README.md` — a one-line title; no setup or usage docs yet.

There is no package manager, build step, bundler, test suite, linter, or CI
configuration. Nothing needs to be installed.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static
server (for example `python3 -m http.server` from the repo root, then visit
`http://localhost:8000`). No compile step is required.

## Code structure (`index.html`)

- **Markup/CSS** (CSS lines ~10–358, markup ~360–421): HUD (score, best, multiplier, weapon, hearts,
  bombs), overlay card, touch controls, and the boss health bar. The layout is
  responsive; `resize()` scales the canvas to the viewport.
- **Config constants** (lines ~460–530, inside the `<script>` block starting at line 422): `STORAGE_*` keys, `DIFFICULTIES`
  (easy / normal / hard), `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes),
  `ENEMY_TYPES`, and `BOSSES`.
- **Persistence**: `localStorage` under the `skyfighter.*` keys
  (`bestScore`, `muted`, `difficulty`, `reducedMotion`). Every access should
  tolerate missing or unavailable storage.
- **Audio**: Web Audio API, created lazily by `ensureAudio()` on the first user
  gesture (browsers block autoplay). Sound effects are synthesized with
  `beep()` and `noiseBurst()`.
- **Input**: keyboard handlers on `window`, mouse/pointer steering on the
  canvas, and touch controls (joystick, FIRE, BOMB). `touch-action: none` is set
  to stop scrolling during play.
- **Game logic**: `update(dt)` advances the simulation. It handles weapon
  firing (`fireWeapon`), enemy spawning, power-ups, collisions, the kill-chain
  multiplier, bombs (`useBomb`), and bosses (`BOSS_PATTERNS`, `updateBoss`,
  `killBoss`). `loseLife()` and `endGame()` handle failure states.
- **Rendering**: `draw()` renders each frame. `drawPlane`, `drawBossShip`, and
  `drawClouds` do the sprite and parallax work.
- **Main loop**: `loop(now)` runs on `requestAnimationFrame`. `dt` is clamped to
  50 ms so the simulation doesn't jump after a stall. The loop does nothing
  while the game is paused or not running.

Everything lives in one IIFE (`'use strict'`), so no globals leak. Keep new
code inside that scope.

## Controls (from the in-game hint)

- Mouse: move to steer, click to fire
- Arrows / WASD: move; Space: fire
- X or Shift: bomb
- P or Esc: pause
- Mobile: drag left to fly, tap FIRE, tap BOMB

## Conventions

- Keep the game as a single self-contained HTML file unless the user asks for a
  split. Don't add a build system, framework, or dependencies without a clear
  reason.
- Use `const` and `let`, match the existing 2-space indentation and single
  quotes, and add small, focused helpers rather than large blocks.
- Use game constants in the existing config objects (`DIFFICULTIES`, `BOSSES`,
  and so on) instead of new magic numbers.
- Preserve accessibility hooks: the `srLive` live region (used by
  `announce()`) and the `prefers-reduced-motion` / `reducedMotion` handling.
- `update()` and `draw()` run every frame. Avoid allocating new objects or
  arrays inside them where reuse is easy.

## Verifying changes

No automated tests exist. After a change:

1. Open `index.html` in a browser (or serve it) and confirm there are no
   console errors.
2. Play one round on each difficulty if the change touches gameplay.
3. Check the mobile layout with touch emulation if the change touches markup,
   CSS, or touch controls.
4. For visual or interactive checks, use the `run` or `artifact-emulator`
   skills where they fit.

## Git

- Development branch: `claude/gifted-tesla-l3mnil`. Push there with
  `git push -u origin claude/gifted-tesla-l3mnil`.
- Commit messages are short and imperative, with a body describing the change
  when it's non-trivial (see the existing `Add Sky Fighter: ...` commit).
- Don't open a pull request unless the user asks for one.
