# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this is

**Sky Fighter** is a Raiden-style vertical shoot-'em-up that runs as a single self-contained HTML5 canvas page.

- `index.html` — the entire game: markup, CSS, and one inline `<script>` IIFE. No build step, no dependencies, no framework.
- `README.md` — a stub title only.

There is no package manager, test suite, linter, or bundler. To verify a change, open `index.html` in a browser (or run any static server) and play it.

## Repository and branches

- Remote: `origin` → `github.com/ubban/Google_4`.
- Development branch for this work: `claude/gifted-tesla-svhpvy`. Do not push to other branches without explicit permission.

## Layout of `index.html`

Roughly in order:

1. **`<head>`** — meta tags, inline SVG favicon, and a `<style>` block (dark color scheme, HUD pills, overlay card, touch controls, boss health bar, vignette/flash, reduced-motion rules).
2. **`<body>`** — the canvas (`#gameCanvas`), HUD elements (`#score`, `#best`, `#mult`, `#weaponName`, `#weaponLvl`, `#hearts`, `#bombs`, `#bossBarWrap`), the overlay (`#overlay`, `#startBtn`, stats row), touch controls (`#moveZone`, `#fireBtn`, `#bombBtn`), and an ARIA live region (`#srLive`).
3. **Inline script** — a single `(function () { 'use strict'; ... })();`. Sections, in source order:
   - DOM lookups and constants: storage keys, `DIFFICULTIES`, `THEMES`, `ENEMY_TYPES`, `BOSSES`, `KILLS_PER_STAGE = 18`, `BASE_W × BASE_H = 480 × 720`.
   - Persistence and settings: best score, mute, difficulty, and reduced-motion flags are kept in `localStorage`.
   - Adaptive quality: `trackPerf` drops the quality level when frame time runs high and restores it when frames are fast.
   - Audio: a WebAudio synth (`beep`, `noiseBurst`) behind a `sfx` object. `ensureAudio()` must run from a user gesture.
   - HUD helpers: hearts, bombs, combo pop, stage banner, screen shake, hit flash.
   - Input: keyboard, joystick (touch), mouse, and fire/bomb buttons.
   - Game state and loop: `resetGame`, `update(dt)`, `draw()`, `loop(now)`. Only `update` and `draw` run while `running && !paused`.
   - Weapons (`fireWeapon`), enemies (`spawnEnemy`), bosses (`spawnBoss`, `BOSS_PATTERNS`, `updateBoss`, `killBoss`), power-ups (`maybeSpawnPowerUp`, `applyPowerUp`), bombs (`useBomb`), `loseLife`, `endGame`, `togglePause`.
   - Rendering: `drawPlane`, `drawBossShip`, `drawClouds`, `draw`.

## Gameplay facts (keep in sync with code)

**Controls**
- Keyboard: arrows or WASD to move, Space to fire, X or Shift to bomb, P or Esc to pause.
- Mouse: move to steer, click to fire.
- Touch: drag left side to fly, tap FIRE, tap BOMB.

**Difficulty** (`DIFFICULTIES`): `easy`, `normal` (default), `hard`. Each sets spawn rate, enemy speed and fire chance, starting lives, starting bombs, and a boss HP multiplier. Changing difficulty is only allowed when not mid-game or when paused.

**Weapons**
- `vulcan` — spread shots; level 1 = 1 shot, level 2 = 2, level 3 = 3.
- `laser` — piercing beams; level 1 = 1 lane, level 2 = 2 lanes, level 3 = 3 lanes with pierce 2.
- A weapon power-up raises the level up to 3, then switches between `vulcan` and `laser` and resets to level 1.

**Enemies**: `grunt` (stage 1+), `interceptor` (stage 1+, weaves), `tank` (stage 2+, 4 HP).

**Power-ups** (`maybeSpawnPowerUp`): life (~6%), bomb (~8%), weapon (~20%) on enemy death.

**Bombs**: clear all enemies and enemy bullets, and deal 24 damage to the boss. Start with 2 or 3 depending on difficulty; cap is the same as the starting count.

**Stages and bosses**: a stage ends after `KILLS_PER_STAGE` (18) kills, then a boss spawns. Boss HP is `(70 + stage × 35) × difficulty.bossHpMul × design.hpMul`. Bosses cycle through `BOSSES` by `(stage - 1) % 6`. Each has an attack pattern list in `BOSS_PATTERNS`.

**Scoring**: kill-chain multiplier (`addScore`, `breakChain`). Best score persists under `skyfighter.bestScore`.

**Lives**: hearts; `loseLife` grants 1.5 s of invulnerability (`player.invuln`), during which the ship blinks.

## Conventions when editing

- Keep everything in `index.html` unless the user asks for a split. Do not introduce a build step or external dependencies without asking.
- Keep the single IIFE and `'use strict'`. Add new state as `let` in the existing sections rather than new globals.
- New `localStorage` keys use the `skyfighter.` prefix and go next to the existing `STORAGE_*` constants.
- Any new sound must go through `sfx` and respect `muted`. Any new motion effect must respect `reducedMotion`.
- Keep canvas drawing in `draw()` and state changes in `update()`. Respect the `paused` guard.
- Player-facing text (HUD, overlay, `announce()` calls) should stay short and be mirrored to `#srLive` when it matters for screen readers.
- Preserve mobile behavior: touch targets, `touch-action: none`, and the `env(safe-area-inset-*)` offsets.

## Verifying changes

There are no automated tests. Before reporting a change as done:

1. Open `index.html` in a desktop browser and check the console for errors.
2. Play one full run on each difficulty if the change touches spawning, bosses, or scoring.
3. Exercise pause (P/Esc), bomb (X/Shift), and weapon power-ups, since those share state with `update`/`draw`.
4. If the change touches layout or touch controls, check a narrow viewport as well as desktop.

If you cannot run a browser in the environment, say so explicitly and state what was verified by reading the code.

## Git

- Commit messages: short imperative subject, then a body explaining the why when it isn't obvious.
- Do not force-push. Do not open pull requests unless asked.
