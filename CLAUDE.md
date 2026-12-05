# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small, dependency-free browser game: **Sky Fighter**, a Raiden-style vertical shoot-'em-up. The entire game lives in one file, `index.html` (~1,670 lines: inline `<style>` at roughly lines 10–359, markup at 361–421, and one inline `<script>` at 422–1667). `README.md` contains only the project title.

There is no build step, package manager, test suite, or linter. To run the game, open `index.html` in a browser (or serve the directory with any static server).

## Repository layout

```
index.html   # The whole game: CSS, HTML, and JS
README.md    # Title only
CLAUDE.md    # This file
```

## Code structure of `index.html`

The inline script is a single IIFE-style block (no modules, no globals beyond what is declared in it). Major sections, in source order:

- **DOM refs and constants**: element lookups, `STORAGE_*` localStorage keys, `DIFFICULTIES`, `KILLS_PER_STAGE` (18), `THEMES` (per-stage sky palettes), `ENEMY_TYPES` (`grunt`, `interceptor`, `tank`), `BOSSES` (six designs, cycled by stage).
- **Persistence**: best score, mute, difficulty, and reduced-motion preference, all in `localStorage`.
- **Audio**: lazily created `AudioContext` (`ensureAudio`), with `beep`, `noiseBurst`, and a `sfx` table. Sound is synthesized, with no audio files.
- **HUD and feedback**: hearts, bombs, score/multiplier, weapon label, combo pop, stage banner, screen shake, and hit/bomb flashes.
- **Input**: keyboard (`keys` map), mouse steering and click-to-fire on the canvas, and touch (virtual joystick, FIRE and BOMB buttons).
- **Game state**: `player`, `bullets`, `enemies`, `enemyBullets`, `particles`, `powerUps`, `boss`, plus score/lives/bomb/stage counters.
- **Simulation**: `update(dt)` drives movement, firing, spawning, collisions, and stage progression. `updateBoss(dt)` and the `BOSS_PATTERNS` array drive boss attacks, with helpers such as `fireRadial`, `fireAimedSpread`, `fireCross`, and `fireDoubleRing`.
- **Rendering**: `draw()` and `drawPlane` / `drawBossShip`, all on a single 2D canvas.
- **Main loop**: `loop(now)` runs on `requestAnimationFrame`, with delta-time `dt`.

### Key game rules (keep these in sync with code)

- **Canvas**: logical size `BASE_W × BASE_H` = 480 × 720, scaled to fit the window (max scale 1.6) by `resize()`.
- **Difficulty** (`DIFFICULTIES`): easy / normal / hard differ in spawn rate, enemy speed, enemy fire chance, starting lives, starting bombs, and boss HP multiplier. Default is `normal`.
- **Stages**: a stage ends after `KILLS_PER_STAGE` kills; a boss then spawns about 1.2 s later. Stage N uses `BOSSES[(N-1) % BOSSES.length]` and `THEMES` for its palette.
- **Boss HP**: `70 + stage × 35`, scaled by the difficulty multiplier and the boss's `hpMul`.
- **Power-ups** (`maybeSpawnPowerUp`): per roll, about 6% chance of a life, 8% of a bomb, and 20% of a weapon power-up (the rest drop nothing). Weapon power-ups raise weapon level up to 3, then toggle between `vulcan` and `laser` at level 1.
- **Bombs**: `useBomb()` decrements `bombCount`. Bomb count is capped at `maxBombs` (set by difficulty).
- **Score and chain**: `addScore` applies a multiplier that builds with a kill chain (`chain`, `chainTimer`) and resets via `breakChain()`.

## Conventions

- **Single file**: keep CSS, markup, and JS in `index.html` unless the user asks for a split. Do not introduce a build step, bundler, or framework without being asked.
- **No external dependencies**: the game runs with no network access. Do not add CDN scripts or fonts without asking.
- **Vanilla JS**: use plain ES2017+ features that run in current mainstream browsers, matching the existing style (2-space indent, `const`/`let`, arrow functions, single quotes in JS).
- **Persistence keys**: new `localStorage` keys use the `skyfighter.*` prefix and must be wrapped so that a blocked or unavailable storage does not break the game.
- **Accessibility and motion**: respect the existing reduced-motion toggle (`reducedMotion`) for screen shake, flashes, and pulses. Announce important state changes through `announce()` (the `#srLive` region).
- **Mobile**: keep the touch controls and safe-area handling working. Test layout changes at phone width.
- **Performance**: the loop has a quality tier (`quality` 0/1/2) driven by `trackPerf`. Scale any new particle or effect counts through the same quality logic.

## Working on the game

- To check a change, open `index.html` in a browser and play through at least one stage and one boss on the affected difficulty. For UI changes, check both desktop and a narrow mobile viewport.
- Game-balance numbers (spawn rates, HP, power-up odds, difficulty table) live as constants near the top of the script. Change them there rather than scattering magic numbers.
- Keep the in-page control hint (`#controlsHint`) in sync with any change to controls.

## Git

- Develop on the branch `claude/gifted-tesla-hvjno8`. Do not push to other branches without explicit permission.
- Do not open a pull request unless the user explicitly asks for one.
