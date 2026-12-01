# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

**Sky Fighter** is a Raiden-style vertical shoot-'em-up that runs entirely in the browser. The whole game is a single self-contained file:

- `index.html` (~1,670 lines): inline `<style>`, markup for the HUD/overlays/touch controls, and one inline `<script>` IIFE containing all game logic.
- `README.md`: minimal placeholder.

There is no build step, no package manager, no bundler, and no test suite. Do not introduce any of these unless asked.

## Running locally

Open `index.html` directly in a browser, or serve the directory with any static server, e.g.:

```sh
python3 -m http.server 8000   # then visit http://localhost:8000
```

## Code layout (inside `index.html`)

The script is wrapped in `(function () { 'use strict'; ... })()`. Sections, in file order:

| Section | Purpose |
|---|---|
| DOM refs | `getElementById` lookups for canvas, HUD, overlays, touch controls |
| `STORAGE_*` keys | `localStorage` keys: `skyfighter.bestScore`, `.muted`, `.difficulty`, `.reducedMotion` |
| Adaptive performance | `trackPerf` drops render `quality` (0–2) when frame time is high |
| Config tables | `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES` (sky palettes per stage), `ENEMY_TYPES`, `BOSSES` |
| Audio | Lazy `ensureAudio()` WebAudio context; `beep`, `noiseBurst`, `panFor`; SFX keyed by `EXPLODE_SFX` |
| HUD/FX helpers | `renderHearts`, `renderBombs`, `flashHit`, `showComboPop`, `showStageBanner`, `screenShake` |
| Canvas sizing | `BASE_W = 480`, `BASE_H = 720`; `resize()` scales the canvas to fit the viewport |
| Touch controls | Virtual joystick (`joystick*`) and fire/bomb buttons; `canvasPointFromEvent` |
| Game state | `resetGame()` initialises the run; `player`, enemies, bullets, power-ups |
| Spawning | `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp` |
| Combat | `fireWeapon`, `useBomb`, `addScore`, `breakChain`, `rectsOverlap`, `spawnExplosion` |
| Update/draw | `update(dt)` (logic), `draw()` (rendering), `loop(now)` (rAF driver, `dt` clamped to 50 ms) |
| Bosses | `BOSS_PATTERNS` (bullet patterns: radial, spiral, cross, homing, etc.), `updateBoss`, `killBoss` |
| Lifecycle | `loseLife`, `endGame`, `togglePause` |

Entry point: the `startBtn` click handler calls `ensureAudio()` and `resetGame()`. The rAF loop starts at the bottom of the script.

## Controls

- Move: arrow keys or WASD (`ArrowLeft`/`KeyA`, etc.)
- Fire: Space (hold for continuous fire)
- Bomb: X, or either Shift key
- Pause: P or Escape
- Touch: on-screen joystick plus fire and bomb buttons

Weapons toggle between `vulcan` and `laser` via a power-up (`applyPowerUp`).

## Conventions

- **Single file.** Keep game code in `index.html`, unless the user asks for a split. Don't add a bundler or framework.
- **Game-loop timing.** Movement and timers are multiplied by `dt` (seconds). Don't use frame counts for gameplay timing.
- **Fixed logical resolution.** Game coordinates are in `BASE_W × BASE_H` (480 × 720); the canvas is CSS-scaled. Don't hardcode pixel positions that assume a different size.
- **Tunables live in tables.** Difficulty, enemy stats, boss stats, and themes are plain object/array literals near the top of the script. Prefer editing those over adding magic numbers in logic.
- **Accessibility.** Respect `reducedMotion` (it gates screen shake and similar effects) and keep the `#srLive` aria-live region updated via `announce()` for important state changes.
- **Persistence.** Only the four `skyfighter.*` `localStorage` keys are used. Wrap new storage access in a clear, named constant.
- **Audio** starts only after a user gesture; `ensureAudio()` is called on keydown, start, and touch. Keep new sounds routed through the existing helpers.
- **Style.** Match the existing 2-space indent, single quotes in JS, `const`/`let`, and arrow functions for callbacks.

## Verifying changes

There are no automated tests or linters configured. To check a change:

1. Open `index.html` in a browser (or serve it) and check the console for errors.
2. Play a run on each difficulty, and confirm HUD, pause, bomb, weapon switch, boss fight, stage transition, and game-over/best-score updates still work.
3. Check touch controls and a narrow viewport if the change touches layout or input.

## Git

- Develop on the branch assigned for the session (currently `claude/gifted-tesla-nrvsht`). Don't push to other branches without permission.
- Don't open pull requests unless explicitly asked.
