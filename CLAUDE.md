# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo is **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in the browser on a single `<canvas>`.

- `index.html`: the entire game. HTML, CSS, and JavaScript live in one file (~1,670 lines).
- `README.md`: a placeholder; it has no setup or usage instructions.

There is no build step, no package manager, no bundler, no framework, and no test suite. Open `index.html` directly in a browser, or serve the directory with any static server.

## Layout of `index.html`

1. **`<head>`**: meta tags, an inline SVG favicon, and an inline `<style>` block. Styling covers the HUD, overlay card, touch controls, boss bar, and the `reduced-motion` body class.
2. **`<body>` markup**: `#container` holds the canvas (`#gameCanvas`), the HUD (`#hud`), boss bar (`#bossBarWrap`), combo/stage banners, the top bar buttons (mute, reduced motion, pause), touch controls (`#touchControls`), and the start/pause/game-over overlay (`#overlay`).
3. **One IIFE `<script>`** (`'use strict'`) containing all logic. Sections, roughly in file order:
   - DOM references and `STORAGE_*` localStorage keys.
   - UI helpers: `announce` (screen-reader live region), `trackPerf` (adaptive `quality` level 0–2), HUD rendering (`renderHearts`, `renderBombs`), and feedback effects (`flashHit`, `flashBomb`, `showComboPop`, `showStageBanner`, `screenShake`).
   - Data tables: `DIFFICULTIES`, `THEMES` (six stage backdrops), `ENEMY_TYPES`, `BOSSES` (six bosses), `KILLS_PER_STAGE`.
   - Audio: `ensureAudio`, `beep`, `noiseBurst`, and the `sfx` object. Audio is synthesized with WebAudio; there are no audio files.
   - Input: keyboard handlers, a virtual joystick for touch (`joystickStart/Move/End`), and mouse/canvas handlers.
   - Game state: `resetGame`, `update(dt)`, `draw()`, and the `loop(now)` requestAnimationFrame loop.
   - Spawning and combat: `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, `fireWeapon`, `useBomb`, `addScore`/`breakChain`.
   - Boss patterns: `BOSS_PATTERNS` and its firing helpers (`fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`, `fireCross`, `fireHomingSeeded`, `fireDoubleRing`), driven by `updateBoss`.
   - Flow: `loseLife`, `killBoss`, `endGame`, `togglePause`.
   - Rendering: `drawPlane`, `drawBossShip`, `drawClouds`, `draw()`.

Everything is wrapped in the IIFE, so nothing is global. Add new code inside it.

## Gameplay reference

These values are taken from the code. Keep this section in sync when you change them.

**Controls**
- Desktop: mouse moves and steers, click fires. Arrow keys or WASD move. Space fires. X or Shift triggers a bomb. P or Escape pauses.
- Touch: drag in the left zone for the joystick, tap FIRE, tap BOMB.

**Difficulty** (`DIFFICULTIES`): Easy, Normal (default), and Hard. Each sets spawn rate, enemy speed, enemy shot chance, starting lives, starting bombs, and a boss HP multiplier. Selection is saved to localStorage.

**Weapons**: `player.weapon` is `vulcan` or `laser`. Vulcan spread depends on `player.level` (1 = straight, 2 = two shots, 3 = three shots). The laser fires every 0.1s versus 0.15s for vulcan. A `weapon` power-up toggles between the two.

**Power-ups** (`maybeSpawnPowerUp`, drop chance per destroyed enemy): life 6%, bomb 8%, weapon 20%.

**Enemies**: `grunt` (1 HP), `interceptor` (1 HP, weaves), and `tank` (4 HP, appears from stage 2).

**Bosses**: six in rotation (`BOSSES`), each with its own attack pattern set in `BOSS_PATTERNS`. A stage ends after `KILLS_PER_STAGE` (18) kills and triggers the next boss. Stage backdrops cycle through `THEMES`.

**Persistence (localStorage keys)**
- `skyfighter.bestScore`
- `skyfighter.muted`
- `skyfighter.difficulty`
- `skyfighter.reducedMotion`

If `prefers-reduced-motion` is set and no saved preference exists, reduced motion starts on. Reduced motion disables screen shake, flashes, and pulses.

## Working conventions

- **Keep it one file.** Do not split `index.html` into modules or add a build step unless the user asks for one. The no-build design is intentional.
- **Keep the IIFE.** Do not leak variables to `window`. The only global interaction is through DOM elements and `localStorage`.
- **No external dependencies.** Do not add CDN scripts, fonts, or npm packages without asking. Audio stays synthesized.
- **Performance matters.** The loop caps `dt` at 0.05s and adapts visual quality. When you add per-frame work, keep it cheap, and avoid allocating in hot paths such as `update` and `draw`.
- **Respect the accessibility hooks.** Announce important state changes through `announce()`, and gate motion effects on `reducedMotion`.
- **Touch and desktop must both work.** Any new control needs a keyboard or mouse path and a touch path.
- **Keep `index.html` valid.** Check that the `<script>` block parses after edits, for example with `node --check` on the extracted script, since there is no linter configured.

## Testing and verification

There is no automated test suite. To verify a change:

1. Open `index.html` in a browser (or serve the directory statically).
2. Play through start, a stage transition, a boss fight, pause/resume, and game over.
3. Confirm that the best score, mute, difficulty, and reduced-motion settings persist across reloads.
4. For touch changes, check the layout in a mobile-sized viewport.

Headless browser checks are possible with Playwright (Chromium is preinstalled in the cloud environment).

## Git

- Development branch for this work: `claude/gifted-tesla-tkg3xi`.
- Commit messages are short imperative subject lines. Describe what changed in the game.
- Do not open pull requests unless the user asks for one.
