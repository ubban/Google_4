# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo is a small, dependency-free browser game, **Sky Fighter**: a Raiden-style vertical shoot-'em-up. The entire game is one self-contained file, `index.html` (~1,670 lines): inline CSS in `<style>`, markup, and one IIFE-wrapped `<script>` that drives an HTML5 `<canvas>`. There is no build step, no package manager, no bundler, no tests, and no external assets. Audio is synthesized with the WebAudio API.

Files:

- `index.html` — the whole game (markup, styles, and logic).
- `README.md` — minimal project readme.
- `CLAUDE.md` — this file.

## Running it

Open `index.html` directly in a browser, or serve the directory with any static server, for example:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000/index.html
```

There is nothing to install or compile. Verify changes by playing the game in a browser (desktop and, where possible, a touch-emulated viewport).

## Code layout inside `index.html`

The script is one `(function () { 'use strict'; ... })()` closure. Major sections, in file order:

| Section | Purpose |
| --- | --- |
| DOM lookups and `STORAGE_*` keys | Cached element references; `localStorage` keys prefixed `skyfighter.` |
| Adaptive performance | `trackPerf` moves a `quality` level (0 full, 1 medium, 2 low) based on a 45-frame average. |
| `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES`, `ENEMY_TYPES`, `BOSSES` | Tunable data tables. Edit numbers here rather than hard-coding them elsewhere. |
| Audio (`ensureAudio`, `beep`, `noiseBurst`, SFX) | WebAudio synth; `EXPLODE_SFX` maps enemy types to explosion sounds. |
| HUD and FX helpers | `renderHearts`, `renderBombs`, `flashHit`, `showComboPop`, `showStageBanner`, `screenShake`. |
| Canvas sizing (`resize`, `BASE_W = 480`, `BASE_H = 720`) | Fixed logical resolution scaled to the viewport. |
| Input | Keyboard (`keys[e.code]`), touch joystick and buttons, and mouse steering. |
| Game state (`resetGame`, `update`, `draw`, `loop`) | Main loop: `loop(now)` → `update(dt)` → `draw()`. |
| Spawning and entities (`spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, `spawnExplosion`) | Entity creation. |
| Weapons and bombs (`fireWeapon`, `useBomb`) | Player firing and screen-clearing bombs. |
| Boss attacks (`BOSS_PATTERNS`, `fire*` helpers, `updateBoss`, `killBoss`) | Each boss has a pattern list of bullet emitters. |
| Lifecycle (`loseLife`, `endGame`, `togglePause`) | Death, game over, and pause. |

## Gameplay reference

Controls:

- Move: arrow keys or WASD; on touch, the left-side joystick. Mouse hover over the canvas also steers the plane, but keyboard/joystick input takes priority.
- Fire: hold Space (or the fire button on touch).
- Bomb: `X` or either Shift key (or the bomb button on touch). Bombs clear the screen and damage bosses.
- Pause: `P` or `Escape`.
- Mute and reduced-motion toggles are in the HUD.

Difficulty (`DIFFICULTIES`): `easy`, `normal` (default), `hard`. Each sets spawn timing, enemy speed, enemy shooting chance, starting lives, starting bombs, and a boss HP multiplier.

Progression: waves advance a stage every `KILLS_PER_STAGE` (18) kills. Each stage cycles through the `THEMES` palette. Enemy types are `grunt`, `interceptor` (weaving), and `tank` (4 HP, unlocked at stage 2). Bosses come from `BOSSES` in order; each has a multi-pattern attack set and a health bar.

Power-ups: `life`, `bomb`, and `weapon` (weapon level, 3 levels of the Vulcan/Laser system; applied in `applyPowerUp`).

Scoring: kill-chain multiplier, shown in the HUD, built by `addScore` and reset by `breakChain`.

Persistence: best score, mute, difficulty, and reduced-motion preference are saved to `localStorage` under `skyfighter.*` keys. Reduced motion defaults to the OS `prefers-reduced-motion` setting until the user chooses.

## Conventions

- Keep the game dependency-free and single-file unless the user explicitly asks for a restructure. Do not add npm packages, a bundler, or external CDN scripts.
- Keep new code inside the existing IIFE. Do not add globals.
- Prefer editing the data tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`, `BOSS_PATTERNS`) over duplicating logic.
- Frame-based motion uses `dt`; keep new movement and timers consistent with it.
- Respect accessibility hooks: `reducedMotion` gates screen shake and similar effects, and `announce()` feeds the `aria-live` region for screen readers. Route new status messages through `announce()`.
- Respect `quality` when adding expensive per-frame visuals.
- Keep the 480×720 logical canvas; scale through `resize()` rather than changing the drawing coordinate space.
- Preserve the touch UI: when adding controls, make sure they work with `touchControls` and do not break `isTouchDevice` detection.

## Git

- Development branch for this repo: `claude/gifted-tesla-ur0yvq`. Commit and push there; do not push to other branches without explicit permission.
- Do not open a pull request unless the user asks for one.
- Write commit messages in the imperative mood, with a short subject line and a body that explains the why when it is not obvious.
