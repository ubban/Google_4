# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small static web project. Its main deliverable is **Sky Fighter**, a Raiden-style vertical shoot-'em-up played in the browser on an HTML5 `<canvas>`.

## Repository layout

| Path        | Purpose                                                                 |
|-------------|-------------------------------------------------------------------------|
| `index.html`| The entire game: inline CSS (`<style>`), markup, and inline JS (`<script>`). |
| `README.md` | Minimal project readme (title only).                                    |
| `CLAUDE.md` | This file.                                                              |

There is no build step, no bundler, no `package.json`, no test suite, and no linter configuration. Do not introduce one unless asked.

## Running and verifying

- Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`).
- There are no automated tests. Verify changes by loading the page and playing: check title/overlay, the difficulty selector, movement (keyboard and touch joystick), firing, bombs, pause, power-ups, stage transitions, and boss fights.
- For a headless check, Playwright with the pre-installed Chromium works; the page needs no network access.

## Architecture of `index.html`

The game script is one IIFE (`(function () { ... })();`) inside a single `<script>` tag. Keep new code inside that IIFE so it does not leak globals.

Key sections, roughly in file order:

- **Constants and tuning**: `DIFFICULTIES` (spawn rates, enemy speed, shoot chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES` (per-stage palettes), `ENEMY_TYPES`, `BOSSES`.
- **Persistence keys**: `localStorage` keys prefixed `skyfighter.` (`bestScore`, `muted`, `difficulty`, `reducedMotion`). Every storage access must be wrapped in `try/catch`, because storage may be unavailable (private windows, blocked site data).
- **Audio**: Web Audio helpers (`ensureAudio`, `beep`, `noiseBurst`, `panFor`). Audio is created lazily on first user gesture.
- **UI helpers**: HUD rendering (`renderHearts`, `renderBombs`), flashes, combo popups, stage banners, screen shake, mute and difficulty toggles, and a screen-reader `announce()` live region.
- **Layout and input**: `BASE_W = 480`, `BASE_H = 720` logical resolution, scaled by `resize()`. Keyboard state lives in `keys[e.code]`. Touch uses a virtual joystick (`joystickStart/Move/End`), and `canvasPointFromEvent` maps pointer coordinates into logical space.
- **Game state**: `resetGame()` builds the `player` and round state. `update(dt)` advances the simulation each frame; `draw()` renders; `loop(now)` drives both; delta time is clamped to 0.05 s per frame so a stalled tab cannot cause a large jump.
- **Weapons and bombs**: `fireWeapon()` (weapon types `vulcan` and `laser`, each with power levels), `useBomb()` (clears the screen and damages bosses).
- **Enemies and bosses**: `spawnEnemy()`, `spawnBoss()`, boss attack patterns in `BOSS_PATTERNS` (radial, aimed spread, columns, spiral, cross, homing, double ring), `updateBoss()`, `killBoss()`.
- **Power-ups and scoring**: `maybeSpawnPowerUp()` and `applyPowerUp()` (weapon swap/upgrade, bomb, extra life). Score uses a kill-chain multiplier managed by `addScore()` and `breakChain()`.
- **Lifecycle**: `loseLife()`, `endGame()`, `togglePause()`.

### Controls (for reference when editing input code)

- Move: arrow keys / WASD, mouse (move to steer), or touch joystick (drag left side).
- Fire: hold `Space`, hold the on-screen FIRE button, or hold the mouse button on the canvas.
- Bomb: `X` or Shift, or the on-screen BOMB button.
- Pause: `P` or `Escape`.

## Conventions

- **Single file**: keep the game self-contained in `index.html` unless the user asks for a split. Do not add external CDN scripts or fonts.
- **Style**: match the existing code: 2-space indentation, `const`/`let`, arrow functions for callbacks, and named tuning values in the constants block rather than magic numbers in logic.
- **Tuning changes**: prefer editing the `DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES` or `THEMES` tables over hard-coding new values in update/draw code.
- **Accessibility and mobile**: respect the reduced-motion setting when adding screen effects, keep touch targets usable, and keep `touch-action: none` on the canvas and body.
- **Visual changes**: keep the existing palette (deep blues with `#0b1d3a` / `#05122b` backgrounds, `#1976d2` accent) unless asked to restyle.

## Git and delivery

- Default development branch for this session: `claude/gifted-tesla-yr5soz`. Push there with `git push -u origin <branch>`.
- Write commit messages in the imperative mood with a short summary line, and describe the gameplay or code effect in the body when it is non-trivial.
- Do not create pull requests unless the user explicitly asks for one.
