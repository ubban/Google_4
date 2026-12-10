# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 contains **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs as a single static HTML5 canvas page.

- Entry point: `index.html` (about 1,670 lines, all CSS and JavaScript inline).
- `README.md` is a placeholder. Keep it minimal unless the user asks for documentation.
- There is no build step, package manager, bundler, test suite, or linter. Do not add one unless asked.

## Running and verifying

- Open `index.html` directly in a browser, or serve the folder with any static server (for example `python3 -m http.server`).
- There are no automated tests. Verify gameplay changes by loading the page in a browser and playing it. Check the desktop keyboard controls and, where relevant, the touch controls at phone width.
- After editing, confirm the inline `<script>` still parses. A quick check is to open the page in a headless browser and watch the console for errors.

## Code structure of `index.html`

The file has three parts, in order:

1. **`<style>`** (about lines 10–362): all CSS. Layout uses a fixed 480×720 logical play area (`BASE_W`, `BASE_H`) that is scaled to fit the viewport in `resize()`.
2. **Markup** (about lines 363–421): HUD pills, overlays, touch controls, and the `<canvas id="gameCanvas">`. Every element the script uses is looked up by ID at the top of the script.
3. **One IIFE `<script>`** (starts about line 422): everything runs inside `(function () { 'use strict'; ... })()`. Keep new code inside that wrapper. Do not add globals.

Main sections inside the script, roughly in file order:

- **Config tables**: `DIFFICULTIES`, `THEMES` (six stage backdrops that cycle), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six bosses), `BOSS_PATTERNS`, and `KILLS_PER_STAGE`. Balance changes belong here first.
- **Audio**: a Web Audio `sfx` object built from `beep()` and `noiseBurst()`. It is created lazily by `ensureAudio()`, which must run from a user gesture.
- **Input**: keyboard (`keys[e.code]`), a touch joystick, and fire and bomb buttons. The mouse also moves the ship on the canvas.
- **Game state and loop**: `resetGame()`, `update(dt)`, `draw()`, and `loop(now)`. `update` and `draw` are separate; keep them that way.
- **Weapons, power-ups, bombs, and bosses**: `fireWeapon()`, `applyPowerUp()`, `useBomb()`, `updateBoss()`, `killBoss()`.
- **Adaptive quality**: `trackPerf()` lowers the `quality` level (0 full, 1 medium, 2 low) when frame time is high. Effects should respect it.
- **Persistence**: `localStorage` keys `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, and `skyfighter.reducedMotion`.

## Conventions

- **Plain HTML, CSS, and JavaScript only.** Do not introduce frameworks, npm dependencies, or external scripts or stylesheets. Everything stays inline in `index.html`.
- **Keep the single-file design.** Splitting the game into multiple files is a bigger change than most requests call for. Ask first.
- **Use the existing patterns.** Look up DOM nodes once at the top, use `const` for config, and keep names in the existing camelCase style. Constants that act as config use UPPER_SNAKE_CASE.
- **Use `localStorage` through the `STORAGE_*` constants.** Wrap new reads and writes so the game still works when storage is unavailable, as the existing code effectively does.
- **Respect the reduced-motion setting.** Screen shake, flashes, and similar effects should check `reducedMotion` (also set through the `reduced-motion` body class).
- **Keep audio gated.** Sound calls must go through the existing `sfx` helpers so that mute and the lazily created `AudioContext` keep working.
- **Mobile first.** Touch handlers use `{ passive: false }` where they call `preventDefault()`. Keep `touch-action: none` on the game surfaces.
- **Comments.** Use short section comments like `// ---------- Name ----------` to match the file. Do not add long explanatory comments unless the logic is non-obvious.

## Git workflow

- Develop on the branch assigned to this session (currently `claude/gifted-tesla-8v6hei`). Do not push to other branches without explicit permission.
- Commit only when asked. Write clear, imperative commit subjects that describe the gameplay or code change.
- Do not open a pull request unless the user explicitly asks for one.

## Things to avoid

- Do not add a build system, package.json, or test framework unprompted.
- Do not rename the localStorage keys. Doing so would reset players' saved best scores and settings.
- Do not commit generated or downloaded files such as screenshots or `node_modules`.
