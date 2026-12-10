# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Sky Fighter is a Raiden-style vertical shoot-'em-up that runs in the browser. The entire game lives in one file, `index.html`: markup (~lines 1–420), inline CSS (~lines 10–420), and one inline `<script>` IIFE (~lines 422–1667). `README.md` is only a placeholder title.

There is no build step, bundler, package manager, test suite, or linter. Do not add one unless asked.

## Running and verifying

- Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`).
- Verification is manual: play the game in a browser and check the behaviour you changed. For headless checks, use the pre-installed Playwright/Chromium described in the environment notes; do not reinstall Playwright.
- Check both desktop (keyboard) and narrow/touch layouts when you touch HUD, overlay, or control code. The canvas is scaled to fit and the touch controls appear on small screens.

## Code structure (inside `index.html`)

Key pieces of the inline script, in rough order:

- **DOM refs and storage keys**: `STORAGE_BEST`, `STORAGE_MUTE`, `STORAGE_DIFF`, `STORAGE_REDUCED` (`localStorage`, prefixed `skyfighter.`). All storage access should tolerate being unavailable.
- **Tuning tables**:
  - `DIFFICULTIES` (`easy` / `normal` / `hard`): spawn timing, enemy speed, shoot chance, starting `lives`, starting `bombs`, `bossHpMul`.
  - `KILLS_PER_STAGE` (18) controls when a boss spawns.
  - `THEMES` (six sky palettes, cycled per stage).
  - `ENEMY_TYPES` (`grunt`, `interceptor`, `tank`) with `minStage` gating.
  - `BOSSES` (six bosses, cycled by stage) with `hpMul`; `BOSS_PATTERNS` defines their attack patterns.
- **Adaptive quality**: `trackPerf()` averages frame time over 45 frames and steps `quality` (0–2) down or up to keep the frame rate up.
- **Audio**: `ensureAudio()`, `beep()`, `noiseBurst()`, and the `sfx` helpers. Audio is created lazily on the first user gesture.
- **Game state**: `resetGame()` builds `player`, `enemies`, bullets, power-ups, and score/stage counters. `update(dt)` runs the simulation; `draw()` renders. `loop(now)` drives both with `dt` capped at 0.05 s and skips update/draw while paused or not running.
- **Weapons and power-ups**: `fireWeapon()` (`vulcan` or `laser`), `applyPowerUp()` (weapon swap/upgrade, etc.), `maybeSpawnPowerUp()`.
- **Bombs and chains**: `useBomb()`, `addScore()` with a multiplier, `breakChain()`.
- **Input**: keyboard (`keydown`/`keyup` into a `keys` map keyed by `KeyboardEvent.code`), mouse on the canvas, and touch joystick plus fire/bomb buttons.
- **Accessibility**: `announce()` writes to the `srLive` live region; a reduced-motion setting disables screen shake and related effects.

## Controls (for reference when editing input)

- Move: arrow keys or WASD.
- Fire: hold Space (or the fire button on touch, or click on the canvas).
- Mouse: moving over the canvas steers the ship (`mouseActive`); the mouse overrides keyboard movement while active.
- Bomb: X or Shift (or the bomb button).
- Pause: P or Escape.

## Conventions

- Keep the game in a single self-contained `index.html` unless the user asks for a split. Do not introduce external CDN scripts or fonts without a clear reason.
- Preserve the IIFE and `'use strict'`. Keep new globals out of the window scope.
- Tuning values live in the constant tables above. Prefer changing those over hard-coding numbers into logic.
- Keep the existing 2-space indentation and single-quoted JS strings.
- Every `localStorage` read or write should be wrapped so the game still works when storage is blocked.
- When changing gameplay, check that the boss, stage transition, and game-over paths still work at all three difficulties.

## Git

- Develop on the branch assigned for the session (currently `claude/gifted-tesla-x6gxne`). Do not push to other branches without permission.
- Do not create pull requests unless explicitly asked.
