# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small, dependency-free web project. Its only app is **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs as a single self-contained HTML5 canvas page.

## Repository layout

| Path        | Purpose                                                                 |
|-------------|-------------------------------------------------------------------------|
| `index.html` | The entire game: inline `<style>`, markup for HUD/overlays/touch controls, and one inline `<script>` IIFE (~1,670 lines). |
| `README.md`  | Minimal project readme (currently just the title and a stray timestamp). |

There is no build step, package manager, bundler, test suite, or linter configuration. Do not add one unless asked.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`) and visit it. No install step is required.

## Architecture of `index.html`

Everything lives inside a single `(function () { 'use strict'; ... })()` closure. Key sections, in file order:

- **DOM references** – all `getElementById` lookups are grouped at the top of the script.
- **Storage keys** – `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion` (all in `localStorage`, all wrapped in simple get/set helpers; keep these names stable so saved player data survives).
- **Adaptive performance** – `trackPerf` samples frame time and steps a `quality` level (0–2) up or down.
- **Config tables** – `DIFFICULTIES` (spawn rate, enemy speed/fire chance, lives, bombs, boss HP multiplier), `THEMES` (sky gradients per stage), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six bosses), `BOSS_PATTERNS` (bullet patterns), and `KILLS_PER_STAGE` (18).
- **Audio** – a lazily created Web Audio context (`ensureAudio`) with `beep` and `noiseBurst` helpers. Mute state is persisted.
- **Game state** – a `resetGame()` function initializes module-level `player`, `bullets`, `enemies`, `enemyBullets`, `particles`, `powerUps`, and `boss`.
- **Input** – keyboard (`keys` map keyed by `KeyboardEvent.code`), mouse on the canvas, and touch joystick + fire/bomb buttons. `Space` fires, `X`/`Shift` drops a bomb, `P`/`Esc` pauses.
- **Main loop** – `update(dt)` advances simulation (movement, firing, spawning, collisions, power-up pickup); `draw*` functions render. Boss logic lives in `updateBoss`, `killBoss`, and the `fire*` pattern helpers.
- **Game flow** – `loseLife`, `endGame`, `togglePause`, and stage progression (a boss spawns after `KILLS_PER_STAGE` kills, then the stage advances).

### Gameplay facts worth knowing

- Two weapons, `vulcan` and `laser`, toggled by a power-up; each has a level (1–3).
- Power-up types: `life`, `bomb`, `weapon`.
- Smart bombs clear the screen and damage bosses.
- A kill-chain combo multiplier (`addScore`, `breakChain`) scales score.

## Conventions

- **Single file.** Keep the game in `index.html` unless the user asks for a split. Do not introduce external CDN dependencies or npm packages without asking.
- **No dependencies, no transpilation.** Code must run as-is in modern evergreen browsers. Stay with ES2017+ syntax already used in the file (`const`/`let`, arrow functions, template literals).
- **Keep the IIFE.** New state should go inside the closure, not on `window`.
- **Config over magic numbers.** Tunables belong in the existing config tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, etc.) rather than inline literals.
- **Preserve persistence keys.** Renaming a `skyfighter.*` key silently resets players' saved best score, mute, difficulty, or motion preference.
- **Accessibility.** Respect the reduced-motion setting (screen shake, flashes, and pulses are gated by it). Announce important state changes through the `announce()` helper to the `#srLive` region.
- **Mobile.** Touch controls are required, not optional. Keep `touch-action: none` and the safe-area insets intact, and verify layout at phone width.
- **Coordinate space.** Gameplay uses a fixed `BASE_W × BASE_H` (480 × 720) logical canvas that `resize()` scales to the viewport. Write positions in logical units, not CSS pixels.

## Verifying changes

There are no automated tests. After editing gameplay or UI:

1. Open `index.html` in a browser (or a local static server) and check the console for errors.
2. Play through at least one stage to a boss, and check pause, game over, and the best-score update.
3. Check the touch layout with browser devtools at a phone-sized viewport.
4. Confirm reduced-motion and mute toggles still persist across reloads.

If you add a test or lint setup, document the command here.

## Git workflow

- Feature work for this repo happens on the `claude/gifted-tesla-fnxngv` branch unless the user says otherwise.
- Write concise commit messages in the imperative mood, describing the gameplay or code change.
- Do not open pull requests unless explicitly asked.
