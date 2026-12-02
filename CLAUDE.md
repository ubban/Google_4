# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

**Sky Fighter** is a Raiden-style vertical shoot-'em-up built as a single self-contained HTML5 canvas page. There is no build system, package manifest, bundler, framework, or test suite.

Files:

- `index.html` — the entire game: markup, CSS (`<style>` at the top), and JavaScript (`<script>` starting around line 422). All game code lives in one IIFE.
- `README.md` — minimal placeholder.

## Running the game

No install step. Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`) and visit it. There are no automated tests or lint scripts to run; verify changes by playing the game in a browser.

## Controls (as shown in the in-game hint)

- Mouse: move to steer, click to fire.
- Arrow keys / WASD: move. Space: fire.
- X or Shift: bomb. P or Esc: pause.
- Touch: drag on the left zone to fly, tap FIRE, tap BOMB.

## Code structure (`index.html`)

The script is wrapped in a single `(function () { ... })()` IIFE, so nothing is exposed globally. Key areas, roughly in file order:

- **Constants**: `STORAGE_*` keys, `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes, cycled by `(stage - 1) % THEMES.length`), `ENEMY_TYPES`, `BOSSES`, `BASE_W`/`BASE_H` (480×720 logical resolution scaled by `resize()`).
- **Audio**: `ensureAudio()` lazily creates the AudioContext on first user gesture. Sound effects come from `beep()` and `noiseBurst()`; `panFor()` handles stereo position. Mute state is persisted.
- **UI helpers**: `renderHearts`, `renderBombs`, `flashHit`, `showComboPop`, `showStageBanner`, `screenShake`, and `announce()` for screen-reader text.
- **Input**: keyboard handlers on `window`, a virtual joystick for touch, and mouse/canvas handlers. `keys` and `firing` are the shared input state.
- **Game state**: `resetGame()` initializes state; `update(dt)` runs one frame of simulation; `trackPerf(dt)` tracks frame timing.
- **Rendering**: `drawPlane`, `drawBossShip`, plus parallax clouds, sun glow, and explosions. Drawing is canvas 2D.
- **Weapons and bosses**: `fireWeapon()` handles Vulcan/Laser with three power levels. Boss attacks are functions like `fireRadial`, `fireAimedSpread`, `fireSpiralBurst`, `fireCross`, `fireHomingSeeded`, `fireDoubleRing`, selected from `BOSS_PATTERNS`.
- **Power-ups**: `maybeSpawnPowerUp()` and `applyPowerUp()` (weapon level, bomb, extra life).
- **Persistence**: `localStorage` only (see below).

## Persisted state

All stored in `localStorage` under these keys. Reads and writes should stay tolerant of missing values:

| Key | Meaning |
| --- | --- |
| `skyfighter.bestScore` | High score (number) |
| `skyfighter.muted` | `'1'` or `'0'` |
| `skyfighter.difficulty` | `easy`, `normal` (default), or `hard` |
| `skyfighter.reducedMotion` | `'1'` or `'0'`; if unset, the reduced-motion preference is used |

Changing a key's name or format will silently reset players' saved settings, so treat these as a public contract.

## Conventions

- Keep the game as a single HTML file unless there is a clear reason to split it. Do not add a build step or dependencies without asking.
- Keep everything inside the existing IIFE; avoid new globals.
- Gameplay tuning belongs in the constants at the top of the script (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`) rather than hard-coded in update/draw logic.
- Respect the `reducedMotion` setting when adding screen shake, flashes, or other motion effects.
- Keep the layout working at phone width and with touch input; the game supports both mouse/keyboard and touch.
- Any new user-facing text should be reflected in the controls hint or announced via `announce()` where it matters for accessibility.

## Git

- Development branch for this work: `claude/gifted-tesla-v0sw4a`.
- Write clear commit messages in the imperative mood, matching the existing history style (e.g. "Add ...", "Polish ...").
