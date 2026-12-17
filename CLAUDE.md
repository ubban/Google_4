# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo is **Sky Fighter**, a single-file, browser-based Raiden-style vertical shoot-'em-up. There is no build step, no package manager, and no test suite.

- `index.html` — the entire game: markup, CSS (inline `<style>`), and JavaScript (inline `<script>`, wrapped in an IIFE with `'use strict'`).
- `README.md` — minimal placeholder; no setup instructions.

No dependencies are loaded from the network. Audio is synthesized with the Web Audio API.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static file server, for example:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000
```

There is nothing to install or compile.

## Code layout inside `index.html`

The script is organized by comment-headed sections. Keep new code in the matching section.

| Section | Key identifiers |
|---|---|
| DOM refs | `canvas`, `ctx`, `overlay`, and individual HUD element refs (`scoreEl`, `heartsEl`, `bombsEl`, …) |
| Storage keys | `STORAGE_BEST`, `STORAGE_MUTE`, `STORAGE_DIFF`, `STORAGE_REDUCED` (all `skyfighter.*` in `localStorage`) |
| Adaptive quality | `quality` (0 full / 1 medium / 2 low), `trackPerf()` — drops quality when average frame time is high |
| Tuning data | `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES`, `BOSSES` |
| Audio | `ensureAudio()`, `beep()`, `noiseBurst()`, `sfx` table |
| HUD / FX | `renderHearts`, `renderBombs`, `showComboPop`, `showStageBanner`, `screenShake`, `flashHit` |
| Input | `keys` map, keyboard listeners, joystick (`joystickStart/Move/End`), mouse on canvas, touch buttons |
| Game state | `resetGame()`, and the `let` block declaring `player`, `bullets`, `enemies`, `enemyBullets`, `particles`, `powerUps`, `boss` |
| Spawning | `spawnEnemy()`, `spawnBoss()`, `maybeSpawnPowerUp()` |
| Combat | `fireWeapon()` (`vulcan` / `laser`, levels 1–3), `useBomb()`, `addScore()`, `breakChain()`, `applyPowerUp()` |
| Boss attacks | `BOSS_PATTERNS` (array of pattern lists per boss), `fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`, `fireCross`, `fireHomingSeeded`, `fireDoubleRing`, `updateBoss()`, `killBoss()` |
| Rendering | `drawPlane`, `drawBossShip`, `drawClouds`, `draw()` |
| Main loop | `update(dt)`, `loop(now)` (driven by `requestAnimationFrame`, `dt` clamped to 50 ms) |

Game flow: `startBtn` → `resetGame()` → `loop` calls `update` + `draw` while `running && !paused`. Pause/resume via `togglePause()`. Game over via `loseLife()` → `endGame()`, which updates the best score in `localStorage`.

## Controls (keep in sync with the in-game hint)

- **Move:** Arrow keys or WASD; mouse moves the ship; touch drag on the left zone (virtual joystick).
- **Fire:** Space (held), mouse button / canvas click, or the on-screen FIRE button.
- **Bomb:** X or Shift, or the BOMB button.
- **Pause:** P or Esc.
- **Mute** and **reduced-motion** are toggled from HUD buttons and persisted.

The control hint is the `#controlsHint` paragraph in the overlay markup. If you change a binding, update that text too.

## Conventions

- **Single file:** Do not split `index.html` into modules or add a build step unless the user asks. Everything stays in this file.
- **No external dependencies:** Do not add CDN scripts or fonts without an explicit request.
- **Style:** Match the existing code — 2-space indentation, `const`/`let`, arrow functions for callbacks, and camelCase identifiers. Tuning values are inline numbers in the data tables above; prefer editing those tables over hard-coding new magic numbers in logic.
- **Frame-rate independence:** Movement and timers scale with `dt` (seconds). New per-frame motion should do the same.
- **Accessibility:** Preserve `aria-live` announcements (`announce()`), the reduced-motion path (`reducedMotion`), and the `prefers-reduced-motion` default.
- **Storage:** All persisted values use the `skyfighter.` prefix. Wrap new `localStorage` access in the same defensive style the file already uses, since private-browsing or blocked storage can throw.
- **Mobile:** The layout must work at phone width with `touch-action: none`; test touch paths when changing input code.

## Verifying changes

There are no automated tests or linters. To verify a change:

1. Open `index.html` in a browser (or serve it locally).
2. Play through at least one stage on each difficulty you touched.
3. Check the console for errors, and confirm pause, bomb, weapon power-ups, boss fights, and game over all still work.
4. For input changes, test keyboard, mouse, and touch controls.

A headless Playwright run can load the page and check for console errors if a scripted check is useful.

## Git

- Development branch for this session: `claude/gifted-tesla-tb8j1s`. Push there with `git push -u origin <branch>`.
- Do not open pull requests unless the user asks.
- Commit messages should describe the gameplay or code change, not the tooling.
