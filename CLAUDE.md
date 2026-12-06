# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small, dependency-free browser game: **Sky Fighter**, a Raiden-style vertical shoot-'em-up. The entire game lives in one file, `index.html` (~1,670 lines: inline CSS, inline JavaScript, no build step, no external assets). `README.md` is a placeholder with only a title.

There is no package manager, test suite, linter, or build config. Do not add one unless asked.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server, e.g. `python3 -m http.server` from the repo root, then visit `http://localhost:8000`.

For a headless check, a Playwright script can load `file:///.../index.html` (see the environment notes for the pre-installed Chromium).

## File layout (`index.html`)

- `<head>`: meta tags, an inline SVG favicon, and a single `<style>` block. Colors and layout for the HUD, overlay, touch controls, vignette/flash effects, and a `body.reduced-motion` class that disables animations.
- `<body>`: DOM scaffolding only. Key IDs: `#gameCanvas`, `#hud` (hearts, bombs, score, weapon, multiplier), `#bossBarWrap`, `#comboPop`, `#stageBanner`, `#touchControls` (`#moveZone`, `#joystickBase`, `#actionZone`), `#overlay` / `#overlayCard` (start, pause, game-over screens), `#srLive` (screen-reader live region).
- `<script>`: one IIFE containing everything, in this order:
  1. Storage keys (`skyfighter.*`) and the `announce()` helper for screen readers.
  2. Adaptive performance tracking (`trackPerf`).
  3. Config tables: `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES`, `BOSSES`.
  4. Settings UI wiring (mute, reduced motion, difficulty buttons).
  5. Audio: a WebAudio synth (`ensureAudio`, `beep`, `noiseBurst`, `sfx`). No audio files.
  6. Visual effects: hearts/bombs HUD rendering, hit flash, combo pop, stage banner, screen shake.
  7. Canvas sizing (`BASE_W = 480`, `BASE_H = 720`, scaled in `resize()`).
  8. Input: keyboard (`keys`), touch joystick, fire/bomb buttons, mouse steering and click-to-fire.
  9. Game state: `resetGame()`, entity spawning (`spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`), weapons (`fireWeapon`), bombs (`useBomb`), scoring/combo (`addScore`, `breakChain`), and the main `update(dt)`.
  10. Boss attack patterns: `BOSS_PATTERNS` and helpers (`fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`, `fireCross`, `fireHomingSeeded`, `fireDoubleRing`), plus `updateBoss`, `killBoss`.
  11. Lifecycle: `loseLife()`, `endGame()`, `togglePause()`.
  12. Rendering: `draw()` and its helpers (`drawPlane`, `drawBossShip`, `drawClouds`).
  13. `loop(now)` via `requestAnimationFrame`, and the start-button handler.

## Controls (keep in sync with the on-screen hint in `#controlsHint`)

- Keyboard: Arrows/WASD move, Space fire, X or Shift bomb, P or Esc pause.
- Mouse: move to steer, click to fire.
- Touch: drag left zone to fly, tap FIRE, tap BOMB.

## Game constants and where to change them

- Difficulty (`DIFFICULTIES`): spawn rates, enemy speed, shoot chance, starting lives and bombs, and boss HP multiplier for `easy` / `normal` / `hard`.
- Stages: after `KILLS_PER_STAGE` (18) kills the boss spawns (`spawnBoss`); defeating it (`killBoss`) increments `stage`. Theme is `THEMES[(stage - 1) % THEMES.length]` and boss design is `BOSSES[(stage - 1) % BOSSES.length]`.
- Enemies (`ENEMY_TYPES`): `grunt`, `interceptor` (weaving), `tank` (4 HP, appears from stage 2). `minStage` gates when each type can spawn.
- Bosses (`BOSSES`) each have a name, colors, and `hpMul`; their attack patterns are in `BOSS_PATTERNS`.
- Scoring: base points are on each enemy type (`score`); combos are handled by `addScore` / `breakChain`.

## Persistence

The only persistence is `localStorage`, under these keys:

- `skyfighter.bestScore`: best score (number).
- `skyfighter.muted`: `'1'` when muted.
- `skyfighter.difficulty`: `easy` | `normal` | `hard`.
- `skyfighter.reducedMotion`: `'1'` or `'0'`. If unset, the `prefers-reduced-motion` media query decides the default.

Any change to these keys or their formats must keep existing saved values readable.

## Conventions

- Keep the project as a single self-contained HTML file unless the user asks for a split. Do not add npm dependencies, CDN scripts, or external audio/image assets.
- Match the existing style: 2-space indentation, single quotes in JS, `const`/`let` (no `var`), section banners written as `// ---------- Name ----------`.
- Timing uses a `dt` value passed into `update(dt)`; keep new movement frame-rate independent.
- Respect reduced motion: new flashing, shaking, or pulsing effects should be gated by `reducedMotion` / `body.reduced-motion`.
- Keep the layout working on phones (touch controls, `safe-area-inset` padding, `touch-action: none`) as well as desktop.
- Accessibility: announce important state changes through `announce()` so they reach `#srLive`.

## Verifying changes

There are no automated tests. After editing, verify by:

1. Loading `index.html` in a browser and checking the console for errors.
2. Starting a game, then exercising the changed path (movement, firing, bombs, boss, pause, game over).
3. Checking both desktop (keyboard/mouse) and a narrow mobile viewport (touch controls and HUD wrapping) when UI or layout changes.

## Git

- Development branch for this work: `claude/gifted-tesla-1o9m5b`. Do not push to other branches without explicit permission.
- Do not open pull requests unless the user asks.
