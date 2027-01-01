# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

`Google_4` is a small static web project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-'em-up rendered on a single HTML5 canvas. There is no build step, no package manager, and no test suite.

## Files

| Path | Purpose |
| --- | --- |
| `index.html` | The entire game: inline `<style>`, markup, and one inline `<script>` IIFE (~1,670 lines). |
| `README.md` | Placeholder one-line readme. |
| `CLAUDE.md` | This file. |

## Running it

Open `index.html` directly in a browser. No server, install, or build is needed. Keep it that way unless the user asks otherwise.

## Architecture of `index.html`

- **Markup/CSS**: HUD elements (score, best, multiplier, weapon name/level, hearts, bombs, boss bar, combo/stage banners), an overlay for the title/pause/game-over screens, and touch controls (`#touchControls`, joystick, FIRE, BOMB). All styling lives in the `<style>` block near the top.
- **Script**: a single `(function () { 'use strict'; ... })()` wrapper. Everything is private to the IIFE; there are no globals to preserve.
- **Game loop**: `requestAnimationFrame(loop)` → `update(dt)` then `draw()`. `dt` is clamped to 50 ms. Pause skips both.
- **Adaptive quality**: `trackPerf` averages the last 45 frame times and steps a `quality` level (0 full, 1 medium, 2 low) to keep the frame rate up.
- **Difficulty**: `DIFFICULTIES` (easy / normal / hard) controls spawn rate, enemy speed, shot chance, starting lives and bombs, and boss HP multiplier.
- **Content tables**: `THEMES` (six stage backgrounds, cycled per stage), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six bosses, indexed by `(stage - 1) % 6`), and `BOSS_PATTERNS` (bullet patterns selected by boss design index in `updateBoss`).
- **Progression**: `KILLS_PER_STAGE` (18) kills advance the stage. Kills build a combo chain (`addScore`, `breakChain`) that raises the score multiplier.
- **Power-ups** (`maybeSpawnPowerUp`, `applyPowerUp`): `life`, `bomb`, and `weapon`. Weapon power-ups raise the player's weapon level (max 3). The `vulcan` weapon fires a wider spread at higher levels.
- **Bombs** (`useBomb`): cleared by X, Shift, or the BOMB button.
- **Audio**: Web Audio synthesis only (`beep`, `noiseBurst`, and the `sfx` object). No audio files. `ensureAudio()` must run from a user gesture before sound plays. Mute state persists.
- **Persistence**: `localStorage` keys under the `skyfighter.*` prefix: `bestScore`, `muted`, `difficulty`, `reducedMotion`. Keep these names stable so saved data still loads.
- **Accessibility**: `announce()` writes to the `#srLive` live region. `prefers-reduced-motion` is respected and can be toggled in the UI (`motionBtn`). When reduced motion is on, screen shake is damped (`screenShake`) and hit/bomb flashes are suppressed.

## Controls (keep the on-screen hint in sync)

- Mouse: move to steer, click to fire. Arrows / WASD: move. Space: fire.
- X or Shift: bomb. P or Esc: pause.
- Touch: drag left side to fly, tap FIRE, tap BOMB.

The controls hint is the `#controlsHint` paragraph. Update it whenever a binding changes.

## Conventions

- Keep the game in one self-contained file unless the user asks for a split. The no-build, open-in-browser property is intentional.
- Use the existing style: `const` by default, `let` for mutable state, arrow functions for callbacks, and small named helper functions grouped in the same comment-headed sections (`// ---------- Section ----------`).
- Game numbers live in the tables at the top of the script (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`). Prefer tuning those over hard-coding values in logic.
- Do not add external dependencies, CDNs, or network calls.
- Preserve the `'use strict'` IIFE and do not introduce globals.

## Verifying changes

There is no automated test suite. To check a change:

1. Open `index.html` in a browser (or use a headless Chromium via Playwright) and confirm there are no console errors.
2. Start a game, then check movement, firing, a bomb, a pause/resume, and game over.
3. Check touch controls with a touch-emulated viewport if the change touches input or layout.

## Git

- Develop on the branch the session names; do not push to other branches without permission.
- Commit messages: short imperative subject line describing the change.
