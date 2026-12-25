# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small, dependency-free web project. Its only app is **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs as a single HTML5 canvas page.

- `index.html` — the whole game: inline `<style>`, markup, and one inline `<script>` IIFE (~1,670 lines).
- `README.md` — minimal project title; no setup instructions yet.

There is no `package.json`, build step, bundler, test suite, or linter. Do not add one unless the user asks.

## Running and checking changes

- Open `index.html` directly in a browser, or serve the folder with any static server (e.g. `python3 -m http.server`).
- There are no automated tests. Verify gameplay changes by running the page and playing through the affected path (start, shoot, bomb, stage transition, boss, pause, game over). Check both desktop (keyboard/mouse) and touch layouts when touching controls or HUD.
- Keep the page working without network access: all assets are inline (SVG favicon, canvas-drawn graphics, Web Audio sound effects). Do not add external CDNs, fonts, or images without asking.

## Code layout inside `index.html`

The script is one `'use strict'` IIFE. Sections, roughly in file order:

1. **DOM references** — `document.getElementById` lookups grouped at the top.
2. **Storage keys** — `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion` (all via `localStorage`).
3. **Adaptive performance** — `trackPerf` lowers render `quality` (0 full, 1 medium, 2 low) when frame time is poor.
4. **Tuning tables** — `DIFFICULTIES` (spawn rate, enemy speed, shot chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six bosses, cycled by stage).
5. **Audio** — lazily created Web Audio context (`ensureAudio`), `beep` / `noiseBurst` helpers, and the `sfx` table.
6. **HUD and feedback** — hearts, bombs, combo pop, stage banner, screen shake, hit flash, screen-reader announcements via `announce()`.
7. **Input** — keyboard (`keys`), touch joystick and buttons, and mouse steering/firing.
8. **Game state** — `resetGame`, `update(dt)`, `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, `applyPowerUp`, `useBomb`, `fireWeapon`, `addScore`/`breakChain`, `loseLife`, `endGame`, `togglePause`.
9. **Boss patterns** — `BOSS_PATTERNS` and the `fire*` helpers (radial, aimed spread, columns, spiral, cross, homing, double ring); `updateBoss` and `killBoss`.
10. **Rendering** — `draw()` with `drawPlane`, `drawBossShip`, `drawClouds`; `loop(now)` runs a variable-timestep update (`dt` capped at 0.05 s) and draw each frame.
11. **Startup** — `startBtn` handler and `requestAnimationFrame(loop)`.

Prefer adding new content to the existing tables (`ENEMY_TYPES`, `BOSSES`, `BOSS_PATTERNS`, `THEMES`, `DIFFICULTIES`) rather than hard-coding numbers in logic.

## Conventions

- Plain ES2015+ JavaScript and CSS in the single file. No frameworks, no modules, no transpilation.
- Keep the single-file structure unless the user asks for a split. If a split is requested, keep the page loadable from `index.html` with relative paths.
- Use `const` by default and `let` where reassignment is needed; keep the existing `'use strict'` IIFE scope — do not leak globals.
- Match the existing style: two-space indentation, single quotes in JS, short helper functions, and comments only where the intent is not obvious.
- Accessibility matters here: respect the reduced-motion toggle (`reducedMotion`) for shake, flash, and pulse effects, keep `aria-live` announcements for important state changes, and keep the mute and pause controls usable by keyboard.
- Mobile: the page locks viewport zoom and uses a fixed 480×720 logical canvas scaled by `resize()`. Keep touch targets large and avoid default scrolling/zooming on game controls.
- Persist only the four `skyfighter.*` keys. If you add a persisted setting, give it a `skyfighter.` prefix and read it with a safe default.

## Git workflow

- Default development branch for this repo: `claude/gifted-tesla-yd6pfp`. Do not push to other branches without explicit permission.
- Commit only when asked, or when the task calls for it. Write clear messages that describe the gameplay or code change.
- Do not open a pull request unless the user explicitly asks for one.
- Never force-push over commits you did not make in this session.

## Scope and safety

- Make the smallest change that meets the request. Do not refactor the game loop, rename tables, or reformat unrelated code as a side effect.
- Do not add dependencies, analytics, network calls, or third-party scripts.
- Do not commit local-only files such as `.env` or editor/OS junk.
