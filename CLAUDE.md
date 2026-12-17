# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this project is

**Sky Fighter** — a single-file, browser-based vertical shoot-'em-up in the style of Raiden. The entire game (HTML, CSS, and JavaScript) lives in `index.html`. There is no build step, no bundler, no package manager, and no runtime dependencies.

- `index.html` — the full game (~1,670 lines). Inline `<style>` at roughly lines 10–361, markup at 362–421, and one IIFE-wrapped `<script>` starting at line 422.
- `README.md` — a stub. Only the project title and a stray timestamp line; no setup instructions.

## Running it

Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`). There is nothing to install or compile.

## Code layout inside `index.html`

The script is one `(function () { 'use strict'; ... })();` closure. Notable sections, in source order:

| Area | Key identifiers |
|---|---|
| DOM refs | `canvas`, `ctx`, `overlay`, `scoreEl`, `multEl`, `heartsEl`, `bombsEl`, `weaponNameEl`, `bossBarWrap` |
| Persistence | `STORAGE_BEST`, `STORAGE_MUTE`, `STORAGE_DIFF`, `STORAGE_REDUCED` (`localStorage` keys prefixed `skyfighter.`) |
| Tuning data | `DIFFICULTIES`, `KILLS_PER_STAGE` (18), `THEMES` (6 stage palettes), `ENEMY_TYPES`, `BOSSES` (6 boss designs), `BOSS_PATTERNS` (attack patterns per boss) |
| Audio | `ensureAudio`, `beep`, `noiseBurst`, `sfx.*` — synthesized with the Web Audio API, no audio files |
| Input | keyboard handlers, joystick/touch controls, mouse on canvas |
| Game state | `resetGame`, `update(dt)`, `applyPowerUp`, `useBomb`, `fireWeapon`, `loseLife`, `endGame`, `togglePause` |
| Rendering | `draw()`, `drawPlane`, `drawBossShip`, `drawClouds` — all canvas 2D primitives |
| Loop | `loop(now)` — `requestAnimationFrame`, `dt` clamped to 0.05 s |

Canvas base resolution is **480 × 720** (`BASE_W`, `BASE_H`); `resize()` scales it to the viewport.

## Game rules (for reference when changing behavior)

- **Difficulties** (`easy` / `normal` / `hard`) set spawn rate, enemy speed, enemy fire chance, starting lives, starting bombs, and boss HP multiplier.
- **Stages**: killing `KILLS_PER_STAGE` (18) enemies triggers a boss (`spawnBoss`). The boss design is `BOSSES[(stage - 1) % 6]`, and `THEMES` supplies the stage background palettes.
- **Enemies**: `grunt`, `interceptor` (fast, weaving), `tank` (4 HP, minimum stage 2).
- **Weapons**: `vulcan` and `laser`. Power-up `weapon` increases level 1→3, then toggles to the other weapon and resets to level 1.
- **Power-ups**: `life`, `bomb`, `weapon`.
- **Bombs**: `X`, `Shift`, or the on-screen bomb button (`useBomb`). Clears all enemy bullets, destroys every on-screen enemy (5 pts each), and deals 24 damage to the boss.
- **Score**: each kill adds `base × multiplier` (`addScore`). The multiplier is `1 + min(9, floor(chain / 5))`, so it caps at 10×. The chain resets via `breakChain` when its 2.2 s timer lapses.

## Controls

- Keyboard: arrow keys or WASD to move, `Space` to fire, `X` or `Shift` for bomb, `P` or `Esc` to pause.
- Touch: left-side joystick zone (`moveZone`), right-side fire (`fireBtn`) and bomb (`bombBtn`) buttons.
- Mouse: moving over the canvas steers the ship toward the pointer; pressing the mouse button fires.

## Conventions

- Keep everything in `index.html` unless there is a clear reason to split it. The single-file, no-build design is intentional.
- Do not add build tooling, a package manager, or external CDN dependencies without asking.
- Tuning values live in the constant tables near the top of the script (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`). Prefer changing those over hardcoding numbers in update/draw logic.
- Preserve the `prefers-reduced-motion` handling (`reducedMotion`) when adding screen effects like shake or flash.
- Preserve mobile behavior: `touch-action: none`, safe-area insets, and phone-width layout.
- Sound effects are synthesized; do not introduce audio file assets without discussion.

## Verifying changes

There is no test suite or linter. To verify a change:

1. Open `index.html` in a browser and check the browser console for errors.
2. Play through at least one stage transition and one boss fight after changes to combat, spawning, or boss logic.
3. Check the layout at a narrow (phone) viewport after changes to CSS or HUD.

## Git

- Default development branch for this work: `claude/gifted-tesla-9u4hsn`.
- Do not open pull requests unless explicitly asked.
