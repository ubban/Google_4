# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

`Google_4` is a small, dependency-free static web project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-'em-up rendered on a `<canvas>`.

| File | Purpose |
| --- | --- |
| `index.html` | The entire game: markup, CSS (`<style>`, ~lines 10–359), and JavaScript (`<script>`, ~lines 422–1667). |
| `README.md` | One-line placeholder. Not authoritative for behaviour. |

There is no build step, package manager, test suite, or linter. Open `index.html` directly in a browser to run the game.

## Running and verifying

- Run: open `index.html` in a modern browser (or serve the directory with any static server, e.g. `python3 -m http.server`).
- There are no automated tests. Verify changes by playing the game in a browser: start, fire, collect power-ups, use a bomb, reach a stage boss, pause/resume, game over, and check the best score persists after reload.
- Check both keyboard and touch paths if you touch input code, and check mute/reduced-motion toggles if you touch audio or effects.

## Architecture of `index.html`

Everything JavaScript lives in one IIFE (`(function () { 'use strict'; ... })();`), so nothing leaks onto `window`. Keep new code inside it.

Major sections, in file order:

1. **DOM references** — `document.getElementById(...)` lookups for HUD, overlay, touch controls, and buttons.
2. **Persistence keys** — `localStorage` keys prefixed `skyfighter.`: `bestScore`, `muted`, `difficulty`, `reducedMotion`.
3. **Adaptive performance** — `trackPerf(dt)` samples frame times over 45 frames and steps a `quality` level (0 full, 1 medium, 2 low) up or down to hold ~40–56 FPS.
4. **Tuning tables** —
   - `DIFFICULTIES` (`easy` / `normal` / `hard`): spawn rates, enemy speed, enemy shoot chance, starting `lives`, starting `bombs`, and `bossHpMul`.
   - `KILLS_PER_STAGE = 18`: kills needed before a boss fight.
   - `THEMES`: six sky palettes that cycle per stage.
   - `ENEMY_TYPES`: `grunt`, `interceptor` (weaving), `tank` (4 HP, unlocks at stage 2).
   - `BOSSES`: six bosses (VANGUARD, BEHEMOTH, SPECTER, DREADNOUGHT, WRAITH, TITAN) with colours and `hpMul`.
5. **Audio** — a lazily created `AudioContext` (`ensureAudio()`), with `beep()` and `noiseBurst()` primitives and an `sfx` object of named effects. Audio is created only after a user gesture (browser autoplay policy), so call `ensureAudio()` from input handlers.
6. **HUD / feedback helpers** — `renderHearts`, `renderBombs`, `flashHit`, `showComboPop`, `showStageBanner`, `screenShake`, and `announce()` for the `aria-live` region.
7. **Input** — keyboard (`keys` map; `KeyP`/`Escape` pause; `KeyX`/`Shift` bomb; `Space` fire), touch joystick + fire/bomb buttons, and mouse (move to steer, hold to fire).
8. **Game state and loop** — `resetGame()`, `update(dt)` (movement, spawning, collisions, scoring), `draw()`, and `loop(now)` driven by `requestAnimationFrame`.
9. **Weapons and power-ups** —
   - `fireWeapon()` supports two weapons, `vulcan` and `laser`, each with levels 1–3 (wider spread at higher levels).
   - Power-ups (`maybeSpawnPowerUp`): `life`, `bomb`, `weapon`. `applyPowerUp` upgrades the weapon level, and cycles to the other weapon after level 3.
10. **Bosses** — `spawnBoss()`, `BOSS_PATTERNS` (radial, aimed spread, columns, spiral, cross, homing, double ring), `updateBoss(dt)`, `killBoss()`. Boss fights are triggered in `update` once `stageKills >= KILLS_PER_STAGE`.
11. **Lifecycle** — `loseLife()`, `endGame()` (writes best score), `togglePause()`.
12. **Startup** — the start button handler and the initial `requestAnimationFrame(loop)`.

### Conventions used in this file

- Plain ES2015+ JavaScript, no modules, no frameworks, no transpilation. Use `const`/`let`, arrow functions, and template literals as the existing code does.
- Entities are plain objects in arrays (`bullets`, `enemies`, `powerUps`, `explosions`, …) with `x`, `y`, `w`, `h`; collision uses the `rectsOverlap(a, b)` helper.
- Game-time updates use `dt` (seconds). Keep new movement frame-rate independent.
- Gameplay numbers belong in the tuning tables at the top of the script, not scattered through logic.
- Respect the accessibility features: `reducedMotion` should reduce screen shake and flashes; `announce()` should be used for important state changes; `muted` must silence all `sfx`.
- Keep the canvas logical size at `BASE_W = 480`, `BASE_H = 720`; `resize()` scales it to the viewport.

## Working in this repo

- Default branch for development: follow the task's branch instructions (currently `claude/gifted-tesla-ghn5vn`). Do not push to other branches without explicit permission.
- Make small, focused commits. Describe the gameplay or UI effect in the commit message.
- Don't add dependencies or a build system unless the user asks; the project is intentionally a single self-contained HTML file.
- If you split the game into multiple files later, update this document (file table and architecture section) in the same change.
- Keep this `CLAUDE.md` accurate: if you rename a major section, change a tuning table, or add a feature, update the relevant part here.
