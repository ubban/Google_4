# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small, dependency-free browser game: **Sky Fighter**, a Raiden-style vertical shoot-'em-up. The entire game lives in a single file, `index.html`, which contains the markup, CSS, and JavaScript inline.

| File | Purpose |
| --- | --- |
| `index.html` | The whole game: HTML (~lines 1–420), CSS (`<style>`, ~lines 10–359), JavaScript (`<script>`, ~lines 422–1667) |
| `README.md` | Placeholder readme (currently a title and a stray timestamp) |

There is no build step, package manager, test suite, linter, or CI configuration. Do not add one unless asked.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server, for example:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000/index.html
```

## Code architecture (`index.html`)

The script is a single IIFE (`(function () { ... })();`) that holds all state as module-level `let`/`const` variables. Major sections, in source order:

- **Config tables**: `DIFFICULTIES` (spawn rates, enemy speed, shoot chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES` (sky palettes per stage, cycled), `ENEMY_TYPES` (`grunt`, `interceptor`, `tank`), `BOSSES` (six bosses, cycled by stage), `BOSS_PATTERNS` (per-boss attack scripts built from `fire*` helpers).
- **Persistence**: `localStorage` keys prefixed `skyfighter.` (`bestScore`, `muted`, `difficulty`, `reducedMotion`). Keep these key names stable; changing them silently resets players' saved data.
- **Audio**: a lazily created `AudioContext` (`ensureAudio`) with synthesized sounds (`beep`, `noiseBurst`, the `sfx` object). Audio must start from a user gesture; call `ensureAudio()` from input handlers.
- **Input**: keyboard (`keys` map; arrows/WASD move, Space fires, X/Shift bomb, P/Esc pause), mouse (move to steer, click to fire), and touch (`joystick*` drag-to-fly zone plus FIRE and BOMB buttons).
- **Game state and loop**: `resetGame()` initializes state; `update(dt)` advances the simulation; `draw()` renders to the canvas; `loop(now)` is the `requestAnimationFrame` driver. `dt` is clamped to 0.05s.
- **Adaptive quality**: `trackPerf` monitors frame time over 45 frames and adjusts `quality` (0–2) up or down.
- **Weapons and power-ups**: `player.weapon` is `'vulcan'` or `'laser'`; `applyPowerUp` handles `life`, `bomb`, and `weapon` pickups, with `maybeSpawnPowerUp` controlling drops.
- **Bosses**: `spawnBoss`, `updateBoss`, `killBoss`. Bosses are cycled by stage index and scale HP by difficulty.
- **HUD and accessibility**: DOM HUD elements (score, multiplier, weapon, hearts, bombs, boss bar), a `#srLive` ARIA live region for announcements via `announce()`, and a reduced-motion toggle that disables screen shake and flashes.
- **Rendering**: all drawing is 2D canvas. The logical play field is `BASE_W` × `BASE_H` (480 × 720), scaled to fit by `resize()`.

## Conventions

- **Keep it one file.** New game code goes in the existing `<script>` block unless the user asks for a split. Do not introduce bundlers, frameworks, or npm dependencies.
- **Match the existing style**: 2-space indentation, single quotes in JS, `const` by default, small named `function` declarations, and config as data tables at the top of the script.
- **Use `Math.random()` for gameplay randomness**; there is no seeded RNG. Do not add one unless a feature needs deterministic replay.
- **Respect reduced motion.** Any new screen shake, flash, or pulse effect must check `reducedMotion`.
- **Keep the DOM and canvas in sync with the accessibility layer.** Significant game events (stage changes, weapon changes, game over) should call `announce()`.
- **Keep touch support working.** New controls need a touch path as well as keyboard and mouse.
- **Balance changes** belong in the config tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`) rather than as literals scattered through `update()`.

## Verifying changes

There are no automated tests. After any change to `index.html`:

1. Open the page in a browser (or use the `run` skill / Playwright) and check for console errors on load.
2. Play through Start → a stage clear → a boss fight → game over on at least one difficulty.
3. Check the mute, reduced-motion, and pause toggles, and the best-score persistence across a reload.
4. For layout changes, check both a desktop viewport and a narrow mobile viewport with touch controls visible.

When you cannot run the game, say so explicitly in the final message and describe what was checked by reading the code.

## Git and workflow

- Default development branch for this repo: `claude/gifted-tesla-ruigam`. Do not push to other branches without permission.
- Do not create pull requests unless explicitly asked.
- Commit messages: short imperative summary line, followed by a body when the reason is not obvious from the diff.
