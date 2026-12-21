# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo is **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in the browser. The whole game is one self-contained file, `index.html`, with inline CSS and an inline `<script>` that drives an HTML5 `<canvas>`. There is no build step, no bundler, no package manager, and no test suite.

Files:

- `index.html` (about 1,670 lines): the entire game. Styles are in the `<style>` block (starts near line 10), markup is in the body (the canvas is near line 363, the controls hint is near line 417), and all game logic is in one IIFE in the `<script>` block (starts near line 422).
- `README.md`: a minimal placeholder.

## Running and verifying

- Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`).
- There are no automated tests or linters configured. Verify changes by playing the game in a browser. For changes that affect layout or rendering, check both desktop and a narrow phone-width viewport, because the game has touch controls.

## Code structure inside `index.html`

The script is a single IIFE. Within it, roughly in order:

1. **Storage keys and persisted settings.** `STORAGE_*` constants (`skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`) are read from `localStorage` at startup. Every read and write must be wrapped so the game still works when storage is unavailable (private windows, blocked site data).
2. **Tuning tables.** `DIFFICULTIES` (spawn rates, enemy speed, shoot chance, starting lives and bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES`, `ENEMY_TYPES`, and `BOSSES`. Balance changes should usually happen here rather than in the update loop.
3. **Audio.** `ensureAudio()` lazily creates the `AudioContext` (it must be triggered by a user gesture). `beep()` and `noiseBurst()` synthesize all sound effects, so there are no audio asset files.
4. **Input.** Keyboard listeners (`keydown`/`keyup` store state in `keys[e.code]`), a touch joystick on the left move zone, touch FIRE and BOMB buttons, and mouse/canvas pointer handling via `canvasPointFromEvent()`.
5. **Game state and systems.** `resetGame()`, `spawnEnemy()`, `spawnBoss()`, `maybeSpawnPowerUp()`, `fireWeapon()`, `useBomb()`, `addScore()` (with the kill-chain multiplier, reset by `breakChain()`), and `applyPowerUp()`.
6. **Boss patterns.** `BOSS_PATTERNS` is an array of bullet-pattern functions (`fireRadial`, `fireAimedSpread`, `fireSpiralBurst`, `fireHomingSeeded`, and others) that `updateBoss()` cycles through.
7. **Update and draw.** `update(dt)` runs game logic and `draw()` renders each frame. `loop(now)` is the `requestAnimationFrame` loop. It clamps `dt` to 0.05s, so the game slows down rather than jumping after a tab switch.
8. **Pause, end of game, and HUD.** `togglePause()`, `endGame()` (which saves the best score), `renderHearts()`, `renderBombs()`, and the overlay/banner helpers.

## Conventions

- Keep everything in `index.html` unless the user asks for a restructure. Do not add a build step, framework, or external dependency without asking.
- Use `const`/`let` and the existing 2-space indentation.
- Keep rendering on the canvas. The HUD uses DOM elements, and new HUD elements should follow the existing pill and card styling.
- Respect the `reducedMotion` setting. Any new screen shake, flash, or particle effect should check it.
- Do not reintroduce unguarded `localStorage` access. Wrap it in try/catch.
- Touch and keyboard controls must both keep working. If you add an action, bind it on both paths and mention it in the `#controlsHint` text.
- Keep the game playable in a single 480×720 base coordinate space (`BASE_W`, `BASE_H`), which `resize()` scales to the viewport.

## Git workflow

- Develop on the branch assigned for the session, and push with `git push -u origin <branch>`. Do not push to other branches without permission.
- Do not open a pull request unless the user explicitly asks for one.
- Commit messages should be short and imperative, with a body that explains the gameplay or code change when it is not obvious.
