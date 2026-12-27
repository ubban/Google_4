# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo is **Sky Fighter**, a single-file, Raiden-style vertical shoot-'em-up built with the HTML5 Canvas 2D API. There is no build step, no package manager, and no test suite.

- `index.html` (~1,670 lines): the entire game. CSS is in a `<style>` block (roughly lines 10–359), markup is in `<body>`, and all game logic is in one IIFE inside a `<script>` block (roughly lines 422–1667).
- `README.md`: a one-line placeholder. Keep it accurate if you change how the project is described.

Run it by opening `index.html` in a browser (or serving the directory with any static server). Nothing needs to be installed.

## Repository layout and conventions

- Keep the game self-contained in `index.html`. Do not add a bundler, framework, or external runtime dependency unless the user asks for one.
- The game code lives inside `(function () { 'use strict'; ... })();`. Keep new code inside that scope rather than adding globals.
- Use `const` for constants and `let` for mutable state, matching the existing style. Constants are UPPER_SNAKE_CASE (`BASE_W`, `KILLS_PER_STAGE`, `STORAGE_BEST`).
- Section comments use the form `// ---------- Title ----------`. Follow that pattern for new sections.
- Persisted settings use `localStorage` keys prefixed `skyfighter.` (`skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`). Use the same prefix for any new key.

## Architecture (in `index.html`)

Major pieces, in roughly the order they appear in the script:

| Area | Key identifiers | Notes |
|---|---|---|
| DOM refs | `canvas`, `overlay`, `hud` elements | Cached at the top of the IIFE. |
| Adaptive quality | `trackPerf`, `quality` (0–2) | Samples the last 45 frame times and lowers draw quality when average frame time exceeds ~40 fps. |
| Difficulty | `DIFFICULTIES` (`easy` / `normal` / `hard`) | Controls spawn rate, enemy speed, enemy fire chance, starting lives and bombs, and boss HP multiplier. |
| Stage data | `THEMES`, `ENEMY_TYPES`, `BOSSES` | Six sky themes cycle by stage. Enemies are `grunt`, `interceptor` (weaving), and `tank` (4 HP, unlocks at stage 2). Six bosses, each with a `hpMul`. |
| Audio | `ensureAudio`, `beep`, `noiseBurst`, `EXPLODE_SFX` | Web Audio synthesis only. No audio files. Muted state is persisted. |
| Input | `keys`, joystick helpers, mouse/touch handlers | Keyboard, mouse, and touch are all handled. Touch controls are enabled only when `isTouchDevice` is true. |
| Game state | `resetGame`, `player`, `update(dt)`, `draw()` | `update` runs the simulation with `dt` clamped to 50 ms. `draw` renders everything. |
| Weapons | `fireWeapon`, `player.weapon` (`vulcan` / `laser`), `player.level` (1–3) | Each weapon power-up raises `player.level` until 3; the next one switches weapon and resets the level to 1. |
| Power-ups | `maybeSpawnPowerUp`, `applyPowerUp` | Types: `life`, `bomb`, `weapon`. |
| Bosses | `spawnBoss`, `updateBoss`, `BOSS_PATTERNS`, `fire*` helpers, `killBoss` | Each boss cycles bullet patterns (radial, aimed spread, columns, spiral, cross, homing, double ring). |
| Lifecycle | `loseLife`, `endGame`, `togglePause`, `loop(now)` | `loop` is the `requestAnimationFrame` driver. Game starts from the Start button. |

Game flow: the overlay shows the title and difficulty choice → Start calls `resetGame()` → `loop` calls `update` and `draw` each frame while running and not paused → losing all lives calls `endGame()`, which updates the best score in `localStorage`.

## Controls (for reference when changing input code)

- Mouse: move to steer, press and hold the canvas to fire.
- Keyboard: arrows or WASD to move, Space to fire, X or Shift for a bomb, P or Esc to pause.
- Touch: drag the left zone to fly (virtual joystick), tap FIRE, tap BOMB.

## Working on this codebase

- **Verify changes in a browser.** There are no automated tests or linters, so for any gameplay or rendering change, open `index.html` in a browser (Playwright with the pre-installed Chromium works well) and play through the affected path. Check the console for errors.
- **Check both desktop and mobile layouts** when you touch the HUD, overlay, or touch controls. The `resize()` function scales the canvas from `BASE_W` × `BASE_H` (480 × 720).
- **Respect reduced motion.** Screen shake, flashes, and pulses go through `screenShake`, `flashHit`, and `flashBomb`, which check `reducedMotion`. New visual effects that move or flash should do the same.
- **Keep the frame loop cheap.** The game runs at 60 fps with many entities. Avoid per-frame allocations in hot paths (`update`, `draw`), and respect the `quality` level when adding costly draw calls.
- **Balance changes** belong in the data tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `KILLS_PER_STAGE`) where possible, rather than hard-coded numbers in logic.
- Do not commit generated or machine-specific files. There is currently no `.gitignore`.

## Git

- Default development branch for this work: `claude/gifted-tesla-j62k3s`. Do not push to other branches without explicit permission.
- Write clear commit messages that describe the gameplay or code change.
