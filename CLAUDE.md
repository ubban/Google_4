# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small, single-page HTML5 canvas game called **Sky Fighter**, a Raiden-style vertical shoot-'em-up. The entire game lives in one file, `index.html` (inline CSS and JavaScript, no external dependencies). `README.md` is a stub.

## Repository layout

- `index.html` — the whole game: `<style>` (HUD, overlay card, touch controls, vignette/flash effects), the DOM (`#container`, `#hud`, `#bossBarWrap`, `#topBar`, `#touchControls`, `#overlay`), and one `<script>` IIFE containing all game logic.
- `README.md` — placeholder; update it if user-facing docs are added.

There is no `package.json`, bundler, test suite, linter, or CI configuration. Do not invent build or test commands. To check a change, open `index.html` in a browser (or serve the directory with any static server) and play it.

## Architecture of `index.html`

The script is wrapped in `(function () { 'use strict'; ... })()`, so nothing leaks to `window`. Major sections, in file order:

1. **DOM refs** — `getElementById` lookups for every element the script touches.
2. **Persistence keys** — `STORAGE_BEST`, `STORAGE_MUTE`, `STORAGE_DIFF`, `STORAGE_REDUCED`, all under the `skyfighter.*` namespace in `localStorage`.
3. **Adaptive performance** — `trackPerf(dt)` samples the last 45 frame times and steps `quality` (0 full, 1 medium, 2 low).
4. **Tuning tables** — `DIFFICULTIES` (spawn rates, enemy speed and fire chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE` (18), `THEMES` (sky gradients per stage, cycled), `ENEMY_TYPES` (`grunt`, `interceptor`, `tank`), `BOSSES` (six bosses, cycled, each with `hpMul`), and `BOSS_PATTERNS` (attack patterns, defined later in the script).
5. **Audio** — `ensureAudio()` lazily creates the `AudioContext` (browsers require a user gesture first); `beep()` and `noiseBurst()` synthesize all sound effects. There are no audio files.
6. **HUD and feedback** — `renderHearts`, `renderBombs`, `flashHit`, `flashBomb`, `showComboPop`, `showStageBanner`, `screenShake`, and `announce()` for screen-reader text via `#srLive`.
7. **Input** — keyboard (`keys` map, `keydown`/`keyup` on `window`), mouse (steer and click-to-fire on the canvas), and touch (virtual joystick on `#moveZone`, plus `#fireBtn` and `#bombBtn`).
8. **Game state** — `resetGame()` initializes the run. Entity arrays hold the player, enemies, bullets, power-ups, explosions, and bosses.
9. **Rendering** — `drawPlane`, `drawBossShip`, and the background, cloud, and sun layers. Drawing respects `quality` and `reducedMotion`.
10. **Update loop** — `update(dt)` advances the simulation. Related helpers: `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, `rectsOverlap`, `spawnExplosion`, `addScore`, `breakChain`, `useBomb`, `fireWeapon`, `applyPowerUp`, and the bullet-pattern helpers `fireRadial` and `fireAimedSpread`.
11. **Main loop and state transitions** — the `requestAnimationFrame` loop, plus start, pause (`P`/`Esc`/`#pauseBtn`), game over, and new-best handling via `#overlay`.

Game concepts to keep consistent when editing:

- **Weapons** — Vulcan and Laser, each with three power levels. A `weapon` power-up raises `player.level` from 1 to 3; at level 3 it switches to the other weapon and resets the level to 1 (see `applyPowerUp`).
- **Bombs** — limited per run (set by difficulty). They clear the screen and damage bosses.
- **Kill chain** — consecutive kills raise the score multiplier (`#mult`). The chain resets via `breakChain()` when `chainTimer` runs out and when the player loses a life (`loseLife()`).
- **Stages** — every `KILLS_PER_STAGE` kills, the stage advances and the boss fight begins. Stage number selects the theme and boss.
- **Power-ups** — weapon level, bomb, and extra life, applied in `applyPowerUp`.

## Conventions

- **Single file.** Keep CSS and JS inline in `index.html` unless the user asks for a split. Do not add a build step or external dependencies without asking.
- **Style.** Match the existing code: 2-space indent, single quotes in JS, `const` by default, `let` for mutable state, arrow functions for callbacks, and section comments in the `// ---------- Name ----------` form.
- **Tuning lives in the tables.** Prefer changing values in `DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, and `THEMES` over hard-coding numbers in logic.
- **Storage keys.** New persisted settings use the `skyfighter.` prefix and are read with a default, as the existing keys are.
- **Accessibility.** Respect `reducedMotion` for shake, flash, and pulse effects. Announce important state changes through `announce()`. Keep the `aria-*` and `title` attributes on buttons.
- **Performance.** The game runs at a fixed logical size (`BASE_W` 480 × `BASE_H` 720) scaled by `resize()`. Avoid per-frame allocations in hot paths, and respect `quality` when adding visual effects.
- **Mobile.** Keep touch handling passive-aware (`{ passive: false }` where `preventDefault` is called). Preserve `touch-action: none` on the game surface.

## Working in this repo

- Branch for development: `claude/gifted-tesla-ykqgkm`. Do not push to other branches without explicit permission.
- Commit messages should be short and imperative, in the style of the existing history (for example, "Add Sky Fighter: ...").
- Because the game has no automated tests, verify gameplay changes manually in a browser. Check at least: start, fire, bomb, stage transition, boss fight, game over, and best-score persistence. Also check touch controls when changing input code.
- Do not commit local-only files. Avoid adding `node_modules`, build output, or editor folders.
