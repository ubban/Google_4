# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a Raiden-style vertical shoot-em-up built as a single-page HTML5 canvas game.

- `index.html` — the entire game: markup, CSS (`<style>`, ~lines 10–362), and JavaScript (`<script>`, ~lines 422–1667). No build step, no bundler, no external dependencies.
- `README.md` — minimal placeholder.

There is no package manifest, test suite, linter, or CI configuration in the repo.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`) and load it from localhost.

## Verifying changes

There are no automated tests. After editing, verify by:

1. Loading `index.html` in a browser and checking the browser console for errors.
2. Playing through the affected behavior (start, fire, bomb, pause, stage transitions, boss fight, game over) as relevant to the change.
3. For JS-only edits, a quick syntax check is worthwhile, e.g. extracting the `<script>` block and running `node --check` on it.

## Code structure (inside `index.html`)

The script is one IIFE. Major sections, in order:

- **Config constants** — `STORAGE_*` keys (localStorage), `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six boss definitions).
- **Persistence & settings** — best score, mute, difficulty, and reduced-motion are stored in localStorage under `skyfighter.*` keys. Every read/write should tolerate storage being unavailable.
- **Audio** — `ensureAudio()` lazily creates the WebAudio context (must be triggered by a user gesture), with `beep()`, `noiseBurst()`, and an `sfx` object.
- **HUD helpers** — hearts, bombs, hit flash, combo pops, stage banner, screen shake, `announce()` for screen readers.
- **Input** — keyboard (`keys[]` by `e.code`), touch joystick on the left zone, FIRE and BOMB buttons, and mouse steering/firing on the canvas.
- **Game state & update** — `resetGame()`, `update(dt)`, spawning (`spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`), collision (`rectsOverlap`), scoring with a kill-chain multiplier (`addScore`, `breakChain`), weapons (`fireWeapon`, power levels), bombs (`useBomb`), `applyPowerUp`, and lives (`loseLife`, `endGame`).
- **Boss logic** — `BOSS_PATTERNS` is an array of bullet-pattern functions (radial, aimed spread, columns, spiral, cross, homing, double ring); `updateBoss` and `killBoss` drive them.
- **Rendering** — `drawPlane`, `drawBossShip`, `drawClouds`, and `draw()`. Rendering is canvas-only.
- **Main loop** — `loop(now)` via `requestAnimationFrame`; `togglePause()`; start button handler at the end.

## Conventions

- Keep the game as a **single self-contained HTML file** unless the user asks for a restructure. Do not introduce a build tool or framework without being asked.
- Game balance lives in the constant tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`). Prefer tuning values there over hard-coding numbers in logic.
- Use `e.code` (physical key) for keyboard bindings, as the existing code does.
- Keep the existing 2-space indentation and the `// ---------- Section ----------` comment banners when adding sections.
- Gate any new audio behind `ensureAudio()` and respect the `muted` flag and `reducedMotion` setting for new visual effects (screen shake, flashes).
- Maintain mobile support: any new control must work with touch, and the layout is scaled to a `480×720` base via `resize()`.

## Controls (for reference when editing the hint text)

- Mouse: move to steer, click to fire.
- Arrows / WASD: move. Space: fire.
- X or Shift: bomb. P or Esc: pause.
- Mobile: drag left to fly, tap FIRE, tap BOMB.

The on-screen hint lives in `#controlsHint` in the markup; update it if controls change.

## Git

- Develop on the branch assigned for the session (currently `claude/gifted-tesla-j2x0hf`). Do not push to other branches without permission.
- Do not create pull requests unless explicitly asked.
