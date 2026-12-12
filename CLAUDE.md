# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small static web project. Its only game is **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in the browser on an HTML5 `<canvas>`.

- The whole app lives in **`index.html`** (~1,670 lines): inline `<style>`, the canvas and HUD markup, and one inline `<script>` block.
- `README.md` is a placeholder with no setup instructions.
- There is **no build step, no package manager, no bundler, and no test suite**. Do not add a framework or toolchain unless asked.
- Fonts and assets are inline. The favicon is an inline SVG data URI. Keep it that way: no external network dependencies.

## Running and verifying

- Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`).
- There are no automated tests. Verify changes by playing in a browser. Check keyboard controls, touch controls (the joystick and fire/bomb buttons), pause, difficulty switching, and a stage transition into a boss fight.
- For visual or layout changes, check both a desktop viewport and a phone-sized viewport. The game scales to fit the window, and the viewport meta disables user scaling.

## Code layout inside `index.html`

The script is one IIFE-style block with no modules. Sections appear roughly in this order:

1. **Persistence keys**: `STORAGE_BEST`, `STORAGE_MUTE`, `STORAGE_DIFF`, `STORAGE_REDUCED`. All use the `skyfighter.*` prefix.
2. **Audio**: `ensureAudio()`, `beep()`, `noiseBurst()`, and the `sfx` helpers. Audio is generated with the Web Audio API, not sample files. Sound is muted with the `muted` flag.
3. **Tuning data** (top-level `const`s, the main place to balance the game):
   - `DIFFICULTIES`: `easy` / `normal` / `hard`, with spawn rates, enemy speed, shoot chance, lives, bombs, and a boss HP multiplier.
   - `KILLS_PER_STAGE` (18): kills needed to advance a stage.
   - `THEMES`: six stage sky palettes, cycled per stage.
   - `ENEMY_TYPES` and `BOSSES`.
   - `BOSS_PATTERNS`: boss attack patterns (radial, aimed spread, columns, spiral, cross, homing, double ring).
4. **Input**: keyboard (`keys[e.code]`), touch joystick plus fire/bomb buttons, and mouse on the canvas.
5. **Game state**: `resetGame()`, then `update(dt)`, which runs game logic, followed by `draw()` and `drawPlane` / `drawBossShip`.
6. **Systems**: spawning (`spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`), weapons (`fireWeapon`, `applyPowerUp`), bombs (`useBomb`), scoring with the kill-chain multiplier (`addScore`, `breakChain`), and life and game-over flow (`loseLife`, `endGame`, `killBoss`, `togglePause`).
7. **Loop**: `loop(now)` runs on `requestAnimationFrame`. `dt` is computed from timestamps. Keep frame-rate-independent logic based on `dt`.

## Conventions

- **Keep it a single file.** New game code goes into the existing `<script>` block unless the user asks for a split. Don't introduce `import` statements or build outputs.
- **Use the tuning objects, not magic numbers.** Difficulty-dependent values belong in `DIFFICULTIES`. Stage content belongs in `THEMES`, `ENEMY_TYPES`, or `BOSSES`.
- **Respect reduced motion.** The `reducedMotion` flag (from the OS preference or the user's toggle) gates screen shake and similar effects. New visual effects that move the screen should honor it.
- **Respect mute.** Any new sound must go through the existing `beep` / `noiseBurst` / `sfx` helpers so the mute toggle applies.
- **Persist with `localStorage` under `skyfighter.*` keys only.** Wrap storage reads and writes so the game still works if storage is unavailable, such as in private browsing.
- **Keep the mobile layout working.** The HUD is a flex-wrap pill row. Use `clamp()` sizing and `env(safe-area-inset-*)` for notches, as the existing CSS does.
- **Match the existing style.** Two-space indentation, single quotes in JavaScript, `const` by default, and short descriptive function names. Keep comments sparse and explain why, not what.
- **No new dependencies.** No npm packages, CDN scripts, or external fonts without an explicit request.

## Git and workflow

- Develop on the branch assigned for the session (currently `claude/gifted-tesla-wxv0sj`). Don't push to other branches without permission.
- Commit only when asked, or when the task's instructions call for it. Keep commits focused, and describe the gameplay or UI change in the subject line.
- Don't commit secrets or local settings files.
- Don't open a pull request unless explicitly asked.

## When in doubt

- Ask before large restructures, such as splitting `index.html` into modules, adding a build system, or changing the game's core rules.
- For balance changes, prefer editing the tuning objects over changing logic.
