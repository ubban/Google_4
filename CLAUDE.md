# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small static web project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-'em-up written as a single-page HTML5 canvas game.

- `index.html` — the entire game: markup, CSS (inline `<style>`), and JavaScript (one inline `<script>` wrapped in an IIFE). ~1,700 lines.
- `README.md` — placeholder; contains no setup instructions.

There is no build step, no package manager, no bundler, no test suite, and no linter configured. Do not add one unless asked.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`). No dependencies need to be installed.

## Architecture (inside `index.html`)

- **Rendering:** a single `<canvas id="gameCanvas">` drawn with the 2D context. Logical resolution is `BASE_W = 480`, `BASE_H = 720`; `resize()` scales the canvas to fit the viewport.
- **Main loop:** `loop(now)` is driven by `requestAnimationFrame`, calling `update(dt)` then `draw()`. `trackPerf(dt)` monitors frame time.
- **Game state:** plain module-level `let` variables inside the IIFE (score, lives, bombs, weapon level, enemies, bullets, boss, etc.). `resetGame()` reinitialises them.
- **Config tables** (near the top of the script — tune balance here rather than in logic):
  - `DIFFICULTIES` — spawn rates, enemy speed/shoot chance, starting lives and bombs, boss HP multiplier for `easy` / `normal` / `hard`.
  - `KILLS_PER_STAGE` — kills needed to advance a stage.
  - `THEMES` — sky gradients, cloud/sun colours and names, cycled per stage.
  - `ENEMY_TYPES` — `grunt`, `interceptor`, `tank` (size, HP, speed, score, minimum stage).
  - `BOSSES` — per-boss colours, name, and HP multiplier.
  - `BOSS_PATTERNS` — bullet patterns (radial, aimed spread, columns, spiral, cross, homing, double ring).
- **Audio:** Web Audio API, created lazily by `ensureAudio()` on first user gesture (browsers require this). Sound helpers: `beep()`, `noiseBurst()`, `panFor()`.
- **Input:** keyboard (`keys[e.code]`), mouse/touch via `canvasPointFromEvent`, and an on-screen joystick (`joystickStart/Move/End`) for mobile.
- **Persistence:** `localStorage` keys prefixed `skyfighter.` — `bestScore`, `muted`, `difficulty`, `reducedMotion`. Access is not wrapped in try/catch today; keep that in mind if you touch it.

## Controls (for reference when changing input code)

- Move: arrow keys or WASD (`keys[...]` checks in `update()`), mouse, or touch/joystick.
- Fire: hold `Space` or hold the pointer/touch (`wantsFire = keys['Space'] || firing`); see `fireWeapon()`.
- Bomb: `X` or Shift (`useBomb()`).
- Pause: `P` or `Escape` (`togglePause()`).

## Conventions

- Keep the game in the single `index.html` file unless the user asks for a split. Don't introduce frameworks or CDN dependencies.
- Match the existing style: 2-space indentation, `const` for config tables, `function` declarations inside the IIFE, and short `camelCase` helper names.
- Balance changes belong in the config tables above; avoid hard-coding new magic numbers in `update()` or `draw()` when a table fits.
- Respect the `reducedMotion` setting when adding screen shake, flashes, or other motion effects.
- Keep mobile working: the layout uses `viewport-fit=cover`, safe-area insets, and `touch-action: none`. Test any HUD or input change at phone width.

## Verifying changes

There are no automated tests. For gameplay or UI changes:

1. Open `index.html` in a browser (or a local static server).
2. Check the affected path manually: start a game, exercise the changed mechanic, pause/resume, use a bomb, and confirm game over and best-score persistence still work.
3. For layout changes, check both desktop and a narrow phone-sized viewport.

## Git

- Development branch for this work: `claude/gifted-tesla-r0l2ez`. Do not push to other branches without explicit permission.
- Do not open pull requests unless the user asks for one.
