# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo is a small, dependency-free web project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-em-up written as a single-page HTML5 canvas game.

| File | Purpose |
| --- | --- |
| `index.html` | The whole game: markup, CSS (`<style>`, ~lines 10–361), and JavaScript (`<script>`, ~lines 422–1667). |
| `README.md` | Placeholder README (title only). |
| `CLAUDE.md` | This file. |

There is no build step, package manager, test suite, or linter. Nothing needs to be installed.

## Running and verifying

- Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`).
- Verify changes by loading the page and playing: start a game, fire, use a bomb, pause/unpause, lose a life, and check the game-over overlay. Check both desktop (keyboard) and touch layouts when touching input or layout code.
- For headless checks, Playwright with the pre-installed Chromium works; see the environment notes if applicable.

## Architecture of `index.html`

The script is one IIFE (`(function () { 'use strict'; ... })();`). Everything is private to it; there are no globals or modules. Keep new code inside that IIFE.

Main sections, in file order:

1. **DOM lookups and storage keys** — element references (`canvas`, HUD elements, overlay, touch controls). localStorage keys are prefixed `skyfighter.` (`bestScore`, `muted`, `difficulty`, `reducedMotion`).
2. **Config constants** — `DIFFICULTIES` (spawn rates, enemy speed, shot chance, lives, bombs, boss HP multiplier for easy/normal/hard), `KILLS_PER_STAGE` (18), `THEMES` (six stage palettes, cycled by stage), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six boss designs, in encounter order).
3. **Adaptive quality** — `trackPerf` samples the last 45 frame times and steps `quality` 0→2 (full/medium/low) when frames are slow, and back when they're fast.
4. **Audio** — `ensureAudio` lazily creates the Web Audio context (browsers require a user gesture first). `beep` and `noiseBurst` are the primitives; `sfx` is the set of named sounds. Respect `muted`.
5. **HUD and effects** — `renderHearts`, `renderBombs`, `showComboPop`, `showStageBanner`, `screenShake`, `flashHit`, `flashBomb`, and `announce` (screen-reader live region).
6. **Input** — keyboard (`keys` map), touch joystick and fire/bomb buttons, and mouse (`mousemove`/`mousedown` on the canvas). `resize` scales the canvas to a fixed logical size of `BASE_W × BASE_H` (480 × 720).
7. **Game state and flow** — `resetGame`, `update(dt)` (the per-frame simulation), `loseLife`, `endGame`, `togglePause`, `killBoss`, `breakChain` (resets the kill-chain multiplier).
8. **Weapons and bombs** — `fireWeapon` (Vulcan and Laser, each with 3 levels), `useBomb` (clears the screen and damages bosses).
9. **Power-ups** — `maybeSpawnPowerUp` and `applyPowerUp`: `life`, `bomb`, and `weapon` (raises the level, then toggles weapon type at max level).
10. **Bosses** — `spawnBoss`, `updateBoss`, and the `BOSS_PATTERNS` array of bullet patterns (radial, aimed spread, columns, spiral, cross, homing, double ring).
11. **Rendering** — `draw()` and its helpers `drawPlane`, `drawBossShip`, `drawClouds` (parallax layers). Drawing must not mutate game state.
12. **Main loop** — `loop(now)` calls `update` and `draw` each frame via `requestAnimationFrame`. The game starts from the Start button click handler at the end of the script.

### Game rules worth knowing

- Lives and bombs depend on difficulty. A life is lost only if the player is not invulnerable; `loseLife` grants 1.5 s of invulnerability.
- Score uses a kill-chain multiplier (`addScore`), which `breakChain` resets when the player is hit.
- Each stage ends with a boss fight: after `KILLS_PER_STAGE` (18) stage kills, `spawnBoss` runs (about 1.2 s later). Defeating the boss (`killBoss`) increments `stage`. Bosses and themes are both chosen by `(stage - 1) % length` from `BOSSES` and `THEMES`, so they cycle after six stages. Boss HP scales with stage (`70 + stage * 35`) and difficulty (`bossHpMul`).
- Keyboard: arrow keys / WASD move, Space fires, X or Shift uses a bomb, P or Escape pauses.

## Conventions

- **Single file.** Keep the game in `index.html` unless the user asks for a split. Do not add build tooling or dependencies without asking.
- **No frameworks.** Plain DOM and Canvas 2D only.
- **Style.** Match the existing code: 2-space indent, single quotes in JS, `const`/`let` (no `var`), arrow functions for callbacks, and small named helper functions.
- **Keep the IIFE.** Do not expose new globals; attach listeners inside the IIFE.
- **Persisted state** uses the `skyfighter.` localStorage prefix. Use a new `STORAGE_*` constant for any new key.
- **Accessibility.** Announce important state changes through `announce()`. Respect `reducedMotion` for new screen-shake, flash, or motion effects.
- **Performance.** The update/draw loop runs every frame. Avoid allocating large arrays or strings per frame, and honor the `quality` level for expensive effects.

## Git

- Default development branch for this repo: `claude/gifted-tesla-4kilfp`. Do not push to other branches without explicit permission.
- Commit messages are short imperative subjects, with a body for larger changes (see the existing Sky Fighter commit for style).
- Do not create pull requests unless asked.

## Updating this file

Keep this file in step with the code. When you add a section to `index.html`, a new config constant, a storage key, or a new control, update the relevant section above in the same change.
