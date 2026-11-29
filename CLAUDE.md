# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a tiny static web project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-em-up built as a single-page HTML5 canvas game.

Files:

- `index.html` — the entire game: markup, CSS (inline `<style>`), and JavaScript (inline `<script>`). No build step, no dependencies.
- `README.md` — placeholder; contains only a title and a timestamp line.

There is no package manager, test suite, linter, or CI configuration.

## Running it

Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`). No install or build is needed.

## Code layout inside `index.html`

The script is one IIFE (`'use strict'`). Major areas, in file order:

- **DOM refs and constants** (~L422–520): element lookups, `STORAGE_*` localStorage keys (`skyfighter.bestScore`, `.muted`, `.difficulty`, `.reducedMotion`), `DIFFICULTIES` (easy/normal/hard tuning: spawn rates, enemy speed, shot chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE = 18`, `THEMES`, `ENEMY_TYPES`, `BOSSES`.
- **Audio** (~L545–680): lazily created `AudioContext` (`ensureAudio`), synthesized sound effects via `beep` / `noiseBurst`. No audio files.
- **UI feedback** (~L680–750): HUD rendering (hearts, bombs), hit/bomb flashes, combo popups, stage banner, screen shake, mute and difficulty toggles.
- **Layout and input** (~L750–875): `resize` scales a fixed 480×720 logical canvas to fit the window (max scale 1.6). Keyboard, touch joystick, fire and bomb buttons, pointer mapping.
- **Entities and drawing** (~L875–1070): `drawPlane`, `drawBossShip`, `spawnEnemy`, `spawnBoss`, power-up spawning, explosions.
- **Weapons and scoring** (~L1070–1410): `fireWeapon`, bomb logic, `applyPowerUp`, boss bullet patterns (`fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`, `fireCross`, `fireHomingSeeded`, `fireDoubleRing`, `BOSS_PATTERNS`), kill-chain multiplier (`addScore`, `breakChain`).
- **Game state flow** (~L1411–1505): `updateBoss`, `killBoss`, `loseLife`, `endGame`, `togglePause`.
- **Main loop** (~L1507–1665): `update()` (physics/logic), `draw()` (rendering), `loop()` driven by `requestAnimationFrame`.

Key controls (for testing): arrow keys / WASD-style movement via `keys[e.code]`, `Space` fires, `X` / `Shift` use a bomb, `P` / `Esc` pause. Touch devices get on-screen joystick, fire, and bomb controls.

## Conventions

- Keep everything in the single `index.html` unless the user asks for a split. Don't introduce a build tool, framework, or package manager without being asked.
- Preserve the existing style: vanilla JS, `const`/`let`, arrow functions, `'use strict'` IIFE, 2-space indentation, and the section structure above.
- Tunable gameplay numbers live in the constant tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `KILLS_PER_STAGE`). Prefer changing those over hard-coding new magic numbers in the loop.
- Persisted player settings must go through the `STORAGE_*` keys and be wrapped so that a blocked or unavailable `localStorage` does not break the game.
- Respect the reduced-motion preference (`prefers-reduced-motion` / `skyfighter.reducedMotion`) for any new screen-shake, flash, or animation effect.
- Accessibility: user-facing status changes go through the existing `announce()` helper (`srLive` live region). Keep new buttons labelled.
- Support both desktop and touch input when adding controls.

## Verifying changes

There are no automated tests. To verify a change:

1. Open `index.html` in a browser (or serve the folder) and check the console for errors.
2. Play through a start → stage clear → boss → game over cycle on each difficulty.
3. Check pause (`P`/`Esc`), mute, bomb, and the touch controls if the change touches input or layout.
4. Check the layout at phone width; the canvas must scale without horizontal page scroll.

## Git workflow

- Default working branch for this repo's Claude sessions: `claude/gifted-tesla-jbqql9`. Commit and push there; don't push to other branches without explicit permission.
- Write commit messages in the imperative mood with a short summary line, matching the existing history (e.g. "Add Sky Fighter: …").
- Don't create pull requests unless explicitly asked.
