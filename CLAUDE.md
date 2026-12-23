# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a single-page HTML5 canvas game, **Sky Fighter**: a Raiden-style vertical shoot-'em-up. The entire game lives in one file, `index.html` (about 1,670 lines: inline `<style>`, markup, and one inline `<script>` IIFE). There is no build step, no package manager, no framework, and no test suite.

Files:

- `index.html` - the whole game (markup, CSS, and JavaScript).
- `README.md` - a one-line placeholder.
- `CLAUDE.md` - this file.

## Running and testing

- Open `index.html` directly in a browser, or serve the directory with any static server.
- There are no automated tests, linters, or build commands. Verify changes by playing the game in a browser, including the touch controls when you change input code.

## Code layout inside `index.html`

The script is wrapped in a single `(function () { 'use strict'; ... })();` IIFE. Within it, the code is organized roughly in this order:

1. **DOM references** - `const xxxEl = document.getElementById(...)`, collected at the top.
2. **Storage keys** - `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`.
3. **Adaptive performance** - `trackPerf` lowers the `quality` level (0 full, 1 medium, 2 low) when frame time is high.
4. **Tuning tables** - `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES`, `BOSSES`.
5. **Audio** - `ensureAudio`, `beep`, `noiseBurst`, and the `sfx` object. Audio is synthesized with the Web Audio API; there are no audio files.
6. **HUD and effects** - `renderHearts`, `renderBombs`, `flashHit`, `showComboPop`, `showStageBanner`, `screenShake`.
7. **Input** - keyboard handlers, a touch joystick (`moveZone`), and fire/bomb buttons. Mouse input moves the ship on the canvas.
8. **Game state and flow** - `resetGame`, `update(dt)`, `togglePause`, `loseLife`, `endGame`.
9. **Spawning and combat** - `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, `applyPowerUp`, `fireWeapon`, `useBomb`, `addScore`, `breakChain`.
10. **Boss patterns** - `BOSS_PATTERNS` and the `fire*` helpers (radial, aimed spread, columns, spiral, cross, homing, double ring) driven by `updateBoss`.
11. **Rendering** - `draw`, `drawPlane`, `drawBossShip`, `drawClouds`.
12. **Main loop** - `loop(now)` uses `requestAnimationFrame` and clamps `dt` to 0.05 s. `start` is wired to `startBtn`.

Global game state is declared as `let` variables near `resetGame` (for example `score`, `lives`, `bombCount`, `stage`, `stageKills`, `bossWarned`, `running`, `paused`, `gameOver`).

## Game rules worth knowing

- **Difficulty** (`DIFFICULTIES`): Easy, Normal, Hard. Each sets spawn rate, enemy speed, enemy fire chance, starting lives, starting bombs, and boss HP multiplier.
- **Stages**: a stage ends after `KILLS_PER_STAGE` (18) kills, then a boss appears about 1.2 s later. Defeating a boss advances `stage`. The background theme cycles through `THEMES`, and bosses cycle through `BOSSES`.
- **Enemies**: `grunt` (stage 1+), `interceptor` (stage 1+, weaving), `tank` (stage 2+, 4 HP).
- **Weapons**: Vulcan or Laser, each with 3 power levels. The weapon power-up raises the level; past level 3 it switches weapon and resets to level 1.
- **Power-ups**: life, bomb, and weapon, dropped at fixed probabilities from `maybeSpawnPowerUp`.
- **Bombs**: the count starts at `maxBombs` (from difficulty) and is set in `resetGame`, so it is not restored when you lose a life. Bomb power-ups add one, up to `maxBombs`. A bomb clears the screen and damages bosses. Keys: `X` or either Shift.
- **Lives**: losing a life grants 1.5 s of invulnerability (`player.invuln`) and resets the kill chain. The game ends at 0 lives.
- **Score**: kill-chain multiplier (`breakChain` resets it). The best score is saved to `localStorage`.

## Controls

- Keyboard: arrow keys or WASD to move, Space to fire, `X` or Shift for a bomb, `P` or Escape to pause.
- Touch: drag the left zone to fly, tap FIRE and BOMB on the right. Touch controls appear only on touch devices (`isTouchDevice`).
- Mouse: move the pointer over the canvas to steer; click to fire.

Keep these controls consistent with the on-screen `#controlsHint` text (line ~417) and the `title` attributes on the HUD buttons when you change them.

## Conventions

- **Keep it one file.** Do not split the game into modules or add a build step unless the user asks for it. The single-file layout is intentional.
- **No external dependencies.** Do not add CDN scripts, fonts, or npm packages without asking. Use the Canvas 2D and Web Audio APIs already in use.
- **Persistence** goes through the `skyfighter.*` `localStorage` keys. Keep the key names stable so saved scores and settings survive, and wrap any new storage reads in a fallback default as the existing code does.
- **Accessibility**: respect `prefers-reduced-motion` and the in-game reduced-motion toggle when adding screen shake, flashes, or pulses. Announce important state changes through the `announce()` live region.
- **Performance**: the game must stay responsive on mobile. Reuse existing particle and effect patterns, and check the `quality` level before adding costly per-frame effects.
- **Style**: match the existing code: 2-space indentation, single quotes, `const` by default, short helper functions, and section comments such as `// ---------- Input ----------`.
- **Frame timing**: `loop` clamps `dt` to 0.05 s and passes it to `update`. Movement mostly scales by `dt`, but some spawn and shoot timers use `dt * 60` (frame-equivalents). Scale any new movement or timers by `dt`, and follow the nearby code when you touch a timer.

## Git workflow

- Develop on the branch assigned to the session (currently `claude/gifted-tesla-0ztam0`). Do not push to `main` without explicit permission.
- Write commit messages that describe the gameplay or code change, following the style of the existing history.
- Do not open pull requests unless the user asks for one.
