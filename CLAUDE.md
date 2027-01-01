# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo is **Sky Fighter**, a single-file, browser-based, Raiden-style vertical shoot-'em-up. There is no build system, no package manager, and no test suite.

- `index.html` — the entire game: markup, CSS (`<style>`, ~lines 10–359), DOM (`<body>`, ~lines 360–421), and game logic (one IIFE inside `<script>`, ~lines 422–1667).
- `README.md` — a one-line stub. Not a real user-facing doc.

## Running and verifying

- Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`).
- There are no automated tests or linters configured. Verify changes by loading the page and playing: check the start overlay, difficulty buttons, firing, bombs, pause, mute, reduced-motion toggle, and game over.
- For UI changes, check both desktop (keyboard/mouse) and touch layouts. Touch controls are shown on small/touch screens.
- Browser-side behaviour is the only runtime; there is no server component.

## Code layout inside `index.html`

The script is wrapped in a single `(function () { ... })();` IIFE. Nothing is exposed on `window`, so keep new code inside that scope.

Sections appear in roughly this order:

1. **DOM references** — `const xxxEl = document.getElementById(...)` at the top of the script.
2. **Storage keys** — `STORAGE_BEST`, `STORAGE_MUTE`, `STORAGE_DIFF`, `STORAGE_REDUCED` (all prefixed `skyfighter.`). Persisted in `localStorage`.
3. **Adaptive performance** — `trackPerf` samples frame times and steps a `quality` level (0 full, 1 medium, 2 low).
4. **Tuning tables**
   - `DIFFICULTIES` — `easy` / `normal` / `hard`: spawn rates, enemy speed, shoot chance, starting lives and bombs, boss HP multiplier.
   - `KILLS_PER_STAGE` (18) — kills needed to advance a stage.
   - `THEMES` — six sky palettes, cycled per stage.
   - `ENEMY_TYPES` — `grunt`, `interceptor` (weaving), `tank` (4 HP, appears from stage 2).
   - `BOSSES` — six bosses (VANGUARD, BEHEMOTH, SPECTER, DREADNOUGHT, WRAITH, TITAN) with colours and `hpMul`.
5. **Audio** — `ensureAudio`, `beep`, `noiseBurst`, and an `sfx` object. Audio is created lazily on the first user gesture; respect the `muted` flag.
6. **HUD and feedback** — `renderHearts`, `renderBombs`, `flashHit`, `flashBomb`, `showComboPop`, `showStageBanner`, `screenShake`. Screen-shake/flash are suppressed when reduced motion is on.
7. **Input** — keyboard (`keys` map, `keydown`/`keyup`), mouse (steer + fire via `canvas` events), and touch (`joystick*` for the move zone, `fireBtn`, `bombBtn`).
8. **Game state** — `resetGame()` initialises everything. `update(dt)` advances the simulation; `draw()` renders it. `loop(now)` drives both via `requestAnimationFrame`, clamping `dt` to 0.05 s.
9. **Weapons and power-ups** — `fireWeapon()` with weapon levels (`VULCAN`, `LASER`), `applyPowerUp(type)` for `life`, `bomb`, and `weapon` pickups (`maybeSpawnPowerUp`).
10. **Bosses** — `spawnBoss`, `updateBoss`, `killBoss`, and the `BOSS_PATTERNS` array of bullet patterns (`fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`, `fireCross`, `fireHomingSeeded`, `fireDoubleRing`).
11. **Lifecycle** — `loseLife`, `endGame`, `togglePause`, and the start button handler at the bottom.

### Controls (as implemented)

| Action | Keyboard | Mouse | Touch |
| --- | --- | --- | --- |
| Move | Arrows / WASD | Move pointer over canvas | Drag left zone (joystick) |
| Fire | Space (hold) | Hold mouse button | FIRE button |
| Bomb | X or Shift | — | BOMB button |
| Pause | P or Esc | Pause button (top bar) | Pause button |

Mute and reduced-motion toggles are in the top bar. The `controlsHint` paragraph in the overlay describes these controls to the player; keep it in sync if controls change.

## Conventions

- **Single file.** Do not split the game into multiple files or add a bundler unless the user asks. Keep CSS, markup, and JS in `index.html`.
- **No dependencies.** Use vanilla JS and the Canvas 2D API. Do not add CDN libraries without an explicit request.
- **Tuning in tables.** Prefer adding or changing values in the `DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, and `THEMES` tables rather than hard-coding numbers in logic.
- **Persist player settings** through the existing `STORAGE_*` keys and `localStorage`. Wrap new storage reads in the same style as the existing ones.
- **Accessibility.** Announce state changes through `announce()` (the `#srLive` region). Honour `reducedMotion` for any new shake, flash, or pulse effect.
- **Comments** use `// ---------- Section ----------` banners to delimit sections. Match that style when adding a section.
- Match the surrounding indentation (2 spaces) and quote style (single quotes) in the script.

## Git

- Develop on the branch assigned for the session (currently `claude/gifted-tesla-cgpgct`). Do not push to other branches without permission.
- Do not create pull requests unless explicitly asked.
