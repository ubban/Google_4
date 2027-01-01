# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo is **Sky Fighter**, a single-file browser shoot-'em-up (Raiden-style vertical scroller) written in vanilla HTML, CSS and JavaScript. There is no build step, no bundler, no package manager and no test suite.

- `index.html` — the entire game: markup, CSS (`<style>`, roughly lines 10–362), the canvas element, and one IIFE-wrapped `<script>` (roughly lines 422–1668) containing all game logic.
- `README.md` — minimal project readme (title only).
- `CLAUDE.md` — this file.

To run the game, open `index.html` in a browser. Nothing needs to be installed.

## Repository layout and history

- Commit history so far: `Initial commit` → `Add Sky Fighter: Raiden-style vertical shoot-em-up game`.
- Development branch for automated work: `claude/gifted-tesla-ebu313`. Commit and push there unless told otherwise.

## Architecture of `index.html`

The script is a single `(function () { 'use strict'; ... })();` closure. Everything is private; nothing is exposed on `window`.

Major sections, in file order:

1. **DOM references** — cached `getElementById` / `querySelectorAll` lookups for the canvas, HUD, overlay, touch controls, and buttons.
2. **Storage keys** — `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion` (all in `localStorage`).
3. **Accessibility helper** — `announce(text)` writes to the `#srLive` live region.
4. **Adaptive quality** — `trackPerf(dt)` keeps a 45-frame rolling average and steps `quality` between 0 (full), 1 (medium) and 2 (low).
5. **Config tables** — `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES` (sky palettes per stage), `ENEMY_TYPES`, `BOSSES`.
6. **Audio** — a lazily created `AudioContext` (`ensureAudio`), with helpers `beep`, `noiseBurst`, `panFor`, and a `sfx` object of named sound effects.
7. **HUD helpers** — `renderHearts`, `renderBombs`, `flashHit`, `flashBomb`, `showComboPop`, `showStageBanner`, `screenShake`.
8. **Settings UI** — mute, reduced-motion and difficulty buttons, each persisted to `localStorage`.
9. **Sizing** — `resize()` keeps a fixed 480×720 logical canvas (`BASE_W`, `BASE_H`) and scales it CSS-side to fit the window, capped at 1.6×.
10. **Input** — keyboard (`keys` map), a virtual joystick and FIRE/BOMB buttons for touch, and mouse steering and firing on the canvas.
11. **Game state and lifecycle** — `resetGame()` initialises all state; `togglePause`, `loseLife`, `endGame`, `killBoss`.
12. **Spawning and entities** — `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, `spawnExplosion`, `rectsOverlap` for collisions.
13. **Weapons and scoring** — `fireWeapon` (`vulcan` spread by level, `laser` as the alternate weapon), `applyPowerUp` (`life`, `bomb`, `weapon` pickups), `addScore`, the combo chain (`breakChain`), and `useBomb`.
14. **Boss patterns** — `BOSS_PATTERNS` and bullet-pattern helpers (`fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`, `fireCross`, `fireHomingSeeded`, `fireDoubleRing`), driven by `updateBoss(dt)`.
15. **Update and draw** — `update(dt)` runs game logic; `draw()` renders everything to the canvas, including `drawPlane`, `drawBossShip` and `drawClouds`.
16. **Main loop** — `loop(now)` computes a clamped `dt` (max 0.05 s), calls `trackPerf`, then `update` and `draw` while running and not paused. It is started with `requestAnimationFrame`.

## Gameplay facts

- **Difficulty** (`easy` / `normal` / `hard`) sets lives (4 / 3 / 3), bombs (3 / 2 / 2), spawn rate, enemy speed, enemy fire chance and boss HP multiplier.
- **Stages**: when `stageKills` reaches `KILLS_PER_STAGE` (18), a boss from `BOSSES` is spawned about 1.2 s later (`spawnBoss`). Each stage changes the theme from `THEMES`.
- **Enemies**: `grunt` and `interceptor` from stage 1, `tank` from stage 2. Interceptors weave.
- **Power-ups** are `life`, `bomb`, and `weapon`. The `weapon` pickup raises the weapon level up to 3; at level 3 it switches between `vulcan` and `laser` and resets the level to 1. The weapon name and level are shown in the HUD.
- **Combo chain** raises the score multiplier; losing a life breaks the chain.

## Controls

| Action | Desktop | Touch |
|---|---|---|
| Move | Arrow keys / WASD, or mouse over canvas | Drag left zone (joystick) |
| Fire | Space (hold), or mouse button on canvas | FIRE button (hold) |
| Bomb | X or Shift | BOMB button |
| Pause | P or Esc | Pause button in HUD |

Keep `#controlsHint` in the overlay in sync with any control change.

## Conventions for editing this codebase

- **Keep it a single file** unless the user asks to split it. Do not add a build step, framework, or npm dependency without explicit approval.
- **Vanilla JS only**, ES2015+ syntax, with `'use strict'` inside the IIFE. Match the existing style: 2-space indent, single quotes, `const`/`let`, arrow functions for callbacks.
- **Do not leak globals.** New code goes inside the IIFE. Use `const` for config tables and name them in `UPPER_SNAKE_CASE`.
- **Persist settings through the existing `STORAGE_*` keys** with the `skyfighter.` prefix. Add a new key constant alongside the others rather than inlining strings.
- **Respect reduced motion.** Effects such as `screenShake` and flashes should honour the `reducedMotion` flag, which toggles the `reduced-motion` body class.
- **Keep the fixed logical resolution.** Game coordinates use the 480×720 base; do not hard-code the real canvas size.
- **Use the existing helpers** (`beep`, `noiseBurst`, `spawnExplosion`, `announce`, `showStageBanner`) instead of duplicating their logic.
- **Frame-rate independence.** Movement and timers should scale by `dt`, which is already clamped.
- **Mobile and desktop must both work.** Any new control needs a keyboard path and a touch path, and the controls hint must describe both.

## Verification

There are no automated tests or linters. To verify a change:

1. Open `index.html` in a desktop browser and play through at least one stage and one boss on `normal`.
2. Check the HUD, pause/resume, bomb, mute, reduced-motion and difficulty toggles.
3. Reload the page and confirm the best score and settings persist.
4. For touch changes, test in a mobile-sized viewport (for example with browser devtools' device emulation) or on a phone.
5. Check the browser console for errors during play.

A syntax check can be run on the script without a browser, for example by extracting the `<script>` block and running `node --check`.

## Git workflow

- Commit messages: short imperative subject line, then an optional body explaining the why.
- Push to `claude/gifted-tesla-ebu313` with `git push -u origin claude/gifted-tesla-ebu313`.
- Do not open a pull request unless the user explicitly asks for one.
- Do not commit secrets or local settings files.
