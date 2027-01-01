# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this project is

**Sky Fighter** is a single-file, Raiden-style vertical shoot-'em-up that runs in the browser. There is no build step, no package manager, and no test suite.

- `index.html` — the entire game: markup (lines ~1–421), CSS (`<style>`, ~10–359), and JavaScript (`<script>`, ~422–1667) in one file.
- `README.md` — a placeholder; not a source of project documentation.

Open `index.html` directly in a browser to run the game. Nothing needs to be installed.

## Repository layout

```
index.html   # the whole game
README.md    # placeholder
CLAUDE.md    # this file
```

Do not introduce a build system, bundler, or framework unless the user asks for one. Keep the game as a self-contained static page.

## Code structure (inside `index.html`)

The script is one IIFE (`'use strict'`). Top-to-bottom it is organized as:

1. **DOM references** — `getElementById` lookups for HUD, overlay, touch controls, and buttons.
2. **Tuning tables** — `DIFFICULTIES` (spawn rate, enemy speed/fire chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE` (18), `THEMES` (six sky palettes, cycled per stage), `ENEMY_TYPES` (`grunt`, `interceptor`, `tank`), `BOSSES` (six bosses with colors and HP multipliers), `BOSS_PATTERNS` (bullet patterns).
3. **Persistence** — `localStorage` keys prefixed `skyfighter.` (`bestScore`, `muted`, `difficulty`, `reducedMotion`).
4. **Audio** — a small synthesized SFX layer (`beep`, `noiseBurst`, `sfx.*`) built on the Web Audio API. `ensureAudio()` must be called from a user gesture before sound plays.
5. **HUD and effects** — hearts/bombs rendering, combo popups, stage banner, screen shake, and flash.
6. **Input** — keyboard (arrows/WASD-style `keys` map, `Space` fires, `X`/`Shift` bomb, `P`/`Esc` pause), mouse (canvas follows pointer), and touch (joystick on the left, fire and bomb buttons on the right).
7. **Game state** — `resetGame()` initializes player, arrays of enemies/bullets/power-ups/explosions, and score.
8. **Simulation** — `update(dt)` advances everything; `updateBoss(dt)`, `applyPowerUp`, `fireWeapon`, and the `fire*` boss-pattern helpers live here.
9. **Rendering** — `draw()` plus `drawPlane`, `drawBossShip`, `drawClouds`. Rendering is pure canvas 2D.
10. **Main loop** — `loop(now)` clamps `dt` to 50 ms, calls `trackPerf` (adaptive `quality` level 0–2 based on frame time), then `update` and `draw`, and schedules itself with `requestAnimationFrame`.

Game-over persists the best score; pause is handled by `togglePause()`.

## Conventions

- **Keep it one file.** New code goes in the existing `<script>` and `<style>` blocks unless the user asks for a split.
- **Plain JavaScript, ES2017+ syntax already in use** (arrow functions, `const`/`let`, template literals, default params). Do not add transpilation or external dependencies, and do not load CDN scripts without asking.
- **Match the existing style:** 2-space indentation, single quotes in JS, `const` for tables and DOM refs, small named functions, and no comments that restate the code.
- **Tuning lives in the tables.** Prefer changing values in `DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, and `BOSS_PATTERNS` over hard-coding numbers in logic.
- **Respect the settings.** Reduced-motion (`reducedMotion`) should suppress screen shake and flashes; mute (`muted`) should silence all SFX. Check both when adding effects or sounds.
- **Time-based updates.** Movement and timers use `dt` (seconds). Do not tie logic to frame counts.
- **Accessibility.** Status messages go through `announce()` into the `#srLive` live region. Keep buttons as real `<button>` elements with labels.
- **Responsive canvas.** The logical size is `BASE_W × BASE_H` (480×720) and `resize()` scales it to the viewport. Coordinates in game logic use the base size, not CSS pixels.

## Verifying changes

There is no test runner or linter. To check a change:

1. Open `index.html` in a browser (or serve the folder with any static server) and confirm there are no console errors.
2. Exercise the affected path: start a game, fire, use a bomb, trigger a power-up, reach a stage boss, pause/resume, and game over.
3. Check both desktop (keyboard/mouse) and touch layouts if the change touches input or HUD.
4. For a syntax-only check of the inline script, you can extract the `<script>` block and run `node --check` on it.

If you cannot run the game in the environment, say so and describe what was verified by reading the code.

## Git

- Default development branch for automated work: `claude/gifted-tesla-n9nll7`. Push there only.
- Commit messages should be short, imperative, and describe the gameplay or code change.
- Do not create pull requests unless the user asks for one.

## Keeping this file current

Update this `CLAUDE.md` when the structure changes materially: a new file, a split of `index.html`, a new tooling choice, or a change to the line ranges or key bindings above. Keep it factual and short; do not record speculative plans.
