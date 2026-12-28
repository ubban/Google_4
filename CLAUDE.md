# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo is a single-page browser game, **Sky Fighter**: a Raiden-style vertical shoot-'em-up.

- The entire game lives in `index.html`: markup, CSS (`<style>`, roughly lines 10–362), and one inline IIFE in `<script>` (roughly lines 422–1668).
- There is no build step, package manager, test suite, or bundler. Open `index.html` in a browser, or serve the directory with any static server, to run it.
- `README.md` is a placeholder and carries no setup instructions.

## Layout of `index.html`

- **Markup**: a `<canvas id="gameCanvas">`, an HUD (score, best, multiplier, weapon, hearts, bombs), the start/pause overlay, touch controls (`#touchControls`, `#moveZone`, `#fireBtn`, `#bombBtn`), and a hidden `aria-live` region (`#srLive`) for screen-reader announcements.
- **Constants** (near the top of the script): `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES` (background palettes cycled per stage), `ENEMY_TYPES` (grunt, interceptor, tank), and `BOSSES` (six bosses, each with a `hpMul`).
- **Boss attacks**: `BOSS_PATTERNS` and the `fire*` helpers.
- **Game loop**: `update(dt)` for logic, `draw()` for rendering, and `loop(now)` driven by `requestAnimationFrame`. `dt` is clamped to 50 ms.
- **Audio**: a Web Audio `sfx` object built from `beep` and `noiseBurst`. `ensureAudio()` must run from a user gesture before sound plays.
- **Adaptive quality**: `trackPerf` watches frame times and steps `quality` between 0 (full), 1 (medium), and 2 (low).

## Persistence

`localStorage` keys, all prefixed `skyfighter.`:

| Key | Meaning |
| --- | --- |
| `skyfighter.bestScore` | High score |
| `skyfighter.muted` | `'1'` when muted |
| `skyfighter.difficulty` | `easy`, `normal`, or `hard` |
| `skyfighter.reducedMotion` | `'1'` or `'0'`. If unset, falls back to `prefers-reduced-motion` |

If you rename or remove a key, keep the existing data readable or document the migration.

## Controls (keep in sync with `#controlsHint`)

- Mouse: move to steer, click to fire.
- Arrows or WASD: move. Space: fire.
- X or Shift: bomb.
- P or Esc: pause.
- Touch: drag left to fly, tap FIRE, tap BOMB.

If you change a binding, update the `#controlsHint` text and the keydown handler together.

## Working conventions

- Keep the game self-contained in `index.html` unless the user asks for a split. Do not add a build system or dependencies without a clear reason.
- Preserve the IIFE and `'use strict'` wrapper. Game state is module-local, so do not leak globals.
- Keep the accessibility hooks working: announce important state changes through `announce()`, and respect the reduced-motion setting when adding screen shake, flashes, or particles.
- Performance matters: the loop runs every frame. Check `quality` before adding expensive per-frame effects, and avoid allocations in hot paths where practical.
- Test changes by loading the page in a browser (desktop and a narrow touch viewport), playing through at least one stage transition and one boss, and checking the console for errors.
- Commit messages should be short and imperative, for example `Add Sky Fighter: ...` or `Fix boss pattern timing`.
