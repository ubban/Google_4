# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small, dependency-free web project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-em-up built as a single-page HTML5 canvas app.

| File | Purpose |
|------|---------|
| `index.html` | The entire game: markup, CSS (`<style>`, lines 10–359), canvas element, and all JavaScript (`<script>`, lines 422–1667). |
| `README.md` | Placeholder. Only the title is present. |

There is no `package.json`, build step, bundler, linter, or test suite. Nothing needs to be installed.

## Running and verifying

- Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`).
- There are no automated tests. Verify changes by playing the game in a browser. For UI or gameplay changes, check the desktop controls, the touch controls (or a touch-emulated viewport), and the pause, mute, and difficulty toggles.

## Architecture of `index.html`

The script is one IIFE (`'use strict'`) with no globals. Key sections, in file order:

- **DOM references**: all elements are looked up by `id` at the top of the IIFE. If you rename or remove an element in the markup, update the lookup too.
- **Persistence**: `localStorage` keys prefixed `skyfighter.` (`bestScore`, `muted`, `difficulty`, `reducedMotion`). Every read and write should tolerate storage being unavailable.
- **Adaptive quality**: `trackPerf` averages the last 45 frame times and steps `quality` between 0 (full), 1 (medium), and 2 (low) to reduce work on slow devices.
- **Tuning data** (edit these constants to rebalance, not the logic):
  - `DIFFICULTIES`: spawn rate, enemy speed, enemy fire chance, starting lives and bombs, and boss HP multiplier for `easy`, `normal`, and `hard`.
  - `KILLS_PER_STAGE` (18): kills needed to reach the boss. Defeating a boss advances the stage.
  - `THEMES`: six sky palettes. The palette is `THEMES[(stage - 1) % 6]`.
  - `ENEMY_TYPES`: `grunt`, `interceptor` (weaving), and `tank` (4 HP, appears from stage 2).
  - `BOSSES`: six bosses (VANGUARD, BEHEMOTH, SPECTER, DREADNOUGHT, WRAITH, TITAN) with colors and HP multipliers. Boss for a stage is `BOSSES[(stage - 1) % 6]`. HP is `(70 + stage × 35) × difficulty.bossHpMul × boss.hpMul`. Attack patterns are in `BOSS_PATTERNS` (radial, aimed spread, columns, spiral, cross, homing, double ring).
- **Audio**: a Web Audio synth (`beep`, `noiseBurst`, and the `sfx` table). `ensureAudio()` must run from a user gesture before sound plays. Respect the `muted` flag.
- **Input**: keyboard (`keys` map keyed by `KeyboardEvent.code`), mouse (move to steer, click to fire), and touch (joystick on the left, FIRE and BOMB buttons). Touch controls are shown only when a touch device is detected.
- **Game state**: `resetGame()` rebuilds all arrays and counters. `update(dt)` runs game logic, `draw()` renders, and `loop(now)` drives both through `requestAnimationFrame`.
- **Power-ups**: `life`, `bomb`, and `weapon`, applied in `applyPowerUp`. The weapon has two types (`vulcan`, `laser`) and up to three levels. Level 2 and 3 widen the vulcan spread.
- **Overlay and HUD**: start, pause, and game-over overlays. Score uses a kill-chain multiplier that `breakChain()` resets.
- **Accessibility**: an `aria-live` region (`srLive`) is updated through `announce()`. Reduced motion scales screen shake down to 15% and skips the hit and bomb flashes. It defaults to the OS `prefers-reduced-motion` preference and can be toggled in-game.

## Conventions

- Keep the game as a single self-contained file unless the user asks for a split. Do not add external dependencies or CDN links without asking.
- Match the existing style: two-space indentation, `const` and `let`, arrow functions for callbacks, and section comments written as `// ---------- Name ----------`.
- Keep the code `'use strict'`-clean and avoid new globals.
- Keep the layout working at phone width. The game's logical resolution is 480×720 (`BASE_W` × `BASE_H`), scaled by `resize()`.
- Preserve the `localStorage` key names. Changing them silently resets players' saved best score and settings.
- Any new user-visible text should be readable by screen readers. Route status messages through `announce()`.

## Git workflow

- Develop on the branch assigned for the session. Push with `git push -u origin <branch>`.
- Do not open a pull request unless the user asks for one.
- Commit messages should be short and imperative, with a body when the change needs context.

## Notes for future changes

- Balance changes usually belong in the tuning tables listed above. Check that all three difficulties still feel right after editing.
- If you add a file besides `index.html`, document it in the table at the top of this file.
- If a real build, test, or lint setup is added later, update the "Running and verifying" section with the exact commands.
