# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo (`Google_4`) is a small static web project. Its main content is **Sky Fighter**, a Raiden-style vertical shoot-'em-up game implemented as a single self-contained HTML5 canvas page.

| File | Purpose |
| --- | --- |
| `index.html` | The entire game: markup, CSS (`<style>`, ~lines 10-359), and JavaScript (`<script>`, ~lines 422-1667). |
| `README.md` | Minimal project readme (title only). |

There is no build step, no package manager, no bundler, no framework, and no test suite. Nothing needs to be installed.

## Running and verifying

- Run it by opening `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server` from the repo root, then visit `http://localhost:8000`).
- There are no automated tests or linters configured. Verify changes by loading the page in a browser and playing through the affected behavior (menu, gameplay, pause, game over, mobile layout if touch-related).
- Keep the project dependency-free. Do not add a build system, npm dependencies, or external assets unless the user explicitly asks for them.

## Architecture of `index.html`

Everything runs inside one IIFE (`(function () { 'use strict'; ... })();`). Nothing is exported to `window`, so keep new code inside that scope.

Key sections, in source order:

1. **DOM references**: all `document.getElementById` lookups are grabbed once at the top of the script.
2. **Storage keys**: `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`. These are the only persisted state, stored in `localStorage`. Changing a key name will orphan users' saved data, so avoid renaming them.
3. **Adaptive performance**: `trackPerf` samples frame times and steps a `quality` level (0 full, 1 medium, 2 low) up or down.
4. **Config tables**:
   - `DIFFICULTIES` (`easy` / `normal` / `hard`): spawn rates, enemy speed, enemy shot chance, starting lives and bombs, and boss HP multiplier.
   - `KILLS_PER_STAGE` (18): kills needed before a stage boss is triggered.
   - `THEMES`: six sky palettes that cycle as stages advance.
   - `ENEMY_TYPES`: `grunt`, `interceptor` (weaving), and `tank` (4 HP, unlocked at stage 2).
   - `BOSSES`: six bosses (VANGUARD, BEHEMOTH, SPECTER, DREADNOUGHT, WRAITH, TITAN), each with colors and an `hpMul`.
5. **Audio**: a lazily created `AudioContext` (`ensureAudio`) with `beep` and `noiseBurst` primitives and an `sfx` object built on them. Audio is gated by the mute toggle.
6. **HUD and feedback**: hearts and bombs rendering, combo popups, stage banners, screen shake, hit and bomb flashes, and an `aria-live` region (`announce`) for screen readers.
7. **Layout**: `BASE_W = 480`, `BASE_H = 720`. `resize()` scales the canvas to fit the viewport.
8. **Input**: keyboard (`keys` map), mouse steering and click-to-fire on the canvas, and touch controls (left-side virtual joystick, FIRE and BOMB buttons).
9. **Game state**: `resetGame()` initializes score, lives, bombs, chain, multiplier, weapon, and stage state. `update(dt)` runs the simulation each frame. `draw()` renders the frame. `loop(now)` drives both through `requestAnimationFrame`, with `dt` clamped to 0.05 s.
10. **Scoring**: `addScore` multiplies base points by a chain multiplier (`1 + min(9, floor(chain / 5))`). The chain resets after 2.2 s without a kill (`breakChain`).
11. **Weapons**: `fireWeapon()` supports `vulcan` and `laser`, each with 3 power levels. `applyPowerUp('weapon')` steps the level, then cycles to the other weapon after level 3.
12. **Power-ups**: `maybeSpawnPowerUp` drops `life` (6%), `bomb` (8%), or `weapon` (20%) pickups.
13. **Bombs**: `useBomb()` clears all enemy bullets, destroys every on-screen enemy (5 points each), and deals 24 damage to the boss. Bomb stock is limited per difficulty.
14. **Bosses**: `spawnBoss()` fires after a stage's kill quota, with a short delay. `BOSS_PATTERNS` holds three attack patterns per boss, cycled by `updateBoss`. Pattern helpers include `fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`, `fireCross`, `fireHomingSeeded`, and `fireDoubleRing`. `killBoss()` handles the defeat sequence.
15. **Game flow**: `loseLife()` costs one life, gives 1.5 s of invulnerability (`player.invuln`), and breaks the chain. It ends the game at zero lives. `endGame()` records the best score, and `togglePause()` handles pause.
16. **Stage themes**: the sky palette is `THEMES[(stage - 1) % THEMES.length]`, so it cycles every six stages.

### Controls (for reference when changing input code)

- Keyboard: arrows or WASD to move, Space to fire, `X` or Shift to bomb, `P` or Esc to pause.
- Mouse: move to steer, click to fire.
- Touch: drag in the left zone to fly, tap FIRE, tap BOMB.

## Conventions

- **Single file**: keep HTML, CSS, and JS together in `index.html` unless the user asks to split it.
- **Style**: follow the existing code style. It uses 2-space indentation, single quotes in JS, `const` by default, `let` for mutable state, and arrow functions for callbacks. Keep the section comments (`// ---------- Name ----------`).
- **Naming**: functions use lowerCamelCase verbs (`spawnEnemy`, `fireRadial`). Config tables use UPPER_SNAKE_CASE. Storage keys use the `skyfighter.` prefix.
- **Game balance**: tune numbers in the config tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `BOSS_PATTERNS`, drop chances in `maybeSpawnPowerUp`) rather than hard-coding magic numbers in update logic.
- **Accessibility**: preserve the `reducedMotion` checks (they cap screen shake and similar effects), the `prefers-reduced-motion` default, and the `aria-live` announcements. Keep keyboard controls working when adding features.
- **Mobile**: any UI change should be checked against the touch layout. Touch controls only appear when a touch device is detected.
- **Pausing**: new timed effects should respect the `paused` state, so they freeze while the game is paused.

## Git workflow

- Feature work for this session goes on `claude/gifted-tesla-bs4vhs`. Push with `git push -u origin claude/gifted-tesla-bs4vhs`.
- Commit messages should be short and imperative, with a summary line and an optional body describing the change, as in the existing commit `Add Sky Fighter: Raiden-style vertical shoot-em-up game`.
- Do not create pull requests unless the user explicitly asks for one.

## Notes for future changes

- Before editing `index.html`, read the relevant section. The file is large (about 1,670 lines) and the game logic is tightly coupled through shared `let` state inside the IIFE.
- Adding a new enemy, boss, or power-up means updating the config table, its spawn or drop logic, its update and draw code, and the HUD if it is visible to the player.
- When the game changes behavior in a way players would notice (controls, scoring, difficulty), update the on-screen `controlsHint` text and this file.
