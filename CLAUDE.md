# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this project is

**Sky Fighter** is a Raiden-style vertical shoot-'em-up that runs in the browser as a single-page HTML5 canvas app.

- The entire game lives in `index.html` (~1,670 lines): inline `<style>`, markup, and one IIFE `<script>` with all game logic.
- `README.md` is a one-line stub. It has no build, install, or test instructions.
- There is no package manager, bundler, framework, or test suite. Do not add one unless asked.
- There are no external assets. Graphics are drawn with the canvas API and sound is synthesized with WebAudio.

## Running it

Open `index.html` directly in a browser, or serve the directory with any static server. Nothing needs to be installed.

## Code layout inside `index.html`

The script is wrapped in an IIFE. Roughly in file order:

| Area | What it covers |
| --- | --- |
| Storage keys (`STORAGE_*`) | `localStorage` keys: `skyfighter.bestScore`, `.muted`, `.difficulty`, `.reducedMotion` |
| Adaptive performance (`trackPerf`) | Averages the last 45 frame times and steps `quality` between 0 (full), 1 (medium), and 2 (low). Targets ~40 fps down and ~56 fps up. |
| Config tables | `DIFFICULTIES`, `KILLS_PER_STAGE` (18), `THEMES` (sky palettes per stage), `ENEMY_TYPES`, `BOSSES` |
| Audio (`ensureAudio`, `beep`, `noiseBurst`, `sfx`) | WebAudio synth. Audio starts only after a user gesture. Mute is persisted. |
| HUD helpers | `renderHearts`, `renderBombs`, `flashHit`, `flashBomb`, combo pop, stage banner, `screenShake` |
| Canvas sizing (`resize`) | Base logical size is 480×720, scaled to fit the viewport |
| Input | Keyboard, touch joystick, fire and bomb buttons, and mouse on the canvas |
| Game state (`resetGame`) | Module-level `let` variables: `player`, `bullets`, `enemies`, `enemyBullets`, `particles`, `powerUps`, `boss`, plus score, lives, bombs, stage, kills, chain, and multiplier |
| Drawing (`drawPlane`, `drawBossShip`, `draw`) | All rendering |
| Spawning and combat | `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, `fireWeapon`, `useBomb`, `addScore`, `breakChain` |
| Boss patterns (`BOSS_PATTERNS`, `updateBoss`, `killBoss`) | Bullet patterns: radial, aimed spread, columns, spiral, cross, homing, double ring |
| Flow (`loseLife`, `endGame`, `togglePause`) | Life loss, game over, pause |
| Main loop (`loop`) | `requestAnimationFrame` loop. `dt` is clamped to 50 ms. |

## Gameplay rules to keep consistent

- **Difficulty** (`DIFFICULTIES`) sets starting lives, bombs, spawn rate, enemy speed, enemy shoot chance, and boss HP multiplier. The three levels are `easy`, `normal`, and `hard`.
- **Weapons**: `vulcan` (spread shots) and `laser` (piercing). Each has three power levels that come from weapon power-ups.
- **Bombs** clear enemy bullets and damage bosses. The count is limited per difficulty.
- **Stages**: after 18 kills the boss warns and spawns. Killing the boss advances the stage and changes the theme (`THEMES` cycles by stage). `BOSSES` cycles the same way.
- **Enemy types**: `grunt` (stage 1+), `interceptor` (stage 1+, weaves), `tank` (stage 2+, 4 HP).
- **Power-ups**: `life`, `bomb`, `weapon`. They drop from destroyed enemies.
- **Score** is multiplied by a kill-chain multiplier. Taking damage breaks the chain.
- **Damage**: a hit costs one life and gives 1.5 s of invulnerability.
- **Best score** is saved to `localStorage` at game over.

## Conventions

- Keep the single-file structure. Put new CSS, markup, and JS in `index.html` unless the user asks for a split.
- Use plain ES2017+ JavaScript with no build step. Do not add modules or dependencies.
- Keep the mobile layout working. The page uses `touch-action: none`, a viewport meta with `user-scalable=no`, and touch controls that appear on touch devices.
- Respect the `reducedMotion` setting when adding screen shake, flashes, or other motion effects.
- Store new persistent settings under the `skyfighter.*` prefix and read them with the existing `localStorage.getItem` pattern.
- Keep the look consistent with the existing palette: dark navy UI, gold `#ffd54f` values, and the HUD pill style.

## Verifying changes

There is no automated test suite. For gameplay changes, open the page in a browser and check:

- Firing, collisions, and weapon pickups
- Boss spawn, attack patterns, and death followed by stage advance
- Pause, mute, difficulty change, and best-score persistence across reloads
- No console errors

A headless Playwright run is a practical way to script these checks. Pass `--no-sandbox` if Chromium needs it.

## Git

- Development happens on the branch named in the session instructions. Do not push to other branches without permission.
- Commit messages should describe the gameplay or UI change in plain terms.
