# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small static web project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-'em-up, implemented as a single self-contained file:

- `index.html` (~1,670 lines): all markup (`<style>` in the head, `<body>` markup, one inline `<script>` at the end). No build step, no bundler, no external dependencies.
- `README.md`: a one-line title placeholder. Keep it accurate if you expand it.

There is no package manager, test suite, linter, or CI configuration in the repo at present.

## Running and verifying

- Open `index.html` directly in a browser, or serve the folder with any static server (e.g. `python3 -m http.server`) and visit it.
- There are no automated tests. Verify gameplay changes by playing the game in a browser (desktop keyboard/mouse and, if touched, the mobile touch controls).
- If you add tooling (tests, a linter, a build), document the commands here and keep them working.

## Architecture of `index.html`

The game script is wrapped in an IIFE with `'use strict'`. Everything is private to that closure; nothing is exposed on `window`. Keep it that way unless there is a reason to export something.

Major sections, in the order they appear in the script:

1. **DOM refs and constants**: cached element lookups (`canvas`, HUD elements, buttons, touch controls) and `STORAGE_*` localStorage keys (`skyfighter.bestScore`, `.muted`, `.difficulty`, `.reducedMotion`).
2. **Accessibility and perf helpers**: `announce()` writes to the `srLive` live region; `trackPerf()` adapts a `quality` level (0 full, 1 medium, 2 low) from a rolling average of frame times.
3. **Tuning data**:
   - `DIFFICULTIES` (`easy` / `normal` / `hard`): spawn rates, enemy speed and shoot chance, starting `lives`, `bombs`, and `bossHpMul`.
   - `KILLS_PER_STAGE` (18): kills needed to advance a stage.
   - `THEMES`: six background palettes cycled per stage.
   - `ENEMY_TYPES`: `grunt`, `interceptor` (weaving), `tank` (4 HP, minStage 2).
   - `BOSSES`: six bosses (VANGUARD → TITAN), each with colors and `hpMul`. Boss attack patterns live in `BOSS_PATTERNS`.
4. **Audio**: `ensureAudio()` lazily creates the AudioContext (browsers require a user gesture). `beep()`, `noiseBurst()`, and the `sfx` object synthesize all sound effects; there are no audio files. Respect `muted`.
5. **HUD and feedback**: `renderHearts`, `renderBombs`, `flashHit`, `showComboPop`, `showStageBanner`, `screenShake`.
6. **Input**: keyboard (`keydown`/`keyup` populate `keys[e.code]`), mouse (canvas move/click), and touch (virtual joystick plus FIRE and BOMB buttons). Coordinates are mapped through `canvasPointFromEvent`.
7. **Game state and loop**: `resetGame()`, `update(dt)` (movement, firing, collisions, spawning, scoring), `draw()` (all rendering on the 2D canvas), and `loop(now)` driven by `requestAnimationFrame`. `dt` is clamped to 50 ms.
8. **Weapons and power-ups**: `fireWeapon()` implements `vulcan` (spread shots) and `laser` (piercing lanes), each with levels 1–3. Power-up types are `life`, `bomb`, and `weapon`. Collecting a weapon power-up raises the level, and past level 3 it swaps weapon type.
9. **Bosses**: `spawnBoss`, `updateBoss`, `killBoss`, and the `fire*` pattern helpers.
10. **Game flow**: `loseLife`, `endGame` (saves best score to localStorage), `togglePause`.

Conventions in this file:

- Plain `const`/`let` and ES2015+ syntax, no modules and no transpilation. Keep it browser-native.
- Entities are plain objects in arrays (`bullets`, enemies, etc.) with `x`, `y`, `w`, `h`. Collision uses `rectsOverlap`.
- Visual effects should respect `reducedMotion` (body class `reduced-motion`) and the `quality` level where they are costly.
- Settings persist to localStorage, so wrap any new storage access so the game still works if storage is unavailable or the value is malformed.

## Working in this repo

- Keep changes inside `index.html` unless a split is clearly warranted. If you split out CSS or JS files, update this document.
- Preserve the touch and keyboard controls listed in the on-screen `controlsHint`. If you change a binding, update that hint too.
- Do not add external CDN scripts or fonts without a reason, since the game is currently fully self-contained and works offline.
- When adding a new enemy, boss, theme, or power-up, add it to the matching data table first and keep the existing shape of those entries.

## Git

- Development branch for this session: `claude/gifted-tesla-nxxfic`. Do not push to other branches without explicit permission.
- Write clear, imperative commit messages.
