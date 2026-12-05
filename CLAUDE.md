# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small, dependency-free front-end project. Its only app is **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs as a single HTML5 canvas page.

## Repository layout

- `index.html` — the entire game: inline CSS (`<style>`), markup, and one inline `<script>` (IIFE). No build step, no bundler, no external assets (audio is synthesized with the Web Audio API; icons are inline SVG data URIs).
- `README.md` — minimal project title.
- `CLAUDE.md` — this file.

There is no `package.json`, no test suite, no linter, and no CI configuration in the repo.

## Running and verifying

- Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`).
- There is nothing to install or compile. Do not add a build toolchain or npm dependencies unless the user asks for it.
- No automated tests exist. For gameplay or UI changes, verify in a real browser (desktop keyboard and mobile/touch layout, which the page supports via on-screen controls).

## Code structure inside `index.html`

The script is wrapped in a single IIFE. Major sections, roughly in file order:

- **Storage keys** (`STORAGE_*`): `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`. Reads and writes to `localStorage` are wrapped as needed; keep new persisted settings under the `skyfighter.` prefix.
- **Config tables**: `DIFFICULTIES` (easy/normal/hard tuning: spawn rates, enemy speed, shot chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES` (grunt, interceptor, tank), and `BOSSES` (six boss designs cycled by stage).
- **Audio**: `ensureAudio()`, `beep()`, `noiseBurst()`, and the `sfx` table. Audio is created lazily on the first user gesture.
- **HUD / feedback**: `renderHearts`, `renderBombs`, `flashHit`, `flashBomb`, `showComboPop`, `showStageBanner`, `screenShake`, and the `announce()` live-region helper for screen readers.
- **Input**: keyboard (`keys` map, `keydown`/`keyup`), mouse on the canvas, and touch (virtual joystick in `#moveZone`, `#fireBtn`, `#bombBtn`).
- **Game state**: `resetGame()`, `update(dt)`, `spawnEnemy()`, `spawnBoss()`, `maybeSpawnPowerUp()`, `applyPowerUp()`, the combo/kill-chain score logic (`addScore`, `breakChain`), and `useBomb()`/`fireWeapon()`.
- **Bosses**: `BOSS_PATTERNS` (radial, aimed spread, columns, spiral, cross, homing, double ring), `updateBoss()`, and `killBoss()`.
- **Rendering**: `drawPlane`, `drawBossShip`, `drawClouds`, and `draw()`.
- **Main loop**: `loop(now)` clamps `dt` to 50 ms, updates and draws only while running and not paused, and feeds `trackPerf()`, which adapts effects to frame rate.

## Conventions

- Keep the game in one file unless the user asks for a split. Preserve the existing style: 2-space indentation, single quotes in JS, `const`/`let`, and section comments such as `// ---------- Name ----------`.
- Canvas logical size is `BASE_W` × `BASE_H` (480 × 720); `resize()` scales it to the viewport. Lay out new UI against that base size.
- Respect the reduced-motion option (`body.reduced-motion`) for any new screen shake, flashing, or pulsing effect.
- Keep mobile usable: the page sets `touch-action: none` and uses a fixed-viewport layout, so new controls must work with touch and must not require horizontal page scrolling.
- Accessibility: announce important state changes through `announce()` and keep buttons labelled (`title` / visible text).
- When adding a power-up, boss pattern, enemy type, or difficulty level, update the matching config table and the relevant switch/dispatch code together.

## Git workflow

- Default working branch for this session: `claude/gifted-tesla-h1btqf`. Commit and push there; do not push to other branches without explicit permission.
- Do not create pull requests unless the user explicitly asks for one.
- Keep commits focused. Describe user-visible behaviour changes in the commit message.
