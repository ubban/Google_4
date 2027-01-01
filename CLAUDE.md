# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

`Google_4` is a single-page browser game, **Sky Fighter**: a Raiden-style vertical shoot-'em-up. There is no build step, no package manager, and no test suite.

- `index.html` — the whole game: inline `<style>` (roughly lines 10–421), HTML markup (roughly lines 422–end of body), and one inline `<script>` IIFE that contains all game logic.
- `README.md` — a one-line title only.

Open `index.html` directly in a browser to play. Do not introduce a build system, bundler, or framework unless the user asks for one.

## Layout of `index.html`

1. **`<head>`** — meta tags, an inline SVG favicon, and the page `<title>` ("Sky Fighter"). The `<title>` must stay in sync with any artifact or page title.
2. **`<style>`** — dark-only theme (`color-scheme: dark`). HUD pills, boss bar, overlay card, touch controls, and a `body.reduced-motion` block that disables animations.
3. **`<body>`** — fixed `#container` holding:
   - `#gameCanvas` (the only rendering surface for gameplay),
   - HUD (`#hud`: score, best, multiplier, weapon, hearts, bombs),
   - `#bossBarWrap`, `#comboPop`, `#stageBanner`, `#vignette`, `#flash`,
   - `#topBar` (mute, reduced-motion toggle, pause),
   - `#touchControls` (joystick zone, FIRE, BOMB),
   - `#overlay` / `#overlayCard` (title screen, difficulty buttons `.diffBtn`, Start button, game-over stats).
4. **`<script>`** — a single IIFE. Sections, in rough order:
   - DOM lookups and constants (`STORAGE_*` keys, `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES`, `ENEMY_TYPES`, `BOSSES`).
   - Persisted settings loaded from `localStorage` (best score, mute, difficulty, reduced motion).
   - Audio: lazily created `AudioContext`; `beep()` and `noiseBurst()` for all sound effects (`sfx.*`).
   - HUD/feedback helpers: `renderHearts`, `renderBombs`, `flashHit`, `flashBomb`, `showComboPop`, `showStageBanner`, `screenShake`.
   - Input: keyboard (`keys` map), mouse/pointer steering and firing on the canvas, and a touch joystick.
   - Game state and flow: `resetGame`, `update(dt)`, `draw()`, `loseLife`, `endGame`, `togglePause`, `useBomb`, `fireWeapon`.
   - Spawning: `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, `applyPowerUp`.
   - Boss attack patterns: `fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`, `fireCross`, `fireHomingSeeded`, `fireDoubleRing`; movement and phases in `updateBoss`, defeat in `killBoss`.
   - Rendering primitives: `drawPlane`, `drawBossShip`, `drawClouds`, `spawnExplosion`.
   - Main loop: `loop(now)` with `dt` clamped to 50 ms, plus `trackPerf` which drops render quality (`quality` 0/1/2) when frame time is high.

## Game rules (current behaviour)

- **Difficulty** (`DIFFICULTIES`): easy / normal / hard change spawn rates, enemy speed, enemy fire chance, starting lives, starting bombs, and boss HP multiplier (0.8 / 1.0 / 1.3). Selected on the title screen and saved to `localStorage`.
- **Stages**: after `KILLS_PER_STAGE` = 18 kills in a stage, a boss warning is shown and the boss spawns about 1.2 s later (see `update`). The background `THEMES` and the `BOSSES` list (six entries) are indexed by stage.
- **Enemies**: `grunt`, `interceptor` (fast, weaving), and `tank` (4 HP, unlocks at stage 2).
- **Weapons**: `vulcan` and `laser`, each with levels 1–3. A weapon power-up raises the level; past level 3 it toggles the weapon type and resets to level 1.
- **Power-ups**: `life` (up to `maxLives`), `bomb` (up to `maxBombs`), `weapon`.
- **Score**: base values per enemy type, scaled by a chain multiplier (`addScore`, `breakChain`).
- **Best score** is saved under `skyfighter.bestScore`.

### Persisted keys (`localStorage`)

| Key | Meaning |
| --- | --- |
| `skyfighter.bestScore` | Best score (number) |
| `skyfighter.muted` | `'1'` if muted |
| `skyfighter.difficulty` | `easy` / `normal` / `hard` |
| `skyfighter.reducedMotion` | `'1'` / `'0'`; if unset, defaults to the OS `prefers-reduced-motion` setting |

Changing these keys breaks existing players' saved data. Treat them as a public interface.

### Controls

- Mouse: move to steer, click to fire.
- Keyboard: arrows / WASD to move, Space to fire, X or Shift to bomb, P or Esc to pause.
- Touch: drag the left zone to fly, tap FIRE, tap BOMB.

## Conventions for editing

- **Keep it one file.** Put new CSS in the existing `<style>` block and new JS inside the existing IIFE, unless the user asks for a split.
- **No dependencies.** Use plain JS and the Canvas 2D and Web Audio APIs already in use. Do not add CDNs or npm packages without asking.
- **Use the existing patterns.** New sound effects go through `beep` / `noiseBurst`; new HUD text goes through the existing `#hud` elements; screen-reader announcements go through `announce()`.
- **Respect reduced motion.** Any new flash, shake, or pulse must check `reducedMotion` and have a matching `body.reduced-motion` rule in CSS.
- **Keep `dt`-based movement.** Game speeds are per second, multiplied by `dt`. Don't tie motion to frame count.
- **Preserve touch and mouse parity.** Any new action must be reachable from the keyboard, the pointer, and the touch controls.
- **Don't break the title and HTML ids.** The script looks up elements by id at startup (see the DOM lookups block). Renaming an id requires updating the matching `getElementById` call.

## Verifying changes

There is no automated test suite or linter. To check a change:

1. Open `index.html` in a browser (or serve the directory with any static server).
2. Check the browser console for errors on load and during play.
3. Exercise the paths you touched: start, pause/resume, bomb, weapon power-up, a stage transition, the boss fight, game over, and the best-score update.
4. Check all three difficulties and the reduced-motion toggle if your change touches visuals.
5. For mobile-facing changes, check the touch controls at a narrow viewport.

A quick syntax check of the inline script is also useful, for example by extracting the `<script>` body into a temporary file and running `node --check` on it.

## Git

- Development branch for this work: `claude/gifted-tesla-qfhnnz`. Push there; don't push to other branches without explicit permission.
- Don't open a pull request unless the user asks for one.
- Keep commits focused. Describe the gameplay or UI change in the subject line.
