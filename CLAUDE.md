# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a Raiden-style vertical shoot-'em-up built as a single-file HTML5 canvas game.

- `index.html` — the entire game: markup (`<body>` with HUD, overlay, touch controls), inline `<style>`, and one inline `<script>` IIFE containing all game logic.
- `README.md` — minimal placeholder; no setup instructions.

There is no build system, package manager, bundler, test suite, or linter. Nothing needs to be installed. To run the game, open `index.html` in a browser (or serve the directory with any static server).

## Repository layout

```
index.html   # the whole game (HTML + CSS + JS)
README.md    # placeholder
CLAUDE.md    # this file
```

## Architecture of `index.html`

The inline script is wrapped in `(function () { 'use strict'; ... })();`. Key sections, in file order:

1. **DOM references** — `getElementById` lookups for HUD, overlay, touch controls, and boss bar.
2. **Persistence keys** — `localStorage` keys prefixed `skyfighter.`: `bestScore`, `muted`, `difficulty`, `reducedMotion`.
3. **Adaptive performance** — `trackPerf(dt)` samples frame times and steps a `quality` level (0 full, 1 medium, 2 low) up or down.
4. **Tunables (data tables)**
   - `DIFFICULTIES` — `easy` / `normal` / `hard`: spawn rates, enemy speed, shoot chance, starting `lives`, `bombs`, and `bossHpMul`.
   - `KILLS_PER_STAGE` (18) — kills needed to trigger a boss.
   - `THEMES` — six stage sky palettes, cycled per stage.
   - `ENEMY_TYPES` — `grunt`, `interceptor` (weaving), `tank` (4 HP, appears from stage 2).
   - `BOSSES` — six bosses (VANGUARD, BEHEMOTH, SPECTER, DREADNOUGHT, WRAITH, TITAN) with colors and `hpMul`.
5. **Audio** — Web Audio helpers: `ensureAudio`, `beep`, `noiseBurst`, and an `sfx` object of named sound effects (e.g. `explodeGrunt`, `powerup`, `uiClick`). Audio is created lazily on first user gesture.
6. **HUD / UI helpers** — `renderHearts`, `renderBombs`, `flashHit`, `flashBomb`, `showComboPop`, `showStageBanner`, `screenShake`, `announce` (screen-reader live region).
7. **Layout and input** — `resize()` scales a fixed `BASE_W × BASE_H` (480 × 720) logical canvas to the viewport. Keyboard, mouse, and touch (virtual joystick, fire and bomb buttons) input handlers.
8. **Game state** — `resetGame()` initializes the state variables; `update(dt)` runs simulation; `draw()` renders. Entities are spawned by `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, and `spawnExplosion`.
9. **Weapons and scoring** — `fireWeapon()` (Vulcan / Laser, levels 1–3), `useBomb()` (screen-clearing, also damages bosses), `addScore` / `breakChain` (kill-chain multiplier).
10. **Boss patterns** — `BOSS_PATTERNS` is an array of bullet-pattern functions (`fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`, `fireCross`, `fireHomingSeeded`, `fireDoubleRing`) driven by `updateBoss(dt)`. `killBoss()` advances the stage.
11. **Lifecycle** — `loseLife()`, `endGame()` (persists best score), `togglePause()`.
12. **Rendering** — `drawPlane`, `drawBossShip`, `drawClouds` (parallax), and `draw()`.
13. **Main loop** — `loop(now)` uses `requestAnimationFrame`, clamps `dt` to 0.05 s, and calls `update` and `draw` only while running and not paused.

### Gameplay rules to preserve

- Stages: 18 kills trigger a boss; the boss is defeated to advance to the next stage and theme.
- Power-ups: `life` (+1 life, capped), `bomb` (+1 bomb, capped), `weapon` (raises weapon level to 3, then toggles Vulcan ↔ Laser).
- Controls: Arrow keys or WASD to move (read via `keys[e.code]`), `Space` fire, `X` / `Shift` bomb, `P` / `Esc` pause. Touch uses the joystick and on-screen buttons.

## Conventions

- **Keep it single-file.** New code goes inside the existing inline `<script>` and `<style>` blocks unless the user explicitly asks to split files. Do not introduce a build step or external dependencies without asking.
- **No framework.** Plain DOM APIs and Canvas 2D only.
- **Tune through the data tables.** Balance changes belong in `DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`, and `KILLS_PER_STAGE` rather than hard-coded numbers in logic.
- **Persist with the `skyfighter.` prefix** for any new `localStorage` key, and read values defensively (missing or malformed values should fall back to defaults).
- **Respect reduced motion.** Effects such as screen shake and flashes should check the `reducedMotion` flag.
- **Keep the logical resolution.** Game coordinates are in the 480 × 720 base space; scale only at render/input boundaries.
- **Accessibility.** Status messages go through `announce()` so screen readers receive them.

## Working in this repo

- There are no automated tests. Verify changes by opening `index.html` in a browser and playing through: start, movement, firing, bomb, pause, a stage transition, a boss fight, game over, and best-score persistence after a reload. For touch changes, test with touch emulation or a mobile viewport.
- Use a headless browser (Playwright) for a quick smoke test when a browser check is useful; check for console errors.
- Git: the default development branch for this work is `claude/gifted-tesla-tvx2cl`. Do not push to other branches without explicit permission. Do not open pull requests unless asked.

## Known gaps

- `README.md` has no real content; consider expanding it with run instructions and controls.
- No linting, formatting, or tests are configured.
