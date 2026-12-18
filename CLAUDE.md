# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small static web project. Its only real content is **Sky Fighter**, a
Raiden-style vertical shoot-em-up built as a single-page HTML5 canvas app.

| File         | Purpose                                                         |
|--------------|-----------------------------------------------------------------|
| `index.html` | The entire game: markup, CSS (`<style>`), and JavaScript (`<script>`). |
| `README.md`  | Minimal project readme.                                         |

There is no build step, package manager, test suite, linter, or CI configuration.
Do not add one unless asked.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server, e.g.:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000/
```

## Architecture of `index.html`

- **Structure:** a `<canvas id="gameCanvas">`, HUD elements (score, best, multiplier,
  weapon name/level, hearts, bombs, boss bar), an overlay card for title/pause/game-over,
  touch controls (joystick, fire, bomb), and a vignette/flash layer.
- **Script:** one IIFE (`'use strict'`) containing all game logic. Key sections, in file order:
  - Constants: storage keys (`skyfighter.*`), `DIFFICULTIES`, `THEMES`, `ENEMY_TYPES`, `BOSSES`,
    `BOSS_PATTERNS`, `KILLS_PER_STAGE`, `BASE_W`/`BASE_H` (480×720 logical resolution).
  - Audio: lazily created `AudioContext` (`ensureAudio`), with `beep` and `noiseBurst` helpers.
    Audio respects the mute toggle.
  - Input: keyboard (`keys[e.code]`), mouse/touch via `canvasPointFromEvent`, and virtual
    joystick/buttons on touch devices.
  - Game state: `resetGame`, `update(dt)`, `draw()`, and the `loop(now)` driver run via
    `requestAnimationFrame`.
  - Weapons and bombs: `fireWeapon`, `useBomb`, and weapon power levels.
  - Bosses: `spawnBoss`, `updateBoss`, `killBoss`, and the bullet-pattern functions
    (`fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`, `fireCross`,
    `fireHomingSeeded`, `fireDoubleRing`) referenced by `BOSS_PATTERNS`.
  - Flow: `loseLife`, `endGame`, `togglePause`.
- **Persistence:** `localStorage` keys `skyfighter.bestScore`, `skyfighter.muted`,
  `skyfighter.difficulty`, and `skyfighter.reducedMotion`. Reads and writes are direct calls.
- **Accessibility:** a reduced-motion setting, and an `srLive` live region used by `announce()`.

## Controls

- Keyboard: **Arrows / WASD** move (tracked in `keys[e.code]`); **Space** fires (default prevented);
  **P** or **Escape** pauses; **X** or **Shift** uses a bomb.
- Mouse: move to steer, click to fire (`canvasPointFromEvent`).
- Touch: drag left side to fly (virtual joystick), tap FIRE, tap BOMB. Shown when a touch device is detected.

## Conventions and guidance

- **Keep it a single file.** Game logic, styles, and markup live in `index.html`. Do not split
  out modules or add a bundler without an explicit request.
- **No dependencies.** Use only browser APIs (canvas 2D, Web Audio, `localStorage`). Do not add
  CDN libraries unless asked.
- **Preserve the IIFE and `'use strict'`.** Helpers are scoped inside the IIFE; do not leak globals.
- **Use the logical resolution.** Game coordinates are in the 480×720 space set up by `resize()`.
  Keep new entities and HUD positioning consistent with `BASE_W`/`BASE_H`.
- **Frame-rate independence.** Game updates take `dt`; express movement and timers in terms of it.
- **Storage keys.** New persisted settings should use the `skyfighter.` prefix and be
  read with a fallback default, as the existing keys are.
- **Keep the game playable on touch and keyboard.** Any new control should work on both
  input paths, or be explained as keyboard-only.
- **Verify changes in a browser.** There are no automated tests, so open the game, start a run,
  and exercise the changed behavior (weapons, bosses, pause, difficulty, mute) before committing.

## Git

- Development branch: `claude/gifted-tesla-6kzgyl`. Push there; do not push to `main` without permission.
- Write clear commit messages that describe the gameplay or code change.
- Do not open a pull request unless explicitly asked.
