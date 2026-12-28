# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

`Google_4` is a small, single-page HTML5 canvas game called **Sky Fighter**, a Raiden-style vertical shoot-'em-up. The whole game lives in one file:

- `index.html` (~1,670 lines): inline `<style>` (lines ~10–360), HTML markup for the HUD, touch controls and overlay (lines ~361–420), and one inline `<script>` IIFE (lines ~422–1668) containing all game logic, rendering, audio and input.
- `README.md`: a two-line title stub. Nothing else is tracked.

There is no build step, no package manager, no bundler, no framework, and no test suite in the repo. Do not introduce one without being asked.

## Running and verifying

- Open `index.html` directly in a browser, or serve the directory with any static server.
- Verification so far has been manual or headless-browser based (Playwright, run outside the repo). When changing gameplay, exercise the affected path in a real browser and check the console for errors. Previous commits were checked this way across all three difficulties, with mute, reduced-motion and pause toggled.

## Code layout (inside the `<script>` IIFE)

Roughly in order of appearance:

1. **DOM refs and storage keys.** `STORAGE_BEST`, `STORAGE_MUTE`, `STORAGE_DIFF`, `STORAGE_REDUCED` are the `localStorage` keys, all prefixed `skyfighter.`.
2. **Adaptive performance.** `trackPerf(dt)` keeps a 45-frame rolling window and steps `quality` between 0 (full), 1 (medium) and 2 (low). Lower quality trims particle counts and disables `shadowBlur` glow.
3. **Tuning tables.**
   - `DIFFICULTIES`: easy / normal / hard, controlling spawn rate, enemy speed, enemy fire chance, starting lives and bombs, and a boss HP multiplier.
   - `KILLS_PER_STAGE = 18`.
   - `THEMES`: six stage backdrops, cycled by stage (sky gradient, cloud and sun tints).
   - `ENEMY_TYPES`: `grunt`, `interceptor` (weaves), `tank` (4 HP, unlocks at stage 2).
   - `BOSSES`: six designs (VANGUARD, BEHEMOTH, SPECTER, DREADNOUGHT, WRAITH, TITAN), cycled by stage, each with an `hpMul`.
4. **Audio.** A lazily created `AudioContext` (`ensureAudio()`), a master gain into a compressor, and helper synth functions `beep()` and `noiseBurst()`. `panFor(x)` gives stereo panning from on-screen x. Sounds are exposed via the `sfx` object. The `muted` flag is persisted.
5. **Input.** Keyboard (`keys[e.code]`), a touch joystick on the left half and FIRE/BOMB buttons, and mouse steering (`mouseActive`). Mouse movement is capped at 1.7× normal speed. Keyboard and touch take priority when active.
6. **Game state and reset.** `resetGame()` initialises `player`, `bullets`, `enemies`, `enemyBullets`, `particles`, `powerUps` and `boss`.
7. **Drawing helpers.** `drawPlane`, `drawBossShip`, `drawClouds`.
8. **Spawning.** `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp` (types: `life`, `bomb`, `weapon`), `spawnExplosion`.
9. **Scoring.** `addScore(base)` applies the kill-chain multiplier. `breakChain()` resets it.
10. **Weapons and bombs.** `fireWeapon()` implements Vulcan and Laser with 3 power levels. `useBomb()` clears the screen and damages bosses. `applyPowerUp(type)` handles pickups.
11. **Update loop.** `update(dt)` runs collisions, enemy movement and lifetime, power-up pickup, and stage progression.
12. **Boss.** `BOSS_PATTERNS[designIndex]` is an array of attack functions (radial, aimed spread, columns, homing, spiral, cross, double ring, and so on). `updateBoss(dt)` cycles through them, with a telegraph flash before each attack. `killBoss()` advances the stage.
13. **Lifecycle.** `loseLife()`, `endGame()` (updates best score and shows the overlay), `togglePause()`.
14. **Render.** `draw()` handles the parallax clouds, sun, sprites and HUD-adjacent effects, and applies `screenShake` offsets.
15. **Main loop.** `loop(now)` clamps `dt` to 50 ms, calls `trackPerf`, then `update` and `draw` while running and not paused. It is started with `requestAnimationFrame(loop)`.

Keep new code inside the same IIFE and follow the existing naming and style: `const` for tables, `camelCase` functions, and UPPER_SNAKE for storage keys and tuning constants.

## Conventions and constraints

- **Single file.** Keep HTML, CSS and JS in `index.html` unless the user asks for a split. The Git history currently contains only this file.
- **No external dependencies.** Do not add CDN scripts, fonts or assets without asking. Audio is synthesised with Web Audio, not loaded from files.
- **Accessibility is a feature.** Preserve:
  - the reduced-motion toggle, which dampens `screenShake` and disables flash and pulse animations. It defaults to `prefers-reduced-motion`;
  - the `#srLive` `aria-live` region, used through `announce(text)` for life loss, boss defeat and game over;
  - keyboard controls and the on-screen touch controls.
- **Persistence.** Only the four `skyfighter.*` `localStorage` keys are used. Changing a key name, or the value format, will break existing players' saved settings and best score. Do so only deliberately and with a migration.
- **Performance.** Respect `quality`. New particle-heavy or glow effects should scale with it, using the existing pattern (`quality === 0` for full effects, reduced counts otherwise).
- **Z-order.** The top bar (`#topBar`) must stay above the start overlay so mute, motion and pause remain clickable before a run starts.
- **Mobile.** `touch-action: none` is set on the body. Keep touch handlers `passive: false` where they call `preventDefault()`.

## Git

- Development branch: `claude/gifted-tesla-6qqq4g`. Push only there unless told otherwise.
- Do not open pull requests unless explicitly asked.
- Commit messages in this repo use a short imperative subject and a descriptive body. Prior commits are written as feature summaries.
