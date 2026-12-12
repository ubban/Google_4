# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small static web project. Its only real content is **Sky Fighter**, a
Raiden-style vertical shoot-'em-up played in the browser on an HTML5 `<canvas>`.

| File        | Purpose                                                              |
|-------------|----------------------------------------------------------------------|
| `index.html`| The entire game: markup, inline CSS (`<style>`), and inline JS (`<script>`), ~1,670 lines. |
| `README.md` | Placeholder title only.                                              |

There is no build step, no package manager, no bundler, no test suite, and no
linter configuration. Nothing needs to be installed.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server
(for example `python3 -m http.server` from the repo root, then visit `localhost:8000`).

## Architecture of `index.html`

Everything lives in one IIFE (`(function () { 'use strict'; ... })()`) inside the
single `<script>` block. Keep new code inside that IIFE so it does not leak globals.

Major sections, in file order:

1. **DOM references**: `const xxxEl = document.getElementById(...)` near the top.
2. **Storage keys**: `STORAGE_BEST`, `STORAGE_MUTE`, `STORAGE_DIFF`, `STORAGE_REDUCED`
   (all under the `skyfighter.*` prefix in `localStorage`).
3. **Adaptive performance**: `trackPerf` drops render quality (`quality` 0–2) when
   frame time is consistently high.
4. **Tuning data**: `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes),
   `ENEMY_TYPES`, `BOSSES`. Balance changes should usually go here rather than into logic.
5. **Audio**: `ensureAudio`, `beep`, `noiseBurst`, with `EXPLODE_SFX` mapping. Sounds are
   synthesized with Web Audio; `muted` is persisted.
6. **UI helpers**: HUD rendering (`renderHearts`, `renderBombs`), flashes, combo pops,
   stage banners, screen shake, `announce` (screen-reader live region).
7. **Layout and input**: `resize()` fits a fixed `BASE_W × BASE_H` (480 × 720) logical
   canvas into the viewport. Keyboard listeners and touch joystick/buttons feed the
   same `keys` / `firing` state.
8. **Game state**: `resetGame`, `update(dt)` (movement, firing, collisions, spawning),
   `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, `applyPowerUp`, `useBomb`,
   `fireWeapon`, `addScore` / `breakChain` (kill-chain multiplier), `loseLife`, `endGame`.
9. **Bosses**: `BOSS_PATTERNS` are bullet-pattern functions (`fireRadial`, `fireCross`,
   `fireSpiralBurst`, …) selected by `updateBoss`. `killBoss` advances the stage.
10. **Rendering**: `drawPlane`, `drawBossShip`, `drawClouds`, `draw()`. Drawing is
    canvas 2D only; there is no WebGL.
11. **Main loop**: `loop(now)` drives `update` and `draw` via `requestAnimationFrame`.

### Controls (for reference when changing input code)

- Move: arrow keys or `WASD`
- Fire: `Space` (hold) or the on-screen fire button
- Smart bomb: `X` or either `Shift`
- Pause: `P` or `Escape`
- Touch: left-side joystick plus fire/bomb buttons

### Persisted state

| Key                        | Meaning                          |
|----------------------------|----------------------------------|
| `skyfighter.bestScore`     | High score                       |
| `skyfighter.muted`         | `'1'` when audio is muted        |
| `skyfighter.difficulty`    | `easy` / `normal` / `hard`       |
| `skyfighter.reducedMotion` | `'1'` / `'0'`; defaults to OS preference if unset |

Any new persisted value should use the `skyfighter.` prefix, and reads/writes should
tolerate `localStorage` being unavailable (private mode, blocked storage).

## Conventions

- **Single file.** Keep CSS and JS inline in `index.html` unless the user asks for a
  split. Do not introduce a build tool, framework, or npm dependency without asking.
- **No external assets.** Graphics are drawn procedurally on canvas and sounds are
  synthesized with Web Audio. The favicon is an inline SVG data URI. Do not add
  network-loaded images, fonts, or scripts.
- **Keep the fixed logical resolution.** Game coordinates use `BASE_W` / `BASE_H`;
  scale only at the presentation layer in `resize()`.
- **Frame-rate independence.** `update(dt)` takes a delta time. New movement or timers
  should be expressed in time-based units, not per-frame counts.
- **Respect reduced motion.** Anything that shakes, flashes, or pulses should check the
  `reducedMotion` flag, as the existing screen shake and vignette do.
- **Accessibility.** Announce important state changes through `announce()`, keep
  controls as real `<button>` elements, and keep the HUD readable on small screens.
- **Mobile first.** Verify layout at phone width (the viewport meta disables zoom;
  `touch-action: none` is set on the body and canvas). Do not add page scrolling.
- **Style.** Match the existing code: 2-space indentation, `const`/`let`, arrow functions
  for callbacks, semicolons on statements, and `// ---------- Name ----------` section banners.

## Making changes

- Read the relevant section before editing; the file is large, so search with
  `grep -n` for function names rather than reading it all.
- Balance tweaks (speeds, HP, spawn rates, score values, boss HP multipliers) belong in
  the tuning tables listed above.
- After any change, load the game in a browser and check at least: the title overlay
  starts a run, the HUD updates, a boss fight can be reached, pause works, and the
  layout holds at a narrow (phone) viewport. There are no automated tests to run.

## Git

- Development branch for this work: `claude/gifted-tesla-iiiqn8`.
- Commit messages: short imperative summary line, optional body explaining *why*.
- Do not open a pull request unless the user asks for one.
