# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

**Sky Fighter** is a single-file, Raiden-style vertical shoot-'em-up that runs in the browser.

- Everything lives in `index.html`: inline `<style>`, markup for the HUD/overlays/touch controls, and one inline `<script>` wrapped in an IIFE (`'use strict'`).
- No build step, no package manager, no dependencies, no test suite. Open the file in a browser (or serve the directory statically) to run it.
- `README.md` is a placeholder; keep it minimal unless asked to expand it.

## Repository layout

```
index.html   # the entire game (HTML + CSS + JS)
README.md    # placeholder
CLAUDE.md    # this file
```

## Code map (inside `index.html`'s script)

- **Config tables**: `DIFFICULTIES` (spawn rate, enemy speed/fire chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE` (18), `THEMES` (six sky palettes, one per stage), `ENEMY_TYPES` (`grunt`, `interceptor`, `tank`), `BOSSES` (six bosses, cycled by stage).
- **Persistence**: `localStorage` keys `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`. Changing a key name or value format breaks saved player data; treat them as a public contract.
- **Audio**: Web Audio synthesis only (`beep`, `noiseBurst`, `ensureAudio`). No audio files.
- **Rendering**: 2D canvas, logical size `BASE_W × BASE_H` = 480×720, scaled by `resize()`. Drawing helpers: `drawPlane`, `drawBossShip`.
- **Game loop**: `update(dt)` drives spawning, collisions, and stage progression; `applyPowerUp`, `useBomb`, `fireWeapon`.
- **Bosses**: `spawnBoss`, `updateBoss`, `killBoss`, and the `BOSS_PATTERNS` bullet-pattern functions (`fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`, `fireCross`, `fireHomingSeeded`, `fireDoubleRing`).
- **Power-ups**: `life`, `bomb`, and `weapon` (toggles `vulcan` ⇄ `laser`).

## Controls

- Move: arrow keys or WASD. Fire: Space (hold). Bomb: X or Shift. Pause: P or Escape.
- Touch: left-side joystick zone, fire and bomb buttons.
- Mouse: move pointer over canvas to steer; mousedown on canvas fires.

## Conventions

- Keep the game self-contained in `index.html`. Do not introduce a build system, bundler, or external runtime dependencies unless the user asks.
- Preserve the existing style: 2-space indentation, single quotes in JS, `const`/`let`, small named helper functions, and the config-table pattern for tunable values.
- Prefer tuning through the existing config tables rather than hard-coding magic numbers in the loop.
- Keep accessibility hooks intact: the `srLive` live region announcements (`announce`), the reduced-motion toggle (`prefers-reduced-motion` respected), and touch-target sizing.
- Performance matters in the loop: avoid per-frame allocations where easy, and respect the existing `trackPerf` instrumentation.

## Verifying changes

There are no automated tests. To verify a change:

1. Open `index.html` in a browser (or run a static server in the repo root).
2. Play through at least one stage transition and one boss fight on the affected difficulty.
3. Check the HUD, the game-over overlay, and the localStorage persistence (best score, mute, difficulty, reduced motion).
4. Test touch controls if the change touches input or layout.

## Git

- Development branch for this work: `claude/gifted-tesla-0zozig`. Push with `git push -u origin <branch>`.
- Do not open pull requests unless the user explicitly asks.
- Do not commit secrets or local settings files.
