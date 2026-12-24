# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

**Sky Fighter** is a Raiden-style vertical shoot-'em-up game, delivered as a single static page.

- The entire game lives in `index.html`: inline `<style>` (lines ~10–359), markup (~362–420), and one inline `<script>` IIFE (~422–1667).
- No build step, no bundler, no package manager, no test suite. There is no `package.json`.
- `README.md` is a placeholder with no setup instructions.
- Rendering is a 2D `<canvas>` (`#gameCanvas`) with a logical play-field of `BASE_W = 480` × `BASE_H = 720`, scaled to fit the viewport.

## Running and verifying

- Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`).
- There are no automated tests or linters configured. Verify changes by loading the page and playing: start a game, check HUD, weapons, bombs, bosses, pause, and game over.
- For mobile-layout changes, check the touch controls (`#touchControls`) at a narrow viewport.

## Code structure (inside `index.html`)

Everything in the script is inside one `(function () { 'use strict'; ... })();` IIFE. Key sections, in file order:

| Area | Notes |
| --- | --- |
| DOM refs | `const xxxEl = document.getElementById(...)` block at the top of the script. Add new element refs here. |
| Storage keys | `STORAGE_BEST`, `STORAGE_MUTE`, `STORAGE_DIFF`, `STORAGE_REDUCED`. All use the `skyfighter.` prefix. Renaming a key drops players' saved data. |
| Adaptive quality | `quality` (0 full / 1 medium / 2 low) driven by `trackPerf()` from recent frame times. |
| Tuning tables | `DIFFICULTIES` (spawn rates, enemy speed, shot chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES`, `BOSSES`. Balance changes usually belong here. |
| Audio | Web Audio synth: `ensureAudio()`, `beep()`, `noiseBurst()`, and an `sfx` object. No audio asset files. |
| Input | Keyboard handler (`keys`), touch joystick, FIRE/BOMB buttons, mouse steering and click-to-fire on the canvas. |
| Game state | `resetGame()`, `update(dt)`, `draw()`, `loop(now)`. `paused` is toggled by `togglePause()`. |
| Weapons & power-ups | `fireWeapon()`, `applyPowerUp()`, `maybeSpawnPowerUp()`. |
| Bosses | `BOSS_PATTERNS` (bullet-pattern functions), `spawnBoss()`, `updateBoss()`, `drawBossShip()`, `killBoss()`. |
| Lifecycle | `loseLife()`, `endGame()`, `togglePause()`, `startBtn` handler at the end of the file, then `requestAnimationFrame(loop)`. |

### Controls (as implemented)

- Keyboard: arrows / WASD move, Space fires, `X` or Shift bombs, `P` or Esc pauses.
- Mouse: move to steer, click to fire.
- Touch: drag in the left zone to fly, tap FIRE, tap BOMB.

## Conventions

- Keep the game as a single self-contained file unless the user asks for a split. Don't add a build step or dependencies without a request.
- Keep the code style of the existing file: `const`/`let`, arrow functions for callbacks, two-space indentation inside the script, and single quotes in JS.
- Put balance numbers in the existing tuning tables rather than inlining magic numbers in update logic.
- Preserve accessibility hooks: the `srLive` live region (`announce()`), the reduced-motion toggle (`reducedMotion` / `body.reduced-motion`), and `aria`/`title` labels on icon buttons.
- Preserve `localStorage` keys unless a migration is intended.
- Don't introduce external network requests, CDNs, or tracking; the game currently runs fully offline.

## Git

- Default development branch for automated work: `claude/gifted-tesla-x4sxdk`. Don't push to other branches without explicit permission.
- Commit messages should describe the gameplay or code change in the imperative mood, matching the existing history (e.g. "Add Sky Fighter: ...").
- Don't open pull requests unless the user asks.
