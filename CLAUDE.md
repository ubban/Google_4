# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small static web project. Its only game is **Sky Fighter**, a Raiden-style vertical shoot-'em-up, shipped as a single self-contained file: `index.html` (HTML, CSS, and JavaScript inline, no build step, no external dependencies).

Files:

- `index.html` — the entire game (~1,670 lines). Canvas-based rendering, Web Audio sound effects, `localStorage` for settings and best score.
- `README.md` — minimal project readme.
- `CLAUDE.md` — this file.

There is no `package.json`, bundler, test suite, or linter. Nothing needs to be installed.

## Running and verifying

- Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`).
- There are no automated tests. Verify changes by playing the game in a browser, ideally at both desktop and narrow/mobile viewport sizes, since the canvas scales to fit the window and has touch controls.
- Headless checks are acceptable (e.g. a Playwright script that loads the page and checks for console errors), but do not add test tooling to the repo unless asked.

## Architecture of `index.html`

The game lives in one IIFE inside a `<script>` block. Key sections, roughly in file order:

- **Constants** — `STORAGE_*` keys for `localStorage`, `DIFFICULTIES` (lives, bombs, spawn rates, enemy speed, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six named bosses cycled by stage).
- **Audio** — `ensureAudio()`, `beep()`, `noiseBurst()`, `panFor()`, and the `EXPLODE_SFX` map. Audio is created lazily on first user gesture; respect the mute toggle.
- **HUD and feedback** — `renderHearts`, `renderBombs`, `flashHit`, `flashBomb`, `showComboPop`, `showStageBanner`, `screenShake`. Reduced-motion mode (`reducedMotion`) should suppress shake and flashes.
- **Input** — keyboard (`keys[e.code]`), mouse (move to steer, click to fire), pointer/touch joystick (`joystickStart/Move/End`), and `canvasPointFromEvent`. Keys: arrows/WASD move, Space fires, P or Escape pauses, X or Shift drops a smart bomb.
- **Sizing** — `BASE_W = 480`, `BASE_H = 720` logical resolution; `resize()` scales the canvas to the viewport.
- **Game state** — `resetGame()` builds the `player` object (weapon `vulcan` or `laser`, `level`, `invuln`, etc.).
- **Entities and spawning** — `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, `spawnExplosion`.
- **Combat** — `fireWeapon`, `useBomb`, `addScore`, `breakChain` (combo multiplier), `loseLife`, `killBoss`, `endGame`.
- **Boss attacks** — `BOSS_PATTERNS` (radial, aimed spread, columns, spiral, cross, homing, double ring) driven by `updateBoss`.
- **Frame loop** — `update(dt)`, `draw()`, `loop(now)`. Rendering is pure canvas drawing (`drawPlane`, `drawBossShip`, `drawClouds`).

Persisted `localStorage` keys: `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`.

## Conventions

- Keep the game as a single file unless the user asks for a restructure. Do not introduce a build system, frameworks, or CDN dependencies without explicit approval.
- Keep all game logic inside the existing IIFE; do not add new globals.
- Match the existing style: 2-space indentation, `const`/`let`, descriptive camelCase function names, and named constant objects for tunable values. Prefer adding or adjusting entries in `DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, or `THEMES` over hard-coding numbers in logic.
- Use `dt`-based movement (frame-rate independent) for anything that moves over time.
- Any new user-facing control should work with both keyboard and touch, and should respect mute and reduced-motion settings.
- Keep `index.html` valid when opened directly from disk (no fetches, no module imports).

## Git workflow

- Develop on the branch assigned for the session (currently `claude/gifted-tesla-kwfbgp`). Do not push to other branches without explicit permission.
- Commit only when asked. Write concise commit messages describing the gameplay or code change.
- Do not create pull requests unless the user explicitly asks for one.
- Do not commit secrets or local settings files.

## Maintaining this file

Update this CLAUDE.md when the structure changes materially (new files, new build or test steps, new major sections in the game, changed controls or storage keys). Keep it factual and short; do not record one-off task details here.
