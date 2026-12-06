# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

**Sky Fighter** is a Raiden-style vertical shoot-'em-up, built as a single-page HTML5 canvas game.

- `index.html` is the entire game: markup, CSS (lines ~10–359), and one inline `<script>` (lines ~422–1667).
- `README.md` is a one-line title stub.
- There is no build step, package manager, bundler, test suite, linter, or server requirement. Open `index.html` in a browser to run it.

## Running and verifying changes

- Run: open `index.html` directly in a browser (or serve the directory with any static server).
- There are no automated tests. Verify changes by playing the game in a browser, and check the browser console for errors.
- For mobile-layout changes, check both a phone-sized and a desktop-sized viewport. The canvas is a fixed logical size of `BASE_W = 480` x `BASE_H = 720` and is scaled by `resize()`.

## Code layout inside `index.html`

The script is one `'use strict'` IIFE (`(function () { ... })();`), so its `const`/`let` state and functions are private to the file. Key areas, in roughly file order:

- **Config tables**: `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES`, `ENEMY_TYPES`, `BOSSES`.
- **Persistence**: `localStorage` keys `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`. Every read must tolerate missing or invalid values.
- **Audio**: lazily created `AudioContext` via `ensureAudio()`, with synthesized effects through `beep()` and `noiseBurst()`. Nothing is loaded from disk or the network.
- **HUD and feedback**: `renderHearts`, `renderBombs`, `flashHit`, `showComboPop`, `showStageBanner`, `screenShake`, and the vignette.
- **Input**: keyboard (`keys[e.code]`), mouse (`mouseActive`), and touch (virtual joystick plus fire button).
- **Game state**: `resetGame()` initializes the round. `update(dt)` is the per-frame simulation. Drawing helpers include `drawPlane` and `drawBossShip`.
- **Weapons and patterns**: `fireWeapon()` (Vulcan/Laser, 3 power levels) and boss attack patterns such as `fireRadial`, `fireAimedSpread`, `fireSpiralBurst`, `fireHomingSeeded`, and `fireDoubleRing`.
- **Spawning and progression**: `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, and stage progression every `KILLS_PER_STAGE` kills, with a boss at the end of each stage.

## Game rules to preserve

- **Controls**: move with arrow keys or WASD, the mouse, or the touch joystick. Fire with Space, the mouse, or the fire button. Bomb with `X` or Shift. Pause with `P` or Escape.
- **Lives and bombs** depend on difficulty. Easy: 4 lives, 3 bombs. Normal: 3 lives, 2 bombs. Hard: 3 lives, 2 bombs, with tougher enemies and bosses.
- **Power-ups**: `life` (red), `bomb` (amber), and `weapon` (green, raises weapon level).
- **Score**: kill chains build a score multiplier that resets when `breakChain()` runs.
- **Bombs** clear all enemy bullets and enemies, and deal 24 damage to the boss if one is present.
- **Stages**: a boss spawns once `KILLS_PER_STAGE` (18) kills are reached in a stage.

When changing balance numbers, keep the difficulty tables consistent with each other. Changing one difficulty should not silently change the others.

## Conventions

- Keep the game in a single self-contained `index.html` unless the user asks for a split. Do not add external CDN scripts or fonts without asking.
- Match the existing style: 2-space indentation, `const` for config, `let` for mutable state, and arrow functions for event handlers.
- Keep UI text in the existing tone (short, arcade-style labels).
- Respect the existing `reducedMotion` setting. New screen shake, flashes, or particle effects should check it.
- Keep touch and mouse input working when adding new controls. Use `preventDefault` only where the existing code already does.
- Do not add a `package.json`, build tooling, or frameworks without an explicit request.

## Git

- Development branch for this work: `claude/gifted-tesla-0r8qtd`.
- Write clear commit messages that describe the gameplay or code change. Do not open pull requests unless asked.
