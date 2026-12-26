# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small, dependency-free front-end project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in the browser on a single `<canvas>`.

Files:

- `index.html` — the whole game: inline `<style>` (about lines 10–362), markup (canvas, HUD, overlays, touch controls), and one inline `<script>` (about lines 422–1668) wrapped in an IIFE.
- `README.md` — a one-line placeholder. Keep it accurate if the project description changes.
- `CLAUDE.md` — this file.

There is no build step, package manager, test suite, or linter configured. Do not add one unless the user asks.

## Running and checking changes

- Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`).
- Verify gameplay changes in a real browser, not only by reading the code. Playwright's Chromium is preinstalled in the cloud environment; launch it without extra options, and do not run `playwright install`.
- Test both desktop (keyboard) and touch controls when input code changes. Touch controls appear only on touch-capable devices, so emulate a touch device to check them.
- Check the browser console for errors after every change.

## Code architecture (`index.html`)

The script is a single IIFE with `'use strict'`. Everything is a closure over shared state; there are no modules and no globals.

Sections, in source order (line numbers approximate):

1. **DOM refs and constants** — cached element lookups and `STORAGE_*` localStorage keys (`skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`).
2. **Adaptive performance** — `trackPerf` samples frame time and steps a `quality` level (0–2) up or down.
3. **Tuning data** — `DIFFICULTIES` (spawn rate, enemy speed and fire chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES`, `BOSSES`. Most balance changes belong here, not in the logic.
4. **Audio** — `ensureAudio`, `beep`, `noiseBurst`, with sound effects keyed in `EXPLODE_SFX`. Audio is created lazily on first user gesture, which browsers require.
5. **HUD and feedback** — hearts/bombs rendering, hit flash, combo pop, stage banner, screen shake, mute and motion toggles, difficulty selection.
6. **Layout and input** — `resize` scales the `BASE_W × BASE_H` (480×720) logical playfield to the window. Keyboard state is kept in `keys[e.code]`; touch uses a virtual joystick plus fire and bomb buttons. Pointer coordinates go through `canvasPointFromEvent`, so keep that mapping when changing the canvas size.
7. **Game state** — `resetGame()` builds the initial state. `update(dt)` is the per-frame simulation; `draw()` renders it. `loop(now)` drives both through `requestAnimationFrame`, clamps `dt` to 50 ms, and skips update and draw while paused or not running.
8. **Entities and combat** — spawning (`spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`), `fireWeapon`, `useBomb`, `addScore` and the combo chain (`breakChain`), `loseLife`, and `endGame`.
9. **Bosses** — `BOSS_PATTERNS` is an array of bullet-pattern functions (radial, aimed spread, columns, spiral, cross, homing, double ring). `updateBoss` picks patterns and `killBoss` advances the stage.

Controls to keep in mind when changing input:

- Move: arrow keys or WASD. Fire: Space (held). Bomb: X or either Shift. Pause: P or Escape.
- Touch: left-side joystick, fire button, bomb button.

## Conventions

- **Single file.** Keep HTML, CSS, and JS in `index.html` unless the user asks for a split. Do not introduce a framework, bundler, or CDN dependency without asking.
- **Vanilla JS, ES2017+ style** — `const`/`let`, arrow functions, template literals, as the existing code uses. No transpilation.
- **Follow the existing style**: two-space indentation, single quotes in JS, a `// ---------- Section ----------` comment to start each section, and small named functions rather than large inline blocks.
- **Keep tuning in data.** Add new enemies, bosses, themes, and difficulty values as entries in the existing tables, and reuse the existing pattern helpers before writing new ones.
- **Persist settings only through the `STORAGE_*` keys** and keep the existing `skyfighter.*` prefix.
- **Accessibility:** respect `prefers-reduced-motion` (the `reducedMotion` flag and `reduced-motion` body class) when adding screen-shake, flashes, or other motion effects. Announce important state changes through the `srLive` live region.
- **Performance:** the game allocates per frame. Prefer reusing arrays and objects over creating new ones inside `update` and `draw`. When adding visual effects, consider the `quality` level and skip optional work at low quality.

## Working in this repo

- Develop on the branch named in the session instructions. Do not push to `main` without explicit permission.
- Make small, focused commits with clear messages that describe the gameplay or code change.
- Do not commit generated files, editor state, or `node_modules` (none is expected here).
- When changing balance values, state the before and after numbers in the commit message or PR description so they can be reviewed.
- Keep this file current. If you change the file layout, section structure, controls, or conventions above, update `CLAUDE.md` in the same commit.

## Out of scope unless asked

- Refactoring `index.html` into multiple files or modules.
- Adding a test framework, build tooling, or package manager.
- Changing the logical resolution (`BASE_W`, `BASE_H`) or the control scheme.
