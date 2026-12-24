# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

**Sky Fighter** is a Raiden-style vertical shoot-'em-up, delivered as a single self-contained HTML5 canvas game.

- `index.html` — the entire game: markup, CSS (`<style>`, ~lines 10–420) and JavaScript (`<script>`, starting ~line 422). No build step, no bundler, no external dependencies.
- `README.md` — minimal project title stub.

There is no package manager, test suite, linter, or CI configuration in the repo. To run the game, open `index.html` in a browser (or serve the directory with any static file server).

## Architecture of `index.html`

The script is one IIFE (`'use strict'`) with these main parts, roughly in source order:

1. **DOM refs** — cached at the top (`canvas`, HUD elements, overlay, touch controls, boss bar).
2. **Persistence** — `localStorage` keys, all prefixed `skyfighter.`:
   - `skyfighter.bestScore`
   - `skyfighter.muted` (`'1'` / `'0'`)
   - `skyfighter.difficulty` (`easy` / `normal` / `hard`)
   - `skyfighter.reducedMotion` (falls back to `prefers-reduced-motion` when unset)
3. **Adaptive quality** — `trackPerf()` samples frame times over 45 frames and steps `quality` (0 full, 1 medium, 2 low) to keep frame rate up.
4. **Tuning tables** — the main levers for game balance:
   - `DIFFICULTIES` — spawn rates, enemy speed, enemy fire chance, starting lives and bombs, boss HP multiplier.
   - `KILLS_PER_STAGE` (18) — kills needed to advance a stage, which triggers a boss.
   - `THEMES` — per-stage sky gradient, cloud and sun colors (cycled by stage).
   - `ENEMY_TYPES` — `grunt`, `interceptor` (weaving), `tank` (4 HP, stage 2+).
   - `BOSSES` — six bosses (VANGUARD → TITAN), each with colors and `hpMul`.
   - `BOSS_PATTERNS` — bullet patterns (radial, aimed spread, columns, spiral, cross, homing, double ring).
5. **Audio** — Web Audio API, created lazily by `ensureAudio()` on first user gesture (`beep`, `noiseBurst`, per-enemy explosion SFX).
6. **Layout** — `BASE_W = 480`, `BASE_H = 720` logical resolution; `resize()` scales the canvas to fit the viewport.
7. **Input** — keyboard, mouse/pointer on canvas, and on-screen touch controls (joystick, fire, bomb).
8. **Game state** — `resetGame()`, `update(dt)`, `draw()`, `loop(now)`. `dt` is clamped to 50 ms per frame.
9. **Weapons & power-ups** — `fireWeapon()` (Vulcan / Laser, 3 power levels), `applyPowerUp()`, `maybeSpawnPowerUp()`.
10. **Bosses** — `spawnBoss()`, `updateBoss()`, `killBoss()`.
11. **Flow** — `loseLife()`, `endGame()`, `togglePause()`, start button handler.

## Controls

| Action | Keyboard | Mouse | Touch |
| --- | --- | --- | --- |
| Move | Arrow keys or WASD | Move pointer over canvas (ship follows) | Left-side joystick |
| Fire | Hold Space | Click on canvas | Fire button |
| Smart bomb | X or Shift | — | Bomb button |
| Pause | P or Escape | — | Pause button |

Mute, reduced-motion, and pause are also exposed as icon buttons in the HUD.

## Conventions

- Keep everything in `index.html` unless the user asks for a split; the single-file, zero-dependency design is intentional.
- Prefer editing the tuning tables above rather than hard-coding numbers in logic.
- Any new persisted setting should use the `skyfighter.` localStorage prefix and be read with a safe default.
- Respect the reduced-motion setting for any new screen shake, flash, or pulse effect.
- Keep touch and keyboard controls in parity when adding new actions.
- Preserve the `'use strict'` IIFE wrapper so helpers stay private.

## Verifying changes

No automated tests exist. Verify by loading `index.html` in a browser and checking:

- Title screen → start → gameplay at each difficulty.
- Stage progression to a boss, and boss death advancing to the next stage/theme.
- Game over shows score, best score, and stage; best score persists across reloads.
- Mute, difficulty, and reduced-motion settings persist across reloads.
- Pause via P/Escape and the pause button.
- Touch controls work on a narrow viewport (or device emulation).

## Git

- Default development branch for automated work: `claude/gifted-tesla-9qoeb4`.
- Commit messages use a short imperative summary line, followed by bullet points for details.
