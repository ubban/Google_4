# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in the browser. The whole game is a single self-contained file, `index.html` (HTML, CSS and JavaScript inline). `README.md` is a placeholder with no setup instructions.

There is no build step, no package manager, no bundler, and no test suite. Do not add one unless the user asks.

## Running the game

- Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`).
- There is nothing to install.

## Verifying changes

- There are no automated tests. Verify changes by loading the game in a browser and playing through the affected behavior.
- For a quick syntax check of the script without a browser, extract the inline script and run it through Node:
  `sed -n '/<script>/,/<\/script>/p' index.html | sed '1d;$d' > game.js && node --check game.js && rm game.js`
  (run it from a scratch directory so the temporary file stays out of the repo).
- Test both input paths when touching controls: keyboard and mouse on desktop, and the touch controls (joystick, FIRE, BOMB) on mobile.

## Code structure (`index.html`)

- **Markup and styles** (roughly lines 1–420): the HUD (`#hud`), boss bar, stage banner, top-bar buttons (mute, reduced motion, pause), touch controls, and the start/pause overlay (`#overlay`). Styles live in a single `<style>` block.
- **Script** (roughly lines 422–1669): one IIFE wrapping all game code, with no globals. Keep new code inside that IIFE.

Main sections of the script, in the order they appear:

1. **DOM references and storage keys**: `STORAGE_*` constants use the `skyfighter.` prefix.
2. **Adaptive quality**: `quality` (0 full, 1 medium, 2 low) is adjusted by `trackPerf()` from the rolling frame time. Particle counts and shadow glow depend on it.
3. **Tuning data**: `DIFFICULTIES`, `KILLS_PER_STAGE` (18), `THEMES` (sky palettes, cycled by stage), `ENEMY_TYPES` (grunt, interceptor, tank, with `minStage` gating), and `BOSSES` (six designs, cycled by stage).
4. **Audio**: a Web Audio synth. `sfx.*` and `beep()` / `noiseBurst()` create sounds on demand. Audio is created lazily in `ensureAudio()`, which must run from a user gesture.
5. **Input**: keyboard (`keys`), mouse (steers toward `mouseTarget`, click or hold to fire), and touch (virtual joystick, FIRE and BOMB buttons).
6. **Game state**: module-level `let` variables (`player`, `bullets`, `enemies`, `enemyBullets`, `powerUps`, `boss`, `score`, `lives`, `bombCount`, `stage`, `chain`, `multiplier`, and others). `resetGame()` reinitializes them.
7. **Simulation**: `update(dt)` advances the game. `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, `applyPowerUp`, `useBomb`, `fireWeapon`, and `updateBoss` live here.
8. **Boss attacks**: `BOSS_PATTERNS` is an array indexed by boss design index, each entry a list of pattern functions (radial, aimed spread, columns, spiral, cross, homing, double ring).
9. **Rendering**: `draw()` renders in this order: background and clouds, player, bullets, enemies, boss, power-ups, particles. `drawPlane` and `drawBossShip` are the shape helpers.
10. **Main loop and lifecycle**: `loop(now)` caps `dt` at 0.05 s and calls `update` then `draw` only while running and not paused. `endGame`, `togglePause`, `loseLife`, and `killBoss` handle state transitions.

## Gameplay and balance facts

- The logical canvas is 480×720. `resize()` scales it to fit the window, with the scale capped at 1.6.
- Difficulty (`easy`, `normal`, `hard`) changes spawn rate, enemy speed, enemy fire chance, starting lives and bombs, and boss HP multiplier. Changing `DIFFICULTIES` changes game balance for everyone.
- Power-ups drop from destroyed enemies: life (6%), bomb (8%), and weapon (20%). Weapon power-ups raise weapon level up to 3, then switch between VULCAN and LASER.
- Boss HP is `(70 + stage × 35)` multiplied by the difficulty and boss `hpMul`.

## Conventions

- **No dependencies.** Use vanilla JavaScript and the Canvas 2D API. Do not add libraries or CDN scripts without explicit approval.
- **Keep it single-file** unless the user asks for a split. Keep the same structure: one IIFE, `const` and `let`, and the existing naming style (camelCase functions, UPPER_CASE tuning tables).
- **Keep the rendering and update separation.** Simulation goes in `update`, drawing goes in `draw`. Do not mutate game state inside drawing code.
- **Respect the quality setting.** Expensive effects (shadow blur, particle counts) should scale with `quality`.
- **Respect reduced motion.** Screen shake, flashes and pulses are gated by `reducedMotion`, which the player can toggle and which defaults to the OS preference.
- **Accessibility.** Use `announce()` (the `#srLive` region) for important state changes that screen-reader users should hear. Keep the start and pause overlay buttons keyboard-reachable.
- **Persistence.** Use `localStorage` only through the existing `skyfighter.*` keys. Wrap new reads and writes so the game still works if storage is unavailable.
- **Mobile.** The page disables scrolling and pinch zoom and uses `touch-action: none`. Keep layouts working at phone width and respect `safe-area-inset`.

## Git workflow

- Develop on the branch assigned for the session (for this session, `claude/gifted-tesla-7f77wd`). Do not push to `main` without explicit permission.
- Do not open pull requests unless the user asks.
