# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this project is

**Sky Fighter** — a Raiden-style vertical shoot-'em-up that runs in the browser. The whole game is one self-contained file, `index.html` (~1,670 lines): inline CSS in `<style>`, markup in `<body>`, and all game logic in a single inline `<script>` wrapped in an IIFE with `'use strict'`. There is no framework, no bundler, no external assets, and no network calls.

`README.md` is a stub and does not describe the game. The game's own description lives in the `<meta name="description">` tag in `index.html`.

## Repository layout

```
index.html   # the entire game: HTML, CSS, JS
README.md    # minimal placeholder
CLAUDE.md    # this file
```

There is no `package.json`, build step, linter config, test suite, or CI workflow. Do not invent npm scripts or test commands. To verify a change, open `index.html` in a browser (or serve the directory with any static server) and play it.

## Running it

- Open `index.html` directly in a browser, or serve the folder statically.
- No install step is required.

## Architecture of `index.html`

Everything below lives in the single inline script.

- **Canvas + DOM HUD.** Game world is drawn on `#gameCanvas` at a logical size of `BASE_W = 480` × `BASE_H = 720`, scaled by `resize()`. HUD (score, multiplier, weapon, hearts, bombs, boss bar), overlays, and touch controls are regular DOM elements.
- **Main loop.** `loop(now)` is driven by `requestAnimationFrame`. `dt` is clamped to 50 ms. Each frame runs `trackPerf(dt)`, then `update(dt)` and `draw()` when `running && !paused`.
- **Adaptive quality.** `trackPerf` watches a rolling 45-frame average and steps `quality` between 0 (full), 1 (medium), and 2 (low) to keep frame time reasonable.
- **Difficulty.** `DIFFICULTIES` (`easy` / `normal` / `hard`) sets spawn rates, enemy speed, enemy fire chance, starting lives and bombs, and boss HP multiplier. Changed via `setDifficulty()`.
- **Stages.** Flow is: `KILLS_PER_STAGE = 18` kills → boss spawns (`spawnBoss`) → defeating it (`killBoss`) advances `stage`. Themes cycle via `THEMES[(stage - 1) % 6]`, and bosses via `BOSSES[(stage - 1) % 6]`. Boss HP scales with stage. Attack patterns live in `BOSS_PATTERNS` (functions such as `fireRadial`, `fireAimedSpread`, `fireSpiralBurst`, `fireHomingSeeded`).
- **Entities.** Enemy types live in `ENEMY_TYPES` (`grunt`, `interceptor` which weaves, `tank` which has 4 HP). Power-ups are `life`, `bomb`, and `weapon`, and they are created in `maybeSpawnPowerUp`.
- **Player weapons.** Two weapons, `vulcan` and `laser`, toggled by a weapon power-up (`applyPowerUp`). `fireWeapon()` handles firing cadence. Bombs are triggered by `useBomb()`.
- **Audio.** Procedural only, via the Web Audio API. `ensureAudio()` lazily creates the context on the first user gesture. `beep()` and `noiseBurst()` are the primitives, and `sfx.*` wraps them. No audio files exist.
- **Rendering helpers.** `drawPlane`, `drawBossShip`, `drawClouds`, `spawnExplosion`, and screen-shake/flash effects.
- **Accessibility.** An `aria-live` region (`#srLive`) is updated via `announce()`. A reduced-motion mode dampens screen shake (to 15% magnitude, capped at 0.1 s) and suppresses hit/bomb flashes and the stage-banner animation. It defaults to the OS `prefers-reduced-motion` setting until the user toggles it.

### Controls

| Action | Keyboard | Touch |
| --- | --- | --- |
| Move | Arrow keys or WASD | Left-side joystick |
| Fire | Hold Space | Fire button |
| Bomb | X or Shift | Bomb button |
| Pause | P or Escape | Pause button |

Keyboard state is tracked in `keys[e.code]`. Space's default is prevented so the page does not scroll.

### Persistence

Only `localStorage` is used, under the `skyfighter.*` prefix:

- `skyfighter.bestScore` — high score (written in `endGame`)
- `skyfighter.muted`
- `skyfighter.difficulty`
- `skyfighter.reducedMotion`

Any new persisted setting should follow the same `skyfighter.<name>` convention and be read/written with the existing `STORAGE_*` constants.

## Conventions

- **Keep it a single file** unless the user explicitly asks to split it. Do not add a build system, framework, or dependencies without being asked.
- **Match the existing style:** 2-space indentation, single quotes in JS, `const`/`let` (no `var`), arrow functions for callbacks, and section headers written as `// ---------- Name ----------`.
- **Game tuning values** (speeds, HP, spawn rates, score values) are kept as object-literal tables near the top of the script (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`). Prefer editing those tables over hard-coding new numbers in logic.
- **Touch and pointer input** must keep working alongside keyboard input; test both when changing controls.
- **Don't reintroduce external resources.** The game is intentionally self-contained and works offline.

## Verifying changes

Since there are no automated tests, verify manually:

1. Open the page and start a game on each difficulty.
2. Confirm movement, firing, bomb use, and pause with the keyboard.
3. Confirm the touch controls with a touch-emulated viewport (the page is designed for phone-sized screens with `viewport-fit=cover`).
4. Reach a stage transition (18 kills) and, if your change touches bosses, a boss fight.
5. Confirm the high score persists across a reload.
6. Toggle mute and reduced motion and confirm both persist.

For changes that affect rendering or layout, take a screenshot in a headless browser at both desktop and phone widths and check for horizontal scroll or overlapping HUD elements.

## Git

- Develop on the branch assigned for the session. Do not push to other branches without explicit permission.
- Write clear commit messages that describe the gameplay or code change, not just "update index.html".
- Do not commit local scratch files or screenshots into the repo.
