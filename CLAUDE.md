# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small, dependency-free browser game: **Sky Fighter**, a Raiden-style vertical shoot-'em-up. The entire game (HTML, CSS, and JavaScript) lives in a single file, `index.html` (~1,670 lines). `README.md` is a placeholder.

There is no build step, package manager, test suite, or linter. Open `index.html` in a browser to play.

## Repository layout

- `index.html` — the whole game:
  - `<style>` (lines ~10–361): HUD, overlay, touch controls, vignette/flash effects, reduced-motion styles.
  - Markup (lines ~362–421): canvas, HUD, boss bar, top bar (mute / reduced-motion / pause buttons), touch controls, start/pause overlay with difficulty buttons.
  - `<script>` (lines ~422–1668): one IIFE containing all game logic.
- `README.md` — placeholder.
- `CLAUDE.md` — this file.

## Architecture (inside the `<script>` IIFE)

Key sections, in file order:

- **DOM refs and storage keys** — `STORAGE_BEST`, `STORAGE_MUTE`, `STORAGE_DIFF`, `STORAGE_REDUCED` are `localStorage` keys under the `skyfighter.*` prefix.
- **Adaptive performance** — `trackPerf` samples frame times and steps a `quality` level (0 full, 1 medium, 2 low) to shed effects on slow devices.
- **Config tables** — `DIFFICULTIES` (spawn rates, enemy speed, shot chance, lives, bombs, boss HP multiplier), `THEMES` (per-stage sky palettes, cycled per stage), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six bosses, cycled by stage), `BOSS_PATTERNS` (bullet patterns).
- **Audio** — `ensureAudio`, `beep`, `noiseBurst`, and an `sfx` object. Audio is created lazily on the first user gesture, and `muted` is persisted.
- **Input** — keyboard (`keydown`/`keyup` into a `keys` map keyed by `e.code`), mouse steering and click-to-fire on the canvas, and touch joystick plus FIRE/BOMB buttons. Touch controls are shown only when `isTouchDevice` is true.
- **Game state and loop** — `resetGame`, `update(dt)` (movement, firing, spawning, collisions, scoring), `draw()`, and `loop(now)`, which runs on `requestAnimationFrame` with `dt` clamped to 50 ms. `update` and `draw` run only when `running && !paused`.
- **Progression** — `KILLS_PER_STAGE` (18) kills advance the stage; every stage cycles theme and boss. Boss fights use `spawnBoss`, `updateBoss`, and `killBoss`.
- **Player systems** — `applyPowerUp` (life, bomb, weapon), `fireWeapon` (vulcan and laser, each with levels 1–3), `useBomb`, `loseLife`, `endGame`, and combo/chain scoring (`addScore`, `breakChain`).
- **Rendering** — canvas drawing (`drawPlane`, `drawBossShip`, `drawClouds`) with a DOM HUD (`renderHearts`, `renderBombs`), plus screen shake and flash effects.

## Controls (as implemented)

- Mouse: move to steer, click to fire.
- Arrows / WASD: move. Space: fire. X or Shift: bomb. P or Esc: pause.
- Touch: drag left zone to fly; FIRE and BOMB buttons on the right.
- Difficulty (Easy / Normal / Hard) is selected on the start overlay and persisted.

## Conventions

- Keep the game in one file unless the user asks for a split. Don't add a build system, bundler, or framework without asking.
- Keep everything inside the existing IIFE. Don't add globals.
- Match the existing style: 2-space indentation, single quotes in JS, `const`/`let`, arrow functions for callbacks, and short section comments with `// ---------- Name ----------` banners.
- Persist user settings only through the existing `skyfighter.*` localStorage keys, and wrap storage access so the game still works when storage is unavailable.
- Respect `reducedMotion`: any new screen shake, flash, or pulse effect should check it.
- Keep touch support working when adding new controls or UI. Controls must remain usable at phone widths with `touch-action: none`.
- Keep the game's fixed logical resolution (`BASE_W = 480`, `BASE_H = 720`) in mind when adding entities or positioning HUD elements. `resize()` scales the canvas to fit.

## Verifying changes

There are no automated tests. To verify a change:

1. Open `index.html` directly in a browser, or serve the directory with any static server (e.g., `python3 -m http.server`).
2. Check the console for errors while playing through at least one stage transition and one boss fight.
3. Exercise the changed path on desktop (keyboard and mouse) and, if touch-related, in a mobile-sized viewport.
4. For visual or gameplay changes, a headless Chromium screenshot or short play session is a reasonable check.

## Git

- Development happens on the branch named in the session instructions (currently `claude/gifted-tesla-vsh9dy`). Don't push to other branches without explicit permission.
- Don't open a pull request unless the user asks.
