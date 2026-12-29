# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

**Sky Fighter** is a Raiden-style vertical shoot-'em-up that runs entirely in the browser.
The whole game is a single self-contained file, `index.html` (inline CSS, inline JavaScript,
HTML5 Canvas, Web Audio API). There is no build step, no bundler, no package manager and no
external dependencies.

| File | Purpose |
| --- | --- |
| `index.html` | The entire game: markup (~line 1–421), styles (`<style>`, ~lines 10–359), and game logic (`<script>`, ~lines 422–1667). |
| `README.md` | Placeholder project readme. |
| `CLAUDE.md` | This file. |

## Running the game

No install step is needed. Open `index.html` directly in a browser, or serve the directory with any
static server, for example:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000/index.html
```

There is no test suite, linter or CI configured. Verify changes by playing the game in a browser
(including the touch controls if the change touches input or layout).

## Code layout inside `index.html`

The game script is one IIFE (`(function () { 'use strict'; ... })();`). Within it, roughly in order:

1. **DOM references and constants** – element lookups (`canvas`, `hudEls`, buttons), `STORAGE_*`
   localStorage keys, `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes),
   `ENEMY_TYPES` (`grunt`, `interceptor`, `tank`), and `BOSSES` (six bosses, cycled by stage).
2. **Persistent settings** – best score, mute, difficulty and reduced-motion, all stored under the
   `skyfighter.*` localStorage keys.
3. **Adaptive quality** – `trackPerf()` watches frame times and steps a `quality` level (0–2) up or
   down to keep the frame rate playable.
4. **Audio** – `ensureAudio()` lazily creates the `AudioContext`; `beep()` and `noiseBurst()` are the
   synth primitives behind the `sfx` object. Sound is skipped while `muted` is true.
5. **HUD and feedback** – `renderHearts()`, `renderBombs()`, `flashHit()`, `flashBomb()`,
   `showComboPop()`, `showStageBanner()`, `screenShake()`, and `announce()` for screen readers
   (writes to the `#srLive` live region).
6. **Input** – keyboard (`keys` map), touch joystick and buttons, and mouse/pointer targeting.
7. **Game state and loop** – `resetGame()`, `update(dt)`, `draw()`, and `loop(now)` driven by
   `requestAnimationFrame`. Entities are plain objects in arrays (`bullets`, `enemyBullets`,
   `enemies`, `powerUps`, `particles`, and the current `boss`).
8. **Weapons and power-ups** – `fireWeapon()`, `applyPowerUp()` (types: `life`, `bomb`, `weapon`),
   and the weapon progression (`vulcan` and `laser`, each with levels 1–3).
9. **Bosses** – `spawnBoss()`, `updateBoss()`, `killBoss()`, and `BOSS_PATTERNS` (radial, aimed spread,
   columns, spiral, cross, homing, double ring).
10. **Flow control** – `loseLife()`, `endGame()`, `togglePause()`, and the `startBtn` handler.

Drawing helpers (`drawPlane`, `drawBossShip`, `drawClouds`) are used only by `draw()`.

## Gameplay reference

- **Controls (keyboard):** arrows or WASD to move, Space to fire (hold for auto-fire),
  X or Shift to use a smart bomb, P or Escape to pause.
- **Controls (mouse):** move the pointer over the canvas to steer; hold the mouse button to fire.
- **Controls (touch):** left-side joystick to move, fire button, and bomb button.
- **Difficulty:** `easy`, `normal` (default) and `hard` change spawn rate, enemy speed, enemy fire
  chance, starting lives and bombs, and boss HP multiplier.
- **Stages:** each stage ends after `KILLS_PER_STAGE` (18) kills, then a boss fights. Defeating a
  boss advances the stage and cycles the theme and boss.
- **Scoring:** enemies award points from `ENEMY_TYPES`; chaining kills builds a multiplier that
  breaks when the chain timer expires.

## Conventions

- **Keep it a single file.** Do not split `index.html` into modules or add a build step unless the
  user asks for it.
- **Vanilla JS only.** No frameworks or libraries. Use `const`/`let`, arrow functions and the existing
  helper style.
- **Preserve the IIFE and `'use strict'`.** New game-state variables belong inside the IIFE, not on
  `window`.
- **Frame-rate independence.** Movement and timers use the `dt` passed to `update(dt)`; keep new
  motion consistent with that.
- **Accessibility.** Respect `reducedMotion` (skip or soften screen shake, flashes and particle
  bursts). Announce important state changes through `announce()`.
- **Persistence keys.** Any new saved setting should use the `skyfighter.<name>` prefix and be read
  with a sensible default, since localStorage can be empty or unavailable.
- **Touch and mouse parity.** Any new input must work with keyboard, mouse and touch, and the
  touch layout must stay usable on small portrait screens (`touch-action: none` is set globally).
- **Responsive canvas.** The game renders at a fixed logical size (`BASE_W` 480 × `BASE_H` 720) and
  `resize()` scales it to the window; keep coordinates in logical units.

## Git workflow

- Develop on the branch assigned for the session (currently `claude/gifted-tesla-r8rwx5`).
- Do not push to other branches without explicit permission.
- Do not open pull requests unless explicitly asked.
- Keep commits focused; describe gameplay-visible changes in the commit message.
