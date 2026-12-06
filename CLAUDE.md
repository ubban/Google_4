# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small static web project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-'em-up written as a single self-contained HTML5 canvas page.

- `index.html` (~1,670 lines): the entire game. CSS is in one `<style>` block, markup in the body, and all game logic in one inline `<script>` block. There are no external dependencies, no bundler, and no build step.
- `README.md`: a one-line title only.

There is no `package.json`, no test suite, no linter, and no CI configuration.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server` and then visit `http://localhost:8000`). Nothing needs to be installed or compiled.

## Architecture of `index.html`

The inline script is organized roughly in this order. Keep new code in the matching section.

1. **DOM references**: `const` lookups of elements by id (`gameCanvas`, `overlay`, `hearts`, `bombs`, `bossBarFill`, and so on).
2. **Persistence keys**: `STORAGE_BEST`, `STORAGE_MUTE`, `STORAGE_DIFF`, and `STORAGE_REDUCED`, all prefixed `skyfighter.`. Changing a key orphans players' saved data, so treat these as stable.
3. **Tuning tables**:
   - `DIFFICULTIES` (`easy` / `normal` / `hard`): spawn rates, enemy speed, shoot chance, starting lives and bombs, boss HP multiplier.
   - `KILLS_PER_STAGE` (18): kills needed to advance a stage.
   - `THEMES`: six sky palettes that cycle per stage.
   - `ENEMY_TYPES`: `grunt`, `interceptor` (fast, weaving), and `tank` (4 HP, unlocks at stage 2).
   - `BOSSES`: six bosses, one per stage cycle, each with a name, palette, and `hpMul`.
4. **Audio**: a lazily created Web Audio context (`ensureAudio`). Sounds are synthesized with `beep` and `noiseBurst`; the `sfx` object maps game events to them. Respect `muted`.
5. **Feedback and HUD helpers**: `renderHearts`, `renderBombs`, `flashHit`, `showComboPop`, `showStageBanner`, `screenShake`, and an `announce()` function that writes to the screen-reader live region.
6. **Performance scaling**: `trackPerf` samples frame times and steps `quality` (0 full / 1 medium / 2 low) to reduce effects when frame rate drops.
7. **Input**: keyboard (`keys` map keyed by `e.code`), mouse/pointer targeting, and touch controls (a joystick plus fire and bomb buttons, shown on touch devices).
8. **Simulation**: `update(dt)` advances the world. It handles player movement and fire, spawns (`spawnEnemy`, `spawnBoss`), collisions, scoring and the kill-chain multiplier, and stage progression. `updateBoss(dt)` drives boss patterns.
9. **Rendering**: `draw()` renders each frame. Helpers include `drawPlane`, `drawBossShip`, `drawClouds`, and `spawnExplosion`.
10. **Game loop and lifecycle**: `loop(now)` runs under `requestAnimationFrame` and calls `update` then `draw`. `endGame()` shows the game-over overlay and records the best score.

### Controls

- Move: arrow keys or WASD. Fire: Space (hold for continuous fire).
- Bomb: `X` or either Shift key. Smart bombs clear the screen and damage bosses.
- Pause: `P` or Escape.
- Touch and mouse are supported alongside the keyboard.

### Game rules to keep in mind

- Weapons: Vulcan and Laser, each with 3 power levels.
- Power-ups include weapon level, bomb, and extra life.
- Scoring uses a kill-chain multiplier.
- Stages cycle through waves that end in a boss fight with a health bar.

## Conventions

- **Keep it a single file.** The project is deliberately dependency-free. Do not add a framework, bundler, or npm dependency unless the user asks for it.
- **Match the existing style.** Two-space indentation in the script, `const`/`let`, and small named functions. Tuning numbers belong in the tables at the top of the script, not scattered through logic.
- **Preserve accessibility hooks.** Keep the `prefers-reduced-motion` handling, the screen-reader live region used by `announce()`, and keyboard-reachable controls working when you change UI.
- **Preserve mobile behavior.** The layout must work on phone-sized viewports (`touch-action: none`, `viewport-fit=cover`, touch controls). Check touch changes at narrow widths.
- **Do not break saved data.** Changes to `skyfighter.*` storage keys or their value formats need a migration path.

## Verification

There is no automated test setup. After changing game logic or rendering, open the page in a browser and check at least:

1. The title overlay starts a game at each difficulty.
2. Movement, firing, bombs, and pause respond to input.
3. A stage completes and advances, and the boss fight appears and can be defeated.
4. Game over shows the final score and updates the best score.
5. Mute and reduced-motion toggles still work.
6. The layout is usable at a phone-sized viewport, with touch controls visible on touch devices.

If you add a test setup later, document the commands here.

## Git workflow

- Develop on the branch assigned for the session, and push with `git push -u origin <branch>`.
- Do not open a pull request unless the user explicitly asks for one.
- Write commit messages in the imperative mood and describe the gameplay or code change, not the file list.
