# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

**Sky Fighter** is a Raiden-style vertical shoot-'em-up that runs in the browser on an HTML5 canvas. Players switch weapons, drop smart bombs, collect power-ups, and fight stage bosses.

The whole game is a single self-contained file, `index.html` (~1,670 lines), with inline `<style>` and a single inline `<script>`. There is no build step, no package manager, no bundler, no test suite, and no external dependencies. `README.md` is a placeholder.

## Repository layout

- `index.html` — the entire game: markup, CSS, and JavaScript.
- `README.md` — minimal placeholder.
- `CLAUDE.md` — this file.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server, for example:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000/index.html
```

There is nothing to install or compile.

## Code architecture (inside `index.html`)

The script is one block of plain JavaScript with top-level `const`/`let` state and named functions. Key regions, in roughly the order they appear:

- **Persistence keys** (`skyfighter.*` in `localStorage`): best score, mute, difficulty, and reduced-motion. All reads and writes go through `localStorage` directly.
- **Performance scaling**: `quality` (0 full, 1 medium, 2 low) is adjusted by `trackPerf(dt)`.
- **Tuning tables**: `DIFFICULTIES` (spawn rate, enemy speed, shot chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES`, `ENEMY_TYPES`, and `BOSSES`. Balance changes usually belong here rather than in the logic.
- **Audio**: lazily created `AudioContext` (`ensureAudio`) with `beep` and `noiseBurst` helpers. Sound effects are keyed by name (e.g. `EXPLODE_SFX`). Audio must start from a user gesture.
- **HUD and feedback**: `renderHearts`, `renderBombs`, `showComboPop`, `showStageBanner`, `screenShake`, `flashHit`, `flashBomb`, and `announce` (screen-reader text).
- **Layout**: `resize()` fits a fixed logical canvas (`BASE_W` = 480, `BASE_H` = 720) to the viewport.
- **Input**: keyboard (`keys[e.code]`), mouse (`canvasPointFromEvent`, `mouseActive`), a touch joystick (`joystickStart/Move/End`), and on-screen FIRE and BOMB buttons. The mouse and touch handlers feed the same `firing` and movement state.
- **Game state**: `score`, `lives`, `bombCount`, `stage`, `kills`, `chain`/`multiplier`, `running`/`paused`/`gameOver`. `resetGame()` initializes everything for a new run.
- **Entities and spawning**: `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, `spawnExplosion`, with collision via `rectsOverlap`.
- **Combat**: `fireWeapon`, `useBomb`, `applyPowerUp`, `addScore`, `breakChain`, `loseLife`, `endGame`, `togglePause`.
- **Boss attacks**: a set of bullet-pattern helpers (`fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`, `fireCross`, `fireHomingSeeded`, `fireDoubleRing`) referenced from `BOSS_PATTERNS`, driven by `updateBoss` and `killBoss`.
- **Rendering**: `drawPlane`, `drawBossShip`, `drawClouds`, `draw()`. Drawing is done with canvas primitives only; there are no sprite assets.
- **Main loop**: `update(dt)` then `draw()`, scheduled from `loop(now)` with a delta-time clamp.

## Conventions

- Keep everything in `index.html` unless the user asks for a split. Do not introduce a build tool, framework, or npm dependency without an explicit request.
- Stay with vanilla JavaScript and the existing style: 2-space indentation, `const`/`let`, named functions, and single quotes.
- Put tunable numbers in the existing constant tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, etc.) instead of scattering magic numbers through the logic.
- Keep the game playable on phones: the layout uses `clamp()`/`vw` sizing, `viewport-fit=cover`, safe-area insets, and touch controls. Preserve these when changing the HUD or controls.
- Respect the `reducedMotion` and `muted` settings when adding effects or sounds.
- Any new persisted setting should use the `skyfighter.` key prefix and be wrapped so it still works if `localStorage` is unavailable or throws.
- Keep controls text (`#controlsHint`) in sync with any change to key bindings.

## Verifying changes

There is no automated test suite or linter. To verify a change:

1. Open `index.html` in a browser (or serve it locally) and check the browser console for errors on load.
2. Play a run: move, fire, switch power-ups, use a bomb, lose a life, reach a boss, and reach game over.
3. Check pause (`P`/`Esc`), mute, difficulty switching, and best-score persistence across reloads.
4. For layout changes, check a narrow phone-sized viewport as well as desktop.

A JavaScript syntax check is also useful after editing the script block, for example by extracting the `<script>` contents into a temporary file and running `node --check` on it.

## Git

- Development happens on the branch designated for this session (currently `claude/gifted-tesla-og43r5`). Do not push to other branches without explicit permission.
- Commit messages are short and imperative, in the style of the existing history (e.g. `Add Sky Fighter: Raiden-style vertical shoot-em-up game`).
- Do not create pull requests unless the user explicitly asks for one.
