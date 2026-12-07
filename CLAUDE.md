# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo is a small, dependency-free browser game, **Sky Fighter** — a Raiden-style vertical shoot-'em-up.

- `index.html` — the entire game: inline `<style>`, markup, and a single inline `<script>` (~1,670 lines). There is no build step, bundler, package manager, or test suite.
- `README.md` — minimal project title.

Git: the default work branch for this session is `claude/gifted-tesla-dot6ex`. Commit history is short (`Initial commit`, then the Sky Fighter addition).

## Running the game

No build is needed. Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`) and visit it. Audio starts on the first user gesture (key press, tap, or click), which is required by WebAudio autoplay rules.

## Architecture (inside `index.html`)

The script is organized as sections marked with `// ---------- Name ----------` comments. Roughly in file order:

1. **Constants and storage keys** — `STORAGE_*` keys (`skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`), `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES`, `ENEMY_TYPES`, `BOSSES`.
2. **Adaptive performance** — `trackPerf(dt)` lowers a `quality` level (0 full, 1 medium, 2 low) when frame times are poor.
3. **Audio** — a WebAudio synth (`ensureAudio`, `beep`, `noiseBurst`). Sounds are generated at runtime; there are no audio asset files.
4. **HUD and feedback** — hearts, bombs, combo pops, stage banners, screen shake, hit/bomb flashes.
5. **Canvas sizing** — fixed logical size `BASE_W = 480`, `BASE_H = 720`, scaled by `resize()`.
6. **Input** — keyboard (`keys` map keyed by `e.code`), on-screen joystick and fire/bomb buttons for touch, and mouse/canvas pointer handling.
7. **Game state** — `resetGame()` initializes score, lives, bombs, stage, chain/multiplier, etc.
8. **Drawing** — `drawPlane`, `drawBossShip`, `drawClouds`, and the main `draw()`.
9. **Entities and rules** — `spawnEnemy`, `spawnBoss`, power-ups (`maybeSpawnPowerUp`, `applyPowerUp`), scoring (`addScore`, `breakChain`), bombs (`useBomb`), weapons (`fireWeapon`).
10. **Boss patterns** — `BOSS_PATTERNS` is indexed by boss design; pattern helpers are `fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`, `fireCross`, `fireHomingSeeded`, `fireDoubleRing`. `updateBoss` / `killBoss` drive boss phases.
11. **Lifecycle** — `loseLife`, `endGame`, `togglePause`.
12. **Main loop** — `loop(now)` runs on `requestAnimationFrame`, computing `dt` and calling `update(dt)` then `draw()`.

### Controls

- Keyboard: arrow keys / WASD to move, `Space` to fire, `X` / `Shift` for a smart bomb, `P` / `Esc` to pause.
- Touch: joystick on the left, fire and bomb buttons on the right (shown only on touch devices).
- Mouse: pointer movement over the canvas; mouse-down fires.

### Difficulty

`DIFFICULTIES` controls spawn rate, enemy speed, enemy fire chance, starting lives and bombs, and boss HP multiplier for `easy`, `normal` (default), and `hard`. Change tuning values there rather than scattering magic numbers through the code.

### Persistence

Only `localStorage` is used, under the `skyfighter.*` keys above. Reads are guarded by defaults (e.g. `Number(... ) || 0`). Keep new persisted settings under the same `skyfighter.` prefix.

## Conventions

- **Keep it dependency-free.** No external libraries, CDNs, or build tools unless the user asks for them. Visuals are drawn on `<canvas>` with procedural code; audio is synthesized. Do not add image or audio asset files without asking.
- **Single file.** Keep CSS, markup, and JS in `index.html` unless the user requests a split. Follow the existing section-comment style when adding code.
- **Match the existing style.** Two-space indentation, `const`/`let`, arrow functions for handlers, and `UPPER_SNAKE_CASE` for tuning constants.
- **Respect reduced motion and performance.** New visual effects should check `reducedMotion` and be reasonable under the adaptive `quality` levels.
- **Support touch and keyboard.** Any new control must work on both input paths, and the layout must stay usable on phone-sized screens (the page disables zoom and uses `touch-action: none`).
- **Use `e.code` for keys** to stay layout-independent, consistent with the current handler.

## Verifying changes

There is no automated test suite or linter. After editing, verify by:

1. Opening `index.html` in a browser (or serving it statically) and checking the browser console for errors.
2. Playing through the affected path: start a game, fire, use a bomb, trigger a stage transition or a boss, pause/resume, and die to game over.
3. Checking touch layout at a phone-sized viewport if the change touches HUD, controls, or sizing.
4. Confirming that settings (mute, difficulty, reduced motion) still persist across reloads.

For a quick syntax check of the inline script without a browser, you can extract the `<script>` block and run `node --check` on it.

## Git workflow

- Develop on the branch assigned for the session (currently `claude/gifted-tesla-dot6ex`) and push with `git push -u origin <branch>`.
- Do not open pull requests unless the user explicitly asks.
- Do not commit secrets or local settings files.
