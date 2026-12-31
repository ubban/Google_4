# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small static web project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-'em-up written as a single-page HTML5 canvas game.

- `index.html` — the entire game: markup, CSS (`<style>`, ~lines 10–361), canvas/HUD/overlay markup (~lines 362–421), and one IIFE-wrapped `<script>` (~lines 422 onward) containing all game logic.
- `README.md` — placeholder. Keep it short if you change it.

There is no build step, no package manager, no bundler, no test suite, and no linter configured. Open `index.html` in a browser (or serve the directory with any static server) to run it.

## Repository layout

```
.
├── index.html   # The whole game (HTML + CSS + JS in one file)
├── README.md    # Placeholder
└── CLAUDE.md    # This file
```

Do not introduce a build system, framework, or external dependencies unless the user asks for one. The single-file, zero-dependency design is intentional.

## Architecture of `index.html`

All game code lives inside one `(function () { 'use strict'; ... })()` IIFE. Nothing is exposed on `window`.

Major sections, in the order they appear in the script:

1. **DOM references** — `const xEl = document.getElementById(...)` for every HUD, overlay, and touch element. IDs in the markup are load-bearing; renaming one requires updating the matching lookup.
2. **Constants** — `STORAGE_*` keys (`skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`), `DIFFICULTIES` (easy / normal / hard tuning: spawn rates, enemy speed, shot chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE` (18), `THEMES` (six background palettes that rotate per stage), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six bosses, cycled by stage), `BOSS_PATTERNS` (bullet-pattern functions).
3. **Persistence** — best score, mute, difficulty, and reduced-motion preference are read from and written to `localStorage`. Reduced motion defaults to the `prefers-reduced-motion` media query until the user toggles it.
4. **Audio** — Web Audio API synth only (`ensureAudio`, `beep`, `noiseBurst`). No audio files. Audio is created lazily on first user gesture (`ensureAudio()`), which browsers require.
5. **HUD helpers** — hearts, bombs, combo pops, stage banners, screen shake, hit/bomb flashes, screen-reader announcements via the `#srLive` region.
6. **Layout** — `resize()` scales a fixed logical playfield (`BASE_W = 480`, `BASE_H = 720`) to the viewport. Game coordinates are always in the logical space; convert pointer input with `canvasPointFromEvent`.
7. **Input** — keyboard (`keys[e.code]`, global `keydown`/`keyup`), mouse (steer + click to fire), and touch (virtual joystick in `#moveZone`, `FIRE` and `BOMB` buttons).
8. **Game state and simulation** — `resetGame()`, `update(dt)`, `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, `fireWeapon`, `useBomb`, `applyPowerUp`, `addScore` / `breakChain` (kill-chain multiplier), `loseLife`, `endGame`, `togglePause`.
9. **Rendering** — `draw()` plus `drawPlane`, `drawBossShip`, `drawClouds` (parallax layers). Drawing is purely canvas 2D.
10. **Main loop** — `loop(now)` clamps `dt` to 0.05 s, calls `trackPerf`, then `update` and `draw` only while `running && !paused`. Started once via `requestAnimationFrame(loop)`.

### Game rules worth knowing

- Weapons: Vulcan and Laser, each with three power levels, upgraded by power-ups.
- Bombs: limited per run (by difficulty); `useBomb()` clears enemy bullets and enemies on screen and deals 24 damage to a boss.
- Stages: after `KILLS_PER_STAGE` (18) kills, a boss spawns; defeating it (`killBoss`) advances `stage`, which changes the theme and boss.
- Score: base points from `ENEMY_TYPES[...].score` and boss kills, multiplied by the kill-chain multiplier, which resets on `breakChain`.
- Lives: hit-based; the vignette pulses at low health.

### Controls (as documented in `#controlsHint`)

- Mouse: move to steer, click to fire.
- Keyboard: Arrows / WASD move, Space fires, X or Shift bombs, P or Esc pauses.
- Touch: drag left side to fly, tap FIRE, tap BOMB.

If you change a control, update both the code and the `#controlsHint` text.

## Conventions

- **Single file.** Keep HTML, CSS, and JS in `index.html` unless the user asks for a split.
- **Vanilla JS, ES2017+ style.** Use `const`/`let`, arrow functions, and template literals as the file already does. No transpilation.
- **Naming.** Functions are `camelCase` verbs (`spawnEnemy`, `drawPlane`). Tuning values live in `UPPER_SNAKE_CASE` constants or in the `DIFFICULTIES` / `ENEMY_TYPES` / `BOSSES` tables rather than being hard-coded inline. Prefer adding a table entry over adding a new branch.
- **Storage keys** are namespaced with `skyfighter.`. Keep that prefix for any new key.
- **Accessibility.** Respect `reducedMotion` for shake, flash, and pulse effects. Announce important state changes through `announce()` so screen readers hear them. Keep buttons labelled (`title` / visible text).
- **Mobile.** Touch handlers call `preventDefault` with `{ passive: false }`. Keep touch targets usable on small screens when changing the layout.
- **Comments.** Only where the intent is not obvious from the code.

## Working on this repo

- **Verify in a browser.** There are no automated tests. After any gameplay or rendering change, load `index.html` in a browser and play a few seconds on each difficulty. Check the console for errors. For layout changes, check both desktop and a narrow mobile viewport.
- **Keep changes small and local.** Because everything shares one IIFE scope, avoid renaming shared state (`running`, `paused`, `score`, `keys`, etc.) without checking every use. `grep` the file first.
- **Don't break persistence.** Changing a `STORAGE_*` key or the stored value format loses players' saved best score and settings. Only do this with the user's approval, and handle missing or malformed values gracefully.
- **Git.** Develop on the branch the session names (currently `claude/gifted-tesla-5nbd2i`). Don't open a pull request unless asked.

## Out of scope / don't add without asking

- Build tooling, npm dependencies, frameworks, or a bundler.
- External assets (images, audio files, fonts from CDNs). The game is self-contained.
- Analytics, network calls, or any data leaving the browser.
