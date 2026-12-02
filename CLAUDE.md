# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo is a small, single-page HTML5 canvas game, **Sky Fighter**: a Raiden-style vertical shoot-'em-up. Everything lives in one file, `index.html` (about 1,670 lines: inline `<style>`, markup, and one inline `<script>` IIFE). `README.md` is a placeholder stub.

There is no build step, no package manager, no bundler, no framework, and no test suite. Do not add one unless the user asks.

## Running and verifying

- Run it by opening `index.html` directly in a browser, or serve the folder with any static server (for example `python3 -m http.server`).
- There are no automated tests and no linter configured. Verify changes by loading the game in a browser and playing through the affected path. For a quick syntax check, extract the inline `<script>` block to a file outside the repo and run `node --check` on it.
- Test both desktop (keyboard and mouse) and touch layouts when touching input, HUD, or overlay code. The layout must work at phone width.

## Code layout inside `index.html`

- **`<style>`**: HUD pills, hearts and bombs, overlay card, boss bar, touch controls, vignette and flash effects, and keyframes. The page is dark-only (`color-scheme: dark`).
- **`<body>` markup**: `#container` holds the `#gameCanvas` canvas plus HUD (`#hud`), boss bar (`#bossBarWrap`), combo and stage popups, touch controls (`#touchControls`), and the start/pause overlay (`#overlay`). `#srLive` is a screen-reader live region.
- **`<script>`** (single IIFE, `'use strict'`), roughly in this order:
  1. DOM references and `STORAGE_*` keys.
  2. Adaptive quality (`trackPerf`, `quality` 0 to 2) that lowers effects when frame time is high.
  3. Config tables: `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES`, `BOSSES`.
  4. Audio: `ensureAudio`, `beep`, `noiseBurst`, and the `sfx` helpers. Audio is created lazily on the first user gesture.
  5. HUD helpers: `renderHearts`, `renderBombs`, `flashHit`, `flashBomb`, `showComboPop`, `showStageBanner`, `screenShake`.
  6. Layout and input: `resize` (fixed `BASE_W` 480 by `BASE_H` 720 logical canvas, scaled to fit), keyboard handlers, joystick and touch handlers.
  7. Game state: `resetGame`, then `update(dt)` (movement, firing, spawning, collisions, stage progression) and `draw()`.
  8. Enemies and combat: spawn functions, power-ups, `useBomb`, `fireWeapon`.
  9. Bosses: `BOSS_PATTERNS` (bullet patterns such as radial, aimed spread, columns, spiral, cross, homing, double ring), `updateBoss`, `killBoss`.
  10. Lifecycle: `loseLife`, `endGame`, `togglePause`.
  11. `loop(now)` driven by `requestAnimationFrame`, with `dt` clamped to 50 ms.

## Game rules to keep consistent

- **Controls**: mouse moves and clicks to fire; arrows or WASD move; Space fires; X or Shift drops a bomb; P or Esc pauses. Touch uses a left drag zone for the joystick, plus FIRE and BOMB buttons. If you change a binding, update the on-screen `#controlsHint` text too.
- **Difficulty** (`DIFFICULTIES`): easy, normal (default), and hard. Each sets spawn timing, enemy speed, enemy shot chance, starting lives and bombs, and a boss HP multiplier.
- **Stages**: each stage ends after `KILLS_PER_STAGE` (18) kills and then brings a boss. Stage N uses `THEMES[(N-1) % 6]` and `BOSSES[(N-1) % 6]`.
- **Power-ups** (`applyPowerUp`): `life` (extra heart, up to max), `bomb` (up to max), `weapon` (raises weapon level 1 to 3, then toggles between `vulcan` and `laser`).
- **Score**: a kill-chain multiplier (`addScore`, `breakChain`).
- **Persistence**: `localStorage` keys `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, and `skyfighter.reducedMotion`. Keep the key names stable, or players lose their saved best score. Current reads and writes are not wrapped in try/catch, so storage that is blocked or throws (some private modes) will break startup. When you touch these lines, wrap them so the game still runs without storage.
- **Accessibility**: respect `prefers-reduced-motion` (the `reducedMotion` flag, which also toggles the `reduced-motion` body class). Announce important state changes through `announce()` so screen readers hear them.

## Conventions

- Keep everything in `index.html` unless the user asks for a split. If you do split it, update this file.
- Plain JavaScript, ES2015+ features only, no external dependencies or CDN links. Do not introduce any.
- Match the existing style: 2-space indentation, single quotes in JS, `const` by default, short `//` section banners such as `// ---------- Input ----------`.
- Put tunable numbers in the config tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`) rather than burying them in logic.
- Frame-rate independence: scale movement and timers by `dt`.
- Keep the game loop free of per-frame allocations where practical. Reuse arrays and objects in the hot path, and respect the `quality` level when adding effects.
- Do not add comments that narrate the code. Comment only non-obvious intent.

## Git and delivery

- Default development branch for automated work: `claude/gifted-tesla-x4rh2a`. Commit and push there. Do not push to other branches without explicit permission.
- Commit messages should be short and imperative in the subject, with a body when the change is not obvious.
- Do not open a pull request unless the user asks for one.
