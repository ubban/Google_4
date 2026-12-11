# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small static web project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs as a single-page HTML5 canvas app.

- `index.html` — the entire game: markup, CSS (`<style>` block, ~lines 10–362), canvas element, and all JavaScript (`<script>` block, starting ~line 422). No build step, no dependencies, no bundler.
- `README.md` — minimal placeholder.

There is no `package.json`, test suite, linter, or CI config. Do not invent one unless asked.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`) and visit it. No install step is needed.

## Code layout inside `index.html`

The script is one non-module inline `<script>` with top-level `const`/`let` declarations and functions. Key sections, roughly in file order:

- **Config constants** — `STORAGE_*` keys (localStorage), `DIFFICULTIES` (easy/normal/hard tuning: spawn rates, enemy speed, shoot chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six boss definitions), `BASE_W`/`BASE_H` (480×720 logical canvas).
- **Audio** — Web Audio synthesized sound (`ensureAudio`, `beep`, `noiseBurst`, `panFor`). Audio context is created lazily on first user gesture.
- **HUD / feedback** — `renderHearts`, `renderBombs`, `flashHit`, `showComboPop`, `showStageBanner`, `screenShake`, and `announce` (writes to the `#srLive` aria-live region).
- **Input** — keyboard handlers on `window` (`keys[e.code]`), a virtual joystick and pointer handling for touch (`joystickStart/Move/End`, `canvasPointFromEvent`), `resize()` for responsive scaling.
- **Game state & flow** — `resetGame`, `update(dt)` (main simulation step), `loseLife`, `endGame`, `togglePause`, `useBomb`, `fireWeapon`, `applyPowerUp`.
- **Bosses** — `spawnBoss`, `updateBoss`, `killBoss`, and `BOSS_PATTERNS` (radial, spread, spiral, cross, homing, double-ring bullet patterns).
- **Rendering** — `draw()` and helpers (`drawPlane`, `drawBossShip`, `drawClouds`). `loop(now)` drives the `requestAnimationFrame` loop.

Keyboard controls currently wired: `Space` fires, `KeyP`/`Escape` pause, `KeyX`/`Shift` drop a smart bomb.

## Conventions

- **Keep it a single file** unless the user asks to split it. Don't add a build system, framework, or external CDN dependency without asking.
- **Preserve the existing style**: 2-space indentation, single quotes in JS, `const` by default, camelCase for functions, UPPER_SNAKE for config constants.
- **Persistence goes through the `STORAGE_*` keys** (`skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`). Keep new persisted settings under the same `skyfighter.` prefix. Reads and writes to `localStorage` can throw in private or restricted contexts; wrap new ones in `try/catch` if you add them.
- **Respect accessibility settings**: the game honors `prefers-reduced-motion` (or a user toggle) via the `reducedMotion` flag. `screenShake()` scales shake down to ~15% and shortens it when the flag is on. New screen-moving or flashing effects should go through the same flag.
- **Keep mobile working**: the layout must remain usable at phone width with touch controls. Test changes to input or layout with a touch-sized viewport as well as desktop.
- **Tune gameplay via the config tables** (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`) rather than hard-coding numbers in the update loop.

## Working in this repo

- Development branch: `claude/gifted-tesla-rr4hin`. Commit and push there; do not push to `main` without explicit permission.
- Make small, focused commits with a clear message describing the gameplay or UI change.
- There is no automated test suite. When you change game logic or rendering, verify it by loading `index.html` in a browser (a headless Chromium with Playwright works) and checking the affected screen or behavior, and say in your summary what you did and did not verify.
- Do not create pull requests unless the user explicitly asks for one.
