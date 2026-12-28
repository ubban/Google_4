# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small static web project containing one game: **Sky Fighter**, a Raiden-style vertical shoot-'em-up rendered on an HTML5 `<canvas>`.

- `index.html` — the entire game: markup, CSS, and JavaScript in a single self-contained file (~58 KB). There is no build step, no bundler, no package manager, and no external dependencies.
- `README.md` — minimal project title only.
- No tests, linters, or CI configuration exist yet.

## Running and testing

- Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`).
- There is no automated test suite. Verify changes by playing the game in a browser, including on a narrow/touch viewport when touching input or layout code.

## Code layout inside `index.html`

- **`<style>`** (around lines 10–420): dark theme, HUD pills, touch controls, overlay card, and keyframe animations. The HUD uses `#hud .stat` pills; the overlay uses `#overlay` / `#overlayCard`.
- **`<body>`** (starts at line 361, ends before the script): `#container` holds the `#gameCanvas`, the HUD, boss bar, combo/stage banners, top bar buttons (`#muteBtn`, `#motionBtn`, `#pauseBtn`), touch controls (`#touchControls`), and the start/pause overlay (`#overlay`).
- **`<script>`** (IIFE starting near line 422): all game logic. Major sections, in order:
  - DOM references and `STORAGE_*` keys (`skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`).
  - Tuning tables: `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES`, `BOSSES`.
  - Audio: lazily created `AudioContext` (`ensureAudio`), with `beep`, `noiseBurst`, and the `sfx` table.
  - HUD and feedback helpers: `renderHearts`, `renderBombs`, `flashHit`, `flashBomb`, `showComboPop`, `showStageBanner`, `screenShake`.
  - Layout: `resize()` scales a fixed `BASE_W × BASE_H` (480 × 720) canvas to the viewport, capped at 1.6×.
  - Input: keyboard (`keys` map keyed by `e.code`), mouse, touch joystick, and fire/bomb buttons.
  - Entities and drawing: `drawPlane`, `drawBossShip`, `spawnEnemy`, `spawnBoss`, `spawnExplosion`.
  - Weapons and bombs: `fireWeapon`, `useBomb`.
  - Game loop: `update(dt)` for simulation, `draw()` for rendering, `loop(now)` as the `requestAnimationFrame` driver.
  - Boss patterns: `fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`, `fireCross`, `fireHomingSeeded`, `fireDoubleRing`, driven by `updateBoss`.
  - Lifecycle: `resetGame`, `endGame`, `togglePause`.

## Game rules (as implemented)

- **Lives, bombs, and difficulty** come from `DIFFICULTIES` (`easy`, `normal`, `hard`). Each sets spawn rate, enemy speed, enemy fire chance, starting lives and bombs, and boss HP multiplier.
- **Stages:** each stage requires `KILLS_PER_STAGE` (18) kills, then a boss spawns about 1.2 s later. Stages cycle through `THEMES` (`(stage - 1) % THEMES.length`) for the background palette and stage name announcements.
- **Enemies:** `grunt` (1 HP), `interceptor` (fast, weaving, 1 HP), `tank` (4 HP, appears from stage 2).
- **Bosses:** cycle through `BOSSES`, each with its own HP multiplier, colors, and bullet pattern set. The boss name is shown in `#bossName` and on the HUD boss bar.
- **Weapons:** Vulcan / Laser, with three power levels collected from power-ups.
- **Scoring:** kill-chain multiplier shown in `#mult`.
- **Persistence:** best score is stored in `localStorage`; a new best is announced on the game-over overlay.
- **Controls:**
  - Desktop: mouse to steer and click to fire; arrows/WASD to move; Space to fire; X or Shift for bomb; P or Esc to pause.
  - Touch: drag in the left zone for the virtual joystick; tap FIRE and BOMB.

## Conventions

- Keep the game in one file unless there is a clear reason to split it. Do not introduce a build step or external dependencies without asking.
- Tuning values belong in the constant tables at the top of the script (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`), not scattered through logic.
- Respect the reduced-motion setting: effects that shake the screen, flash, or pulse must check `reducedMotion`.
- Preserve accessibility hooks: keep `aria-live` announcements (`announce()` → `#srLive`) working when changing game state messages.
- Keep the mobile layout working: the `touch-action: none` and `user-select: none` rules on `html, body` are intentional.
- Storage keys use the `skyfighter.` prefix; keep it when adding new persisted settings.

## Git

- Development branch for this session: `claude/gifted-tesla-dmjl45`. Do not push to other branches without explicit permission.
- Commit messages should be concise and describe the player-facing or code-level change.
