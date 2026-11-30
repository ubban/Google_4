# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo is **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in the browser. It is a single self-contained file:

- `index.html` (~1,670 lines): all HTML, CSS, and JavaScript for the game.
- `README.md`: a placeholder title only.

There is no build step, no package manager, no dependencies, no test suite, and no linter configuration. Do not add any of these unless the user asks.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server, for example:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000/index.html
```

## Code layout inside `index.html`

- **`<style>` (about lines 10–359):** dark color scheme, a full-viewport fixed `#container`, a canvas sized with `BASE_W = 480` × `BASE_H = 720` (scaled to fit), the HUD (`#hud`, `.stat` pills), overlays, and touch controls.
- **`<body>` (about lines 361–421):** the `<canvas id="gameCanvas">`, HUD elements, overlays (start/pause/game over), difficulty buttons, touch joystick and fire/bomb buttons, and a live region (`#srLive`) for screen readers.
- **`<script>` (about lines 422–1667):** one IIFE with `'use strict'`. Sections in order:
  1. DOM references and `STORAGE_*` keys (persisted in `localStorage`).
  2. Adaptive quality (`trackPerf`), which steps render quality down when frame time is high.
  3. Tuning tables: `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES` (sky palettes per stage), `ENEMY_TYPES`, `BOSSES`.
  4. Audio: `ensureAudio`, `beep`, `noiseBurst`. Audio is created lazily on the first user gesture.
  5. HUD and effects: `renderHearts`, `renderBombs`, `flashHit`, `screenShake`, and similar.
  6. Input: keyboard (`keys` map), touch joystick, touch and mouse fire, and mouse aim on the canvas.
  7. Game state: `resetGame`, `update(dt)`, `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, `applyPowerUp`, `useBomb`, `fireWeapon`, `loseLife`, `endGame`, `togglePause`.
  8. Bosses: `BOSS_PATTERNS` (bullet patterns such as radial, spiral, cross, and homing) with `updateBoss` and `killBoss`.
  9. Rendering: `drawPlane`, `drawBossShip`, `drawClouds`, `draw()`.
  10. Main loop: `loop(now)`, driven by `requestAnimationFrame`.

Line numbers drift as the file changes. Search for the function or constant name instead of relying on them.

## Controls

| Action | Keyboard | Touch |
| --- | --- | --- |
| Move | Arrow keys or WASD | Left-side joystick |
| Fire | Space (hold) | Fire button (hold) |
| Bomb | X or Shift | Bomb button |
| Pause | P or Escape | Pause button |
| Mute | Mute button (no key binding) | Mute button |
| Aim | Mouse over canvas | N/A |

## Gameplay constants to keep in mind

- **Difficulties** (`DIFFICULTIES`): `easy`, `normal` (default), `hard`. Each sets spawn rate, enemy speed, enemy fire chance, starting lives, starting bombs, and boss HP multiplier.
- **Stages:** the stage advances every `KILLS_PER_STAGE` (18) kills. A boss appears, cycling through `BOSSES`. Each stage also changes the sky theme from `THEMES`.
- **Power-ups:** `life`, `bomb`, and `weapon`, handled in `applyPowerUp`.
- **Enemies:** `grunt`, `interceptor` (weaving), and `tank` (4 HP, from stage 2).

## Persistence

All state is stored in `localStorage` under these keys. Keep the names stable, because they hold players' existing data:

- `skyfighter.bestScore`
- `skyfighter.muted`
- `skyfighter.difficulty`
- `skyfighter.reducedMotion`

Reduced motion defaults to the `prefers-reduced-motion` media query until the user sets it explicitly. Reads and writes to `localStorage` can throw in private windows or with blocked site data, so guard new storage access with try/catch.

## Conventions

- **Keep it one file.** Add new code to `index.html` unless the user asks for a split. Do not introduce external CDN scripts or fonts without a reason.
- **Vanilla JS and Canvas 2D only.** Match the existing style: `const`/`let`, arrow functions for callbacks, and named functions for game logic.
- **Frame-rate independence.** Game logic takes `dt`. Use it for movement and timers, not per-frame increments.
- **Respect the mobile layout.** The page uses `touch-action: none`, `user-select: none`, and `viewport-fit=cover`. Test touch changes at phone width, and keep the 16px-style gutters in mind for any new overlays.
- **Accessibility.** Announce important state changes through `announce()` (which feeds `#srLive`). Keep the reduced-motion path working when adding screen shake, flashes, or particle effects.
- **Preserve the audio gate.** Audio must only start after a user gesture. Call `ensureAudio()` from input handlers rather than creating an `AudioContext` on load.

## Verifying changes

There are no automated tests, so verify by running the game:

1. Open `index.html` in a browser (or serve it locally) and check the browser console for errors.
2. Play a run through at least one stage transition and one boss fight after gameplay changes.
3. Check pause, mute, and difficulty persistence after reloading.
4. For layout or input changes, check a narrow viewport and touch emulation.

Browser automation with Playwright is a reasonable option for smoke tests. If you add one, put it in its own directory and do not add it to `index.html`.

## Git workflow

- Development branch for this environment: `claude/gifted-tesla-qohdy4`. Commit and push there. Do not push to other branches without explicit permission.
- Do not open a pull request unless the user asks for one.
- Keep commits focused. Write the subject in the imperative mood (for example, "Add pause overlay fix").
