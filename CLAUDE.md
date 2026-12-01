# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in the browser. The entire game is one self-contained file:

- `index.html` (~1,670 lines): inline `<style>`, markup, and one inline `<script>` IIFE. There are no external assets, dependencies, or build steps.
- `README.md`: minimal placeholder.

There is no package manager, bundler, test suite, linter, or CI configuration.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server, for example:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000/
```

## Code layout inside `index.html`

The script is wrapped in a single `(function () { 'use strict'; ... })();` IIFE. Within it, roughly in order:

1. **DOM lookups**: `const xEl = document.getElementById(...)` at the top.
2. **Constants and tuning tables**: `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES`, `ENEMY_TYPES`, `BOSSES`, `BOSS_PATTERNS`, `BASE_W`/`BASE_H` (480×720 logical canvas).
3. **Persistence keys**: `STORAGE_BEST`, `STORAGE_MUTE`, `STORAGE_DIFF`, `STORAGE_REDUCED` (all under the `skyfighter.*` namespace in `localStorage`).
4. **Audio**: `ensureAudio()`, `beep()`, `noiseBurst()`, and the `EXPLODE_SFX` mapping. Audio is synthesized with the Web Audio API, so there are no sound files.
5. **HUD and effects**: `renderHearts`, `renderBombs`, `flashHit`, `showComboPop`, `showStageBanner`, `screenShake`.
6. **Input**: keyboard handlers on `window`, pointer and joystick handling for touch controls, and `canvasPointFromEvent`.
7. **Game state and flow**: `resetGame()`, `update(dt)`, `loseLife()`, `endGame()`, `togglePause()`, `useBomb()`, `fireWeapon()`.
8. **Spawning and combat**: `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, `applyPowerUp`, `addScore`, `breakChain`, and the boss bullet-pattern functions (`fireRadial`, `fireAimedSpread`, `fireHomingSeeded`, etc.) consumed by `BOSS_PATTERNS`.
9. **Rendering**: `draw()`, `drawPlane`, `drawBossShip`, `drawClouds`, with `resize()` handling the responsive canvas.
10. **Main loop**: `loop(now)` drives `update` and `draw` via `requestAnimationFrame`. `dt` is clamped to 50 ms.

Key runtime facts:

- Game state is kept in `let` variables in the IIFE scope, not in a state object. Mutate them carefully and keep `resetGame()` in sync with any new state you add.
- Time-based behavior uses the clamped `dt` in seconds. Do not use wall-clock time inside `update`.
- The reduced-motion setting (`reducedMotion`) scales down screen shake (`screenShake`) and flash effects rather than removing them. Honor it for any new motion-heavy effect.
- Audio mute and difficulty persist via `localStorage`. Wrap storage access so the game still works if storage is unavailable (for example, in private browsing).

## Conventions

- **Keep it a single file** unless the user explicitly asks for a split. Do not introduce a build step, framework, or npm dependencies without asking.
- **Match the existing style**: two-space indentation, single quotes in JS, `const` by default, `let` for mutable state, and arrow functions for callbacks.
- **Add new tuning values to the existing constant tables** (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`) rather than hard-coding magic numbers in logic.
- **Accessibility**: UI changes should keep the `aria-live` announcer (`announce()` / `srLive`) and the keyboard controls working. Preserve `prefers-reduced-motion` handling.
- **Mobile**: the layout must still work with touch controls (`touchControls`, joystick, fire and bomb buttons). Test sizing changes at phone width.

## Verifying changes

No automated tests exist. Before finishing a change:

1. Open the game in a browser (or use a headless browser) and confirm it loads without console errors.
2. Exercise the affected path: start a game, fire, take damage, use a bomb, reach a boss, pause/resume, and game over, as relevant to the change.
3. Check both keyboard and touch input if input code was touched.
4. Confirm the best score, mute, difficulty, and reduced-motion settings still persist across a reload.

When you add a meaningful, testable piece of logic, consider adding a lightweight test harness, but ask the user first since it would introduce tooling.

## Git and workflow

- Default development branch for this session: `claude/gifted-tesla-uqgrbn`. Do not push to other branches without explicit permission.
- Write clear, imperative commit messages that describe the gameplay or code change (for example, `Add homing boss pattern to stage 3`).
- Do not create pull requests unless the user explicitly asks for one.
- Keep commits focused: one logical change per commit where practical.
