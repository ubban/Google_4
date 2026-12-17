# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small static web project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-'em-up written as a single-page HTML5 canvas app.

- `index.html` — the entire game: markup, CSS (`<style>` block, ~lines 10–362), and JavaScript (`<script>` block starting ~line 422, wrapped in one IIFE).
- `README.md` — one-line placeholder title.

There is no build system, package manager, bundler, test suite, or linter. Do not add one unless asked.

## Running the game

- Open `index.html` directly in a browser, or serve the folder with any static server (for example `python3 -m http.server`).
- No dependencies or install step are needed.

## Game architecture (inside `index.html`)

The script is one IIFE with these main parts, roughly in file order:

- **Config tables**: `DIFFICULTIES` (easy/normal/hard: spawn rate, enemy speed, lives, bombs, boss HP multiplier), `THEMES` (per-stage sky palettes), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six bosses, cycled per stage), `KILLS_PER_STAGE`, and `BOSS_PATTERNS` (bullet-pattern functions).
- **Audio**: `ensureAudio()` lazily creates the WebAudio context on first user gesture; `beep()`, `noiseBurst()`, and the `sfx` helpers synthesize all sounds (no audio files).
- **Input**: keyboard (`keys` map), mouse on the canvas, and touch controls (virtual joystick plus fire/bomb buttons).
- **Game state and logic**: `resetGame()`, `update(dt)`, `spawnEnemy()`, `spawnBoss()`, `fireWeapon()`, `useBomb()`, `applyPowerUp()`, `updateBoss(dt)`, `killBoss()`, `loseLife()`, `endGame()`.
- **Rendering**: `draw()` plus helpers such as `drawPlane()` and `drawBossShip()`. Rendering is pure canvas 2D with no sprite assets.
- **Loop**: `loop(now)` is driven by `requestAnimationFrame`. `dt` is clamped to 50 ms. Updates are skipped while `running` is false or `paused` is true.

Keep the game in a single file unless the user asks for a split. The IIFE keeps globals out of `window`; preserve that.

## Controls

| Action | Keyboard | Touch |
| --- | --- | --- |
| Move | Arrow keys or WASD | Virtual joystick |
| Fire (hold) | Space | Fire button |
| Smart bomb | X or Shift | Bomb button |
| Pause | P or Escape | Pause button |

## Persistence

`localStorage` keys (all prefixed `skyfighter.`):

- `skyfighter.bestScore`
- `skyfighter.muted`
- `skyfighter.difficulty`
- `skyfighter.reducedMotion`

Every `localStorage` read and write currently runs without a try/catch. If you touch storage code, consider wrapping it, since private browsing or blocked storage can throw.

## Conventions

- Keep to the existing style: 2-space indentation, `const`/`let`, single quotes in JS, and small named functions.
- Gameplay numbers belong in the config tables near the top of the script, not scattered through the logic.
- Accessibility features (`reducedMotion`, `aria-live` announcements via `announce()`, and the `srLive` region) should keep working when you change related UI.
- Mobile layout matters: the page uses `touch-action: none`, safe-area insets, and a resize handler. Check phone-sized viewports after UI changes.

## Git workflow

- Develop on branch `claude/gifted-tesla-j2z8zz`. Push with `git push -u origin claude/gifted-tesla-j2z8zz`.
- Do not open a pull request unless the user explicitly asks for one.
- Do not push to other branches without explicit permission.

## Verification

There are no automated tests. For changes to game logic or rendering, open the page in a browser (or use the Playwright setup available in the cloud environment) and confirm the affected behavior by playing or by driving the page, then check the browser console for errors.
