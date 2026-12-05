# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a single-page browser game, **Sky Fighter**: a Raiden-style vertical shoot-'em-up with weapon power-ups, smart bombs, stage bosses, and a difficulty setting.

The whole game lives in one file, `index.html` (~1,670 lines): inline `<style>`, the HTML markup, and one inline `<script>`. There are no external dependencies, no bundler, no package manager, and no tests.

Other files:
- `README.md`: placeholder (title only).

## Running the game

No build step. Open `index.html` directly in a browser, or serve the directory with any static server. Keyboard, mouse, and touch controls are all supported.

## Architecture (inside `index.html`)

The script is organized as plain top-level functions and `let`/`const` state, with no modules or classes.

- **Config constants**: `DIFFICULTIES` (easy/normal/hard tuning: spawn rate, enemy speed, shot chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six bosses, each with a name, palette, and `hpMul`), and `BOSS_PATTERNS` (per-boss bullet patterns).
- **Persistence**: `localStorage` keys prefixed `skyfighter.` store best score, mute state, difficulty, and reduced-motion preference. Reads and writes are direct calls; keep them defensive if you add new ones.
- **Audio**: lazily created `AudioContext` (`ensureAudio`), with `beep` and `noiseBurst` helpers and an `sfx` object. Audio starts only after a user gesture.
- **Input**: `keydown`/`keyup` on `e.code`, touch joystick (`joystickStart`/`joystickMove`/`joystickEnd`) plus a fire button and bomb button, and mouse via `canvas` events.
- **Game state**: top-level `let` variables (`score`, `lives`, `bombCount`, `stage`, `kills`, `chain`, `multiplier`, `player`, `bullets`, `enemyBullets`, `powerUps`, ...). `resetGame()` reinitializes them.
- **Loop**: `loop(now)` computes `dt`, then calls `update(dt)` and `draw()` each frame via `requestAnimationFrame`. `trackPerf` adjusts a `quality` level (0 full / 1 medium / 2 low) when frame time suffers.
- **Rendering**: canvas 2D. Fixed logical size `BASE_W` × `BASE_H` (480 × 720), scaled by `resize()`.
- **Accessibility**: `announce()` feeds a live region for screen readers; `reducedMotion` disables or reduces shake and flash effects.

## Conventions

- Keep everything in `index.html` unless there is a clear reason to split it. Adding a build step or a framework would be a significant change and should be discussed first.
- Match the existing style: 2-space indentation, single quotes in JS, `const` for tuning tables, and short descriptive function names.
- Gameplay numbers belong in the config tables near the top of the script (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`), not scattered through the update logic.
- Preserve the mobile layout: `viewport` disables user scaling, `touch-action: none` is set, and HUD elements wrap on narrow screens. Check phone-width behavior after changing HUD or control markup.
- Don't add `localStorage` keys without the `skyfighter.` prefix.

## Verification

There is no automated test suite or linter. To verify a change:
1. Open `index.html` in a browser and play through at least one stage, including a boss fight.
2. Check keyboard controls (arrows/WASD, Space, X/Shift for bomb, P/Escape for pause) and, if touch behavior changed, a touch device or emulated touch.
3. Confirm the HUD, game-over, and stage-banner flows still render correctly.

A quick syntax check of the inline script can be done with Node by extracting the `<script>` block into a scratch file (outside the repo) and running `node --check` on it.

## Git

- Development branch: `claude/gifted-tesla-prw7ap`. Push there with `git push -u origin <branch>`.
- Keep commits focused, with short imperative subjects.
