# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

**Sky Fighter** is a single-file, browser-based vertical shoot-em-up (Raiden-style) game. There is no build step, no package manager, and no test suite.

- `index.html` — the entire game: markup, CSS (`<style>`, ~lines 10–360), DOM (`<body>`, ~lines 361–421), and JavaScript (`<script>`, ~lines 422–1669), wrapped in a single IIFE with `'use strict'`.
- `README.md` — placeholder; contains only the title.

## Running the game

No build or install is needed. Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`) and visit it.

There are no automated tests and no linter configured. Verify changes by playing the game in a browser.

## Code map (`index.html`)

Approximate line numbers; they drift as the file changes.

| Area | Where | Notes |
|---|---|---|
| DOM refs | ~430–460 | `document.getElementById` lookups, all cached in `const`s |
| Storage keys | ~463–466 | `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion` |
| Adaptive quality | ~470–482 | `trackPerf` drops quality level (0 full / 1 medium / 2 low) when frame time is high |
| Tuning tables | ~485–515 | `DIFFICULTIES`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES`, `BOSSES` |
| Audio | ~545–678 | WebAudio synth: `ensureAudio`, `beep`, `noiseBurst`, `sfx` map |
| HUD helpers | ~680–735 | hearts, bombs, flashes, combo pop, stage banner, screen shake |
| Input | ~766–870 | keyboard (`keys` map), touch joystick + fire/bomb buttons, mouse aim |
| Game state | ~875–912 | `resetGame()` initialises all mutable state |
| Drawing | ~913–1147 & ~1507–1639 | `drawPlane`, `drawBossShip`, `draw()`, clouds |
| Simulation | ~1148–1303 | `update(dt)`: movement, firing, spawning, collisions, scoring |
| Power-ups | ~1304–1323 | `applyPowerUp` |
| Boss attacks | ~1324–1410 | Bullet-pattern helpers and `BOSS_PATTERNS` (one array of attack functions per boss) |
| Boss / life / end | ~1411–1490 | `updateBoss`, `killBoss`, `loseLife`, `endGame`, `togglePause` |
| Main loop | ~1640–1665 | `requestAnimationFrame` loop; `dt` is clamped to 50 ms; start button wiring |

## Game design reference

- **Stages:** a stage ends when `stageKills` reaches `KILLS_PER_STAGE = 18`, which spawns a boss (`spawnBoss`, ~1.2 s later). Killing the boss increments `stage` and the theme/boss cycle via `(stage - 1) % length`, so `THEMES` (6) and `BOSSES` (6) repeat indefinitely.
- **Enemies:** `grunt`, `interceptor` (weaving, fast), `tank` (4 HP, `minStage: 2`).
- **Bosses:** six in `BOSSES`, each with an HP multiplier (`hpMul`). `BOSS_PATTERNS` has six entries in the same order; boss `n` uses attack set `n`.
- **Difficulty:** `easy` / `normal` / `hard` control spawn rate, enemy speed, enemy fire chance, lives, bombs, and boss HP. Selected via `.diffBtn` buttons and persisted.
- **Scoring:** combo multiplier (`breakChain`, `addScore`), persisted best score (`bestScore`).
- **Canvas:** fixed logical size `BASE_W × BASE_H` = 480 × 720, scaled to fit the window (capped at 1.6×) in `resize()`.

## Conventions

- Keep everything in `index.html` unless there is a clear reason to split it. The single-file design is intentional; don't introduce a build step or external dependencies without asking.
- Match the existing style: 2-space indent, single quotes in JS, `const` by default, `let` for mutable state, arrow functions for callbacks.
- Put new tuning values in the existing config tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`) rather than hard-coding them in logic.
- Use the `sfx` helpers for sounds and `announce()` for screen-reader messages. Don't add new `AudioContext` instances.
- Persisted values go through the `STORAGE_*` constants and must be read/written in a way that tolerates `localStorage` being unavailable or holding bad values (current code uses `|| default` fallbacks).
- Respect `reducedMotion`: new screen shake, flashes, or particle effects should be gated on it.
- Frame-rate-dependent logic must use `dt` (seconds, clamped) so speeds stay consistent.
- Timers that trigger gameplay (e.g. the boss spawn `setTimeout`) should check `running && !gameOver` before acting, since the player can end or pause the game in the meantime.

## Testing changes

Since there is no test harness:

1. Open the page in a desktop browser and check that the game starts, plays, pauses, and ends correctly.
2. Check each difficulty, and confirm best score persists across reloads.
3. Check mute and reduced-motion toggles.
4. For layout changes, check a narrow (phone-width) viewport and touch controls.
5. For boss or stage changes, reach the relevant stage (temporarily lowering `KILLS_PER_STAGE` locally is a fast way; revert before committing).

## Git

- Development branch for this work: `claude/gifted-tesla-l0anx8`. Push there with `git push -u origin <branch>`.
- Do not open pull requests unless explicitly asked.
