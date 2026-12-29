# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this is

**Sky Fighter** — a Raiden-style vertical shoot-'em-up built as a single-file HTML5 canvas game.

- `index.html` contains all markup, CSS (`<style>`), and JavaScript (`<script>`). There is no build step, no bundler, no package manager, and no dependencies.
- `README.md` is a minimal placeholder.
- There is no test suite, linter, or CI configuration in the repo.

## Running and checking changes

- Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`).
- There are no automated tests. Verify gameplay changes by playing in a browser, and check both desktop (keyboard/mouse) and touch layouts, since the touch controls only show on touch-capable devices.

## Code layout (inside `index.html`)

The script is one IIFE (`(function () { 'use strict'; ... })()`). Major sections, in order:

- **DOM references** — `getElementById` lookups for HUD, overlay, and touch controls.
- **Storage keys** — `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion` in `localStorage`. Changing these keys orphans players' saved data.
- **Adaptive performance** — `trackPerf` steps a `quality` level (0 full, 1 medium, 2 low) based on average frame time.
- **Tuning tables** — `DIFFICULTIES` (spawn rates, enemy speed, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six boss designs), and `BOSS_PATTERNS` (attack patterns indexed by boss design).
- **Input** — keyboard (`keys` map, plus `Space`, `KeyX`/`Shift` for bombs, `KeyP`/`Escape` for pause), mouse, and touch (`moveZone` joystick, `fireBtn`, `bombBtn`). The canvas is a fixed 480×720 logical size (`BASE_W`/`BASE_H`) scaled to fit the window in `resize()`.
- **Audio** — a lazily created `AudioContext` (`ensureAudio`); sound effects are synthesized, and `EXPLODE_SFX` maps enemy types to explosion sounds.
- **Game state and loop** — `requestAnimationFrame` loop. Per-frame update and draw cover the player, weapons, enemies, bosses, bullets, power-ups, particles, and HUD.
- **Power-ups** — `maybeSpawnPowerUp` drops `life` (6%), `bomb` (8%), or `weapon` (20%) pickups.
- **Stages** — `stage` advances after `KILLS_PER_STAGE` kills; a boss spawns at stage boundaries with a warning banner.

## Conventions

- Keep everything in `index.html` unless the user asks for a split. Don't introduce a build step or dependencies without asking.
- Put tuning values in the existing constant tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, etc.) rather than hard-coding them in logic.
- Preserve the `localStorage` key names; renaming them resets players' best scores and settings.
- Respect `prefers-reduced-motion` and the in-game reduced-motion toggle when adding screen effects (shake, flash, vignette).
- Keep the touch controls working when adding new inputs. New actions need a keyboard binding and, if they matter in play, a touch button.
- Keep UI text and the `controlsHint` line in sync with the actual key bindings.
- Use plain ES2017+ JavaScript and the existing style (2-space indent, single quotes, `const`/`let`).

## Git

- Development branch: `claude/gifted-tesla-8392t3`. Push there with `git push -u origin <branch>`.
- Commit messages should describe the gameplay or code change in the imperative mood.
