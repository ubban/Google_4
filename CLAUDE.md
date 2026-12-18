# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a Raiden-style vertical shoot-'em-up built as a single-page HTML5 canvas game.

- `index.html` — the entire game: markup, CSS (inline `<style>`), and JavaScript (inline `<script>`, wrapped in an IIFE).
- `README.md` — minimal project readme.

There is no build step, package manager, bundler, framework, or test suite. Do not add one unless asked.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`) and visit it. No install is needed.

## Code layout (inside `index.html`)

The inline script is organized into commented sections. Key anchors (approximate line numbers; they drift as the file changes):

- **Config constants** (~line 463–527): storage keys (`skyfighter.*`), `DIFFICULTIES` (spawn rates, enemy speed/shoot chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES`, `ENEMY_TYPES`, `BOSSES`.
- **Persistence**: best score, mute, difficulty, and reduced-motion are stored in `localStorage` under the `skyfighter.*` keys. Keep reads/writes guarded so the game still works if storage is unavailable.
- **Audio** (~line 545+): WebAudio synthesized sound effects (`beep`, `noiseBurst`). Audio is created lazily via `ensureAudio()` on the first user gesture.
- **HUD / UI feedback**: `renderHearts`, `renderBombs`, `flashHit`, `showComboPop`, `showStageBanner`, `screenShake`, and an `announce()` helper for screen readers.
- **Input**: keyboard (`keys` map, `keydown`/`keyup`), mouse (steer and click-to-fire on the canvas), and touch (virtual joystick in `moveZone`, `fireBtn`, `bombBtn`).
- **Game state**: `resetGame()`, `update(dt)` (main simulation step), `updateBoss(dt)`, `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, `applyPowerUp`.
- **Weapons and bombs**: `fireWeapon()` (Vulcan/Laser, 3 power levels), `useBomb()` (limited smart bombs that clear the screen and damage bosses).
- **Boss patterns**: `BOSS_PATTERNS` and helpers such as `fireRadial`, `fireAimedSpread`, `fireCross`, `fireHomingSeeded`, `fireDoubleRing`.
- **Rendering**: `drawPlane`, `drawBossShip`, and the background/parallax layers.
- **Adaptive quality**: `trackPerf(dt)` lowers or raises a `quality` level based on the average frame time over 45 frames.

## Gameplay rules to preserve

- Game logic is driven by a fixed-ish `dt` from the main loop; keep simulation in `update(dt)`, and keep drawing separate.
- Stages advance every `KILLS_PER_STAGE` kills and end in a boss fight with a multi-pattern health bar.
- The kill-chain score multiplier resets via `breakChain()`.
- Difficulty changes must go through `setDifficulty()` so the stored value and the live settings stay in sync.
- The canvas is logical size `BASE_W × BASE_H` (480 × 720) and is scaled by `resize()`. Coordinates should be written in logical units.

## Controls (for reference when editing hints)

- Move: mouse, Arrow keys, or WASD. Fire: click/hold or Space. Bomb: X or Shift. Pause: P or Esc.
- Mobile: drag left to fly, tap FIRE, tap BOMB.
- The on-screen hint is in `#controlsHint`; update it if controls change.

## Conventions

- Keep the game as a single self-contained HTML file unless the user asks for a restructure.
- Use plain ES2017+ JavaScript and the existing style: `const`/`let`, arrow functions, 2-space indentation, single quotes in JS.
- Do not introduce external CDN dependencies or network calls without asking.
- Preserve mobile behavior: `touch-action: none`, safe-area insets, and no horizontal scroll.
- Respect the `reducedMotion` setting when adding new screen shake, flashes, or particle effects.

## Verifying changes

There are no automated tests. After editing `index.html`:

1. Check the inline script parses, e.g. extract the `<script>` block and run `node --check` on it.
2. Open the page in a browser (or use the Playwright install available in the environment) and confirm the title screen, a full start-to-game-over loop, pause, bomb, and boss stage still work.
3. Check mobile layout at a phone-sized viewport.

## Git workflow

- Develop on the branch assigned for the session. Do not push to `main` without explicit permission.
- Write clear commit messages describing the gameplay or UI change.
- Do not create pull requests unless explicitly asked.
