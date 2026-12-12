# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo is a small, dependency-free browser game, **Sky Fighter**: a Raiden-style vertical shoot-'em-up rendered on a single HTML5 `<canvas>`.

- Everything lives in one file: `index.html` (~1,670 lines). CSS is in a `<style>` block, the game is in one inline `<script>` wrapped in an IIFE.
- `README.md` is a placeholder; it has no build or setup instructions.
- There is no `package.json`, no bundler, no test suite, and no linter configured.

## Running it

No build step. Open `index.html` directly in a browser, or serve the directory with any static server, for example:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000
```

## Code layout (inside `index.html`)

Roughly in order of appearance in the inline script:

| Area | Key identifiers |
| --- | --- |
| Persistence keys | `STORAGE_BEST`, `STORAGE_MUTE`, `STORAGE_DIFF`, `STORAGE_REDUCED` (all `skyfighter.*` in `localStorage`) |
| Difficulty tuning | `DIFFICULTIES` (easy / normal / hard: spawn rates, enemy speed, shoot chance, lives, bombs, boss HP multiplier) |
| Stage progression | `KILLS_PER_STAGE` (18), `THEMES` (6 sky palettes, cycled per stage), `BOSSES` (6 bosses, cycled) |
| Enemies | `ENEMY_TYPES`: `grunt`, `interceptor` (weaving), `tank` (4 HP, unlocks at stage 2) |
| Audio | `ensureAudio`, `beep`, `noiseBurst` (Web Audio, synthesized; no audio files) |
| Input | `keys` map keyed by `KeyEvent.code`; joystick helpers for touch; `canvasPointFromEvent` |
| Layout | `BASE_W = 480`, `BASE_H = 720`; `resize()` scales the canvas to fit the window (max 1.6x) |
| Game state | `resetGame()`, `update(dt)`, `draw()`, `loop(now)` (delta-time main loop driven by `requestAnimationFrame`) |
| Weapons | `fireWeapon()`, weapon levels with Vulcan/Laser variants, `applyPowerUp()` |
| Bombs | `useBomb()`: clears the screen and damages bosses; limited per life/difficulty |
| Bosses | `BOSS_PATTERNS` (radial, aimed spread, columns, spiral, cross, homing, double ring), `updateBoss`, `killBoss` |
| Scoring | `addScore()`, kill-chain multiplier (`breakChain()` resets it) |
| UI/HUD | `renderHearts`, `renderBombs`, `showComboPop`, `showStageBanner`, `screenShake`, `flashHit`, `announce()` (ARIA live region) |
| Pause / end | `togglePause()`, `loseLife()`, `endGame()` (saves best score) |

### Controls

- Mouse: move to steer, hold click to fire.
- Keyboard: move with `WASD` or arrow keys, fire with `Space`, bomb with `X` or `Shift`, pause with `P` or `Esc`.
- Touch: drag in the left zone to fly, tap `FIRE` (held), tap `BOMB`.
- Mute, difficulty, and reduced-motion toggles are in the UI and persist via `localStorage`.

### Power-ups

Spawned by `maybeSpawnPowerUp`, with types `life`, `bomb`, and `weapon`.

## Conventions

- **Single-file, no dependencies.** Keep the game in `index.html` unless the user asks for a split. Do not add npm dependencies, CDN scripts, or a build step without asking.
- **Keep the existing style.** Two-space indentation, `const`/`let`, camelCase identifiers, `UPPER_SNAKE` for tuning tables and storage keys, and the IIFE wrapper with `'use strict'` inside it.
- **Tune through the tables.** Difficulty, enemy stats, boss HP multipliers, and themes live in the constant tables near the top of the script. Prefer changing those over hard-coding numbers in logic.
- **Fixed logical resolution.** All game coordinates use the 480x720 base space; do not use raw `window` pixel sizes in game logic.
- **Persist only through the `skyfighter.*` keys.** Wrap `localStorage` access in a way that still works when storage is unavailable (private mode, blocked storage).
- **Respect reduced motion.** New screen-shake, flash, or particle effects should check `reducedMotion`. It defaults to the OS `prefers-reduced-motion` setting until the player toggles it.
- **Keep audio synthesized.** Sounds are generated with Web Audio; do not introduce audio asset files without asking.

## Verification

There are no automated tests. To verify a change:

1. Open the page in a browser (or serve it locally) and check the browser console for errors.
2. Play through at least one stage transition and one boss fight if the change touches combat, bosses, or stages.
3. Check mobile layout and touch controls when changing HUD, layout, or input code (the page sets `user-scalable=no` and uses `viewport-fit=cover`).
4. Test all three difficulties if you change `DIFFICULTIES` or spawn logic.

If you add a test or lint setup later, document the commands here.

## Git

- Development branch for this work: `claude/gifted-tesla-jh55rg`. Push only to the branch the session was given.
- Commit messages should describe the gameplay or code change in the imperative mood, with a short body for larger changes.
