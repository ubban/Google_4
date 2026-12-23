# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

**Sky Fighter** is a Raiden-style vertical shoot-'em-up that runs as a single-page HTML5 canvas game.

- `index.html` — the entire game: inline CSS (`<style>`), markup, and one IIFE-wrapped `<script>` block. No build step, no bundler, no dependencies.
- `README.md` — minimal project title; no setup instructions.

There is no package manager, test suite, linter, or CI configured. Verify changes by opening `index.html` in a browser (or serving the directory with any static server, e.g. `python3 -m http.server`) and playing through the affected behavior.

## Repository layout

```
index.html   # the whole game (CSS + HTML + JS)
README.md
```

Keep the game as a single self-contained file unless the user asks for a split. Do not add a build system, frameworks, or external CDN dependencies without asking.

## Architecture of `index.html`

The inline script is wrapped in an IIFE. Major sections, in roughly file order:

1. **Config constants** — `STORAGE_*` localStorage keys, `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES` (`grunt`, `interceptor`, `tank`), `BOSSES` (six boss definitions with HP multipliers).
2. **Persistence & settings** — best score, mute, difficulty, and reduced-motion preference are stored in `localStorage` under `skyfighter.*` keys. Reduced motion defaults to the `prefers-reduced-motion` media query until the user toggles it.
3. **Audio** — a lazily created `AudioContext` (`ensureAudio`) with synthesized `beep` / `noiseBurst` sound effects and a `sfx` object. Audio is unlocked on first user input.
4. **UI helpers** — HUD rendering (`renderHearts`, `renderBombs`), flashes, combo popups, stage banner, screen shake, and an `announce()` live region for screen readers.
5. **Input** — keyboard (`keys` map), touch joystick + FIRE/BOMB buttons, and mouse steering/firing on the canvas. Pause is `P` / `Esc`; bomb is `X` / `Shift`.
6. **Game state & flow** — `resetGame`, `update(dt)`, `draw()`, `loop(now)` (requestAnimationFrame loop), `togglePause`, `loseLife`, `endGame`.
7. **Weapons & power-ups** — `fireWeapon` (Vulcan and Laser, each with 3 levels), `applyPowerUp` (`life`, `bomb`, `weapon`), `useBomb` (clears the screen and damages bosses).
8. **Enemies & bosses** — `spawnEnemy`, `spawnBoss`, `updateBoss`, `killBoss`, and the `BOSS_PATTERNS` bullet-pattern functions (radial, aimed spread, columns, spiral, cross, homing, double ring).
9. **Rendering** — `drawPlane`, `drawBossShip`, `drawClouds` (parallax layers), `draw()`.

Key gameplay rules to preserve unless the user asks otherwise:

- Difficulty (`easy` / `normal` / `hard`) sets spawn rate, enemy speed, enemy fire chance, starting lives, starting bombs, and boss HP multiplier.
- Progression is kill-based: `KILLS_PER_STAGE` kills per stage; each stage ends in a boss fight and advances the theme.
- Score uses a kill-chain multiplier (`addScore`, `breakChain`).
- Canvas logical size is `BASE_W × BASE_H` = 480 × 720, scaled by `resize()`.

## Conventions

- **Single file, vanilla JS, ES2015+ syntax** matching the existing style: `const`/`let`, arrow functions, 2-space indentation, single quotes in JS.
- Put new tunable numbers in the existing config objects (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`) rather than hard-coding them in logic.
- Any new persistent setting should use a `skyfighter.*` localStorage key declared alongside the existing `STORAGE_*` constants.
- Any new user-facing control needs an accessible label (`title`/`aria-label`) and, where it changes state, an `announce()` call.
- Respect reduced motion: new screen shake, flashes, or pulsing effects should check the `reducedMotion` flag.
- Support both desktop (keyboard/mouse) and mobile (touch) input when adding controls.

## Working in this repo

- Default development branch: `claude/gifted-tesla-0omd9s`. Do not push to other branches without explicit permission.
- Do not create pull requests unless the user explicitly asks.
- Keep commits focused; describe the gameplay or UI change in the commit message.
- Before finishing a change to gameplay, manually check: start from the title screen, play a stage, trigger a boss, use a bomb, pause/resume, lose all lives to reach the game-over card, and confirm the best score persists after reload.
