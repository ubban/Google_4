# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a single-page browser game, **Sky Fighter**: a Raiden-style vertical shoot-em-up rendered on a `<canvas>`.

The whole game lives in one file, `index.html` (~1,670 lines): inline `<style>`, the markup, and one inline `<script>` wrapped in an IIFE with `'use strict'`. `README.md` is a placeholder and contains no setup instructions.

There is **no build step, no package manager, no bundler, no test suite, and no linter**. Do not add any of these unless asked.

## Running and verifying

- Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`).
- There are no automated tests. Verify changes by playing the game in a browser: start a run, check the affected behaviour, and check the console for errors.
- Touch controls only appear on touch-capable devices (`ontouchstart` or `maxTouchPoints > 0`). Test them with device emulation if you change input code.

## File layout (`index.html`)

- **Lines ~10–359**: `<style>`. Layout, HUD, overlay, touch controls, and responsive rules.
- **Lines ~360–421**: markup. The `#gameCanvas`, HUD (`#score`, `#best`, `#mult`, `#weaponName`, `#weaponLvl`, `#hearts`, `#bombs`), overlay (`#overlay`, `#startBtn`, `#statsRow`), boss bar (`#bossBarWrap`), touch controls (`#touchControls`, `#moveZone`, `#fireBtn`, `#bombBtn`), and the difficulty buttons (`.diffBtn`).
- **Lines ~422 onward**: the script. Roughly in order:
  1. DOM references and `STORAGE_*` keys (`skyfighter.*` in `localStorage`).
  2. Audio (`ensureAudio`, `beep`, `noiseBurst`, `sfx`), HUD helpers, screen shake, and difficulty handling.
  3. Resize and input handling (keyboard, joystick, mouse, touch).
  4. Game state and spawning (`resetGame`, `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`).
  5. Weapons and bosses (`fireWeapon`, `useBomb`, `BOSS_PATTERNS` and its `fire*` helpers, `updateBoss`, `killBoss`).
  6. `update(dt)`, `draw()`, and the `loop(now)` requestAnimationFrame loop.
  7. Start button wiring.

### Tunable data (top of the script)

Balance changes usually belong in these constants, not in the logic:

- `DIFFICULTIES`: `easy` / `normal` / `hard`. Each sets `spawnBase`, `spawnMin`, `enemySpeed`, `enemyShootChance`, `lives`, `bombs`, and `bossHpMul`.
- `KILLS_PER_STAGE` (18): kills needed to advance a stage.
- `THEMES`: six sky palettes that cycle with stages.
- `ENEMY_TYPES`: `grunt`, `interceptor` (weaving), and `tank` (4 HP, appears from stage 2). Each has size, HP, speed multiplier, colours, and score value.
- `BOSSES`: six bosses (VANGUARD → TITAN) with colours and an `hpMul`. Each boss has a pattern set in `BOSS_PATTERNS`.

## Game mechanics to keep in mind

- **Power-ups** (`applyPowerUp`): `life`, `bomb`, and `weapon` (weapon level upgrades).
- **Score multiplier**: `addScore` uses a combo chain, which `breakChain` resets.
- **Bombs** (`useBomb`) clear all enemy bullets, destroy every regular enemy on screen (5 points each), and deal 24 damage to the boss. Starting bomb count comes from the difficulty setting.
- **Pause** toggles with `P` or `Esc` (`togglePause`).
- **Best score, mute, difficulty, and reduced-motion** persist in `localStorage` under the `skyfighter.*` keys. Keep these key names stable, or existing players lose their saved values.
- **Reduced motion** defaults from `prefers-reduced-motion` and can be toggled in the UI. Respect it in any new visual effects (screen shake, flashes, particles).

## Controls (for reference when testing)

- Move: mouse, Arrow keys, or WASD. Touch: drag on the left zone.
- Fire: Space, mouse click, or the FIRE button.
- Bomb: `X` or Shift, or the BOMB button.
- Pause: `P` or `Esc`.

## Conventions

- Keep everything in `index.html` unless the user asks for a split. Do not introduce external dependencies, CDNs, or network calls. The game should run from a local file.
- Keep the code style of the surrounding script: two-space indent, `const` by default, `function` declarations for game helpers, and single quotes in JavaScript.
- Put tunable numbers in the constants at the top of the script rather than inlining them.
- Keep changes focused. Do not reformat unrelated code.
- Accessibility matters here: keep the `#srLive` announcements, the `aria-*` attributes, and keyboard access working when you touch the UI.

## Git

- Development branch for this work: `claude/gifted-tesla-4yl663`. Push there with `git push -u origin <branch>`.
- Do not open pull requests unless explicitly asked.
