# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a single-file web game, **Sky Fighter**: a Raiden-style vertical shoot-'em-up built as one HTML5 canvas page.

- Entry point: `index.html` (about 1,670 lines: inline CSS in `<style>`, markup in `<body>`, all game logic in one inline `<script>` IIFE).
- `README.md` is a placeholder and contains no setup instructions.
- There is no build step, no package manager, no test suite, and no linter configuration. The file runs directly in a browser.

## Running and verifying

- Open `index.html` in a browser, or serve the directory with any static server (for example `python3 -m http.server`).
- There are no automated tests. Verify changes by playing the game in a browser, covering at least: start, shooting, bombs, pause, a stage transition, a boss fight, game over, and the difficulty buttons.
- Test on a narrow viewport as well as desktop. Touch controls only appear on touch-capable devices (`ontouchstart` or `maxTouchPoints > 0`).

## Code layout (`index.html`)

- **Markup and styles:** HUD (`#hud`, `#score`, `#mult`, `#weaponStat`, `#hearts`, `#bombs`, `#bossBarWrap`), overlay card (`#overlay`, `#startBtn`, `.diffBtn`), touch controls (`#touchControls`, `#moveZone`, `#fireBtn`, `#bombBtn`), and top bar (`#muteBtn`, `#motionBtn`, `#pauseBtn`). Keep the element IDs in sync with the `getElementById` calls at the top of the script.
- **Config constants** (top of the script):
  - `DIFFICULTIES`: `easy`, `normal`, `hard`. Each sets spawn timing, enemy speed, enemy fire chance, starting lives, starting bombs, and boss HP multiplier.
  - `KILLS_PER_STAGE` (18) controls stage progression.
  - `THEMES`: six sky palettes, cycled per stage.
  - `ENEMY_TYPES`: `grunt`, `interceptor` (weaving), `tank` (4 HP, appears from stage 2).
  - `BOSSES`: six bosses, each with its own colors and HP multiplier, plus the attack patterns in `BOSS_PATTERNS`.
- **Persistence:** `localStorage` keys `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, and `skyfighter.reducedMotion`. Changing a key's name or format resets existing players' saved data, so treat renames as breaking.
- **Audio:** Web Audio API synthesis (`beep`, `noiseBurst`, and the `sfx` table). No audio files. `ensureAudio()` must run from a user gesture before sound can play.
- **Game loop:** `update(dt)` handles logic, `draw()` handles rendering, and `loop(now)` drives both through `requestAnimationFrame`. `dt` is clamped to 50 ms. `trackPerf` lowers a `quality` level (0 full, 1 medium, 2 low) when frame times slip, and rendering uses it.
- **Weapons:** `player.weapon` is `vulcan` or `laser`, at levels 1–3 (`fireWeapon`). A weapon power-up raises the level; past level 3 it switches weapon and resets to level 1.
- **Power-ups:** `life`, `bomb`, and `weapon` (`applyPowerUp`, `maybeSpawnPowerUp`).
- **Score:** `addScore` applies a kill-chain multiplier. `breakChain` resets it when the player takes damage.
- **Pause:** `togglePause`, bound to `P`, `Esc`, and the pause button.

## Controls (keep the in-game hint in sync)

The hint text lives in `#controlsHint`. Current bindings:

- Keyboard: Arrows or WASD to move, Space to fire, `X` or Shift for a bomb, `P` or Esc to pause.
- Mouse: move to steer, click to fire.
- Touch: drag left to fly, tap FIRE, tap BOMB.

If you change a binding, update the hint text and the `keydown`/`keyup` handlers together.

## Accessibility

- `announce()` writes to the `#srLive` ARIA live region. Use it for important state changes such as stage starts, boss arrivals, and game over.
- Reduced motion comes from the `prefers-reduced-motion` media query, can be toggled by the player, and is applied as a `reduced-motion` body class. Screen shake and flashes should respect it.

## Conventions

- Keep the game in a single self-contained `index.html` unless there is a clear reason to split it. Do not add a build system or dependencies without asking.
- Keep the existing style: `const` for constants, `let` for state, ES2017-era syntax, no frameworks.
- Keep the IIFE wrapper and `'use strict'`. Do not leak globals.
- Put tunable numbers in the config objects near the top of the script instead of hard-coding them inside functions.
- Do not add a `package.json`, test runner, or linter unless the user asks for one.

## Git

- Development branch for this work: `claude/gifted-tesla-kr0v3i`. Push only to that branch unless the user says otherwise.
- Do not open a pull request unless the user explicitly asks for one.
