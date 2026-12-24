# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a single-page HTML5 canvas game called **Sky Fighter**, a Raiden-style vertical shoot-'em-up.

- Everything lives in one file: `index.html` (inline `<style>`, markup, and one `<script>` IIFE, ~1,670 lines).
- No build step, no package manager, no dependencies, no test suite. Open the file in a browser to play.
- `README.md` is a placeholder and contains no setup instructions.

## Repository layout

| Path         | Purpose                                              |
|--------------|------------------------------------------------------|
| `index.html` | The entire game: markup, CSS, and JavaScript         |
| `README.md`  | Minimal project title                                |
| `CLAUDE.md`  | This file                                            |

## Code structure of `index.html`

Roughly in order of appearance:

1. **`<style>`** (about lines 10–362): HUD pills, glassmorphic overlay card, touch controls, boss health bar, reduced-motion and vignette/flash styles. The `.reduced-motion` body class disables flashing and pulsing animations.
2. **Markup** (about lines 363–421): `#gameCanvas`, HUD (score, best, multiplier, weapon, hearts, bombs), overlay with difficulty buttons, touch joystick and fire/bomb buttons, top bar (mute, motion, pause), and an `aria-live` region (`#srLive`).
3. **Script** (starts at line 422, wrapped in an IIFE with `'use strict'`):
   - **Config constants**: `DIFFICULTIES` (easy/normal/hard), `KILLS_PER_STAGE` (18), `THEMES` (6 stage backdrops), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (6 designs, cycled by stage), `BOSS_PATTERNS` (bullet-pattern generators).
   - **Persistence**: `localStorage` keys `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`.
   - **Audio**: a small synthesized engine (`ensureAudio`, `beep`, `noiseBurst`) routed through a compressor. Audio is created lazily on first user gesture.
   - **Adaptive performance**: `trackPerf` samples frame times and steps `quality` between 0 (full), 1 (medium), and 2 (low). Higher levels reduce particles and skip shadow-blur glow.
   - **Input**: keyboard (`keys[e.code]`), mouse steering and fire on the canvas, and a touch joystick.
   - **Game state**: `resetGame`, `update(dt)`, `updateBoss`, `killBoss`, `loseLife`, `endGame`, `togglePause`.
   - **Rendering**: `draw()`, `drawPlane`, `drawBossShip`, `drawClouds`, and the `loop(now)` requestAnimationFrame driver.

## Controls

| Action      | Keyboard                         | Pointer / touch                 |
|-------------|----------------------------------|---------------------------------|
| Move        | Arrow keys or WASD               | Mouse glides the plane (capped at 1.7x speed); touch joystick |
| Fire        | Space (hold)                     | Hold mouse button; touch fire button |
| Bomb        | X or Shift                       | Bomb button                     |
| Pause       | P or Escape                      | Pause button                    |

Keyboard and joystick input take priority over mouse steering when active.

## Gameplay model (for reference when changing balance)

- **Weapons**: Vulcan and Laser, each with 3 power levels. Weapon power-ups raise the level.
- **Bombs**: limited per run (2 on normal, 3 on easy). They clear the screen and damage bosses.
- **Lives**: 3 on normal and hard, 4 on easy.
- **Stages**: every `KILLS_PER_STAGE` kills advances the stage, which changes the theme and boss. Bosses cycle through the 6-design roster.
- **Score**: base points per enemy type, multiplied by a kill-chain multiplier (`breakChain` resets it).

## Conventions

- Keep the game as a single self-contained HTML file unless the user asks for a split. Do not add a bundler or dependencies without asking.
- Match the existing style: 2-space indentation, `const` and `let` (no `var`), small named functions, and comments that mark sections with `// ---------- Name ----------`.
- Put tunable numbers in the config constants (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`) rather than inline in logic.
- Any new visual effect should respect `reducedMotion` and the `quality` tier. Any new sound should go through the existing `beep`/`noiseBurst` helpers and honor `muted`.
- Any new user-facing state change worth hearing should also go through `announce()` for screen readers.
- Do not introduce external network requests, analytics, or external assets.

## Verification

There are no automated tests. To verify a change:

1. Open `index.html` in a browser, or serve the directory with any static file server.
2. Use a headless Playwright run (Chromium is available in the cloud environment; see the environment notes) to exercise the affected path. Useful checks:
   - Firing and collisions, and weapon pickups.
   - Boss spawn, attack patterns, death, and stage advance.
   - All three difficulties, with mute, reduced motion, bomb, and pause toggled.
3. Confirm there are no console errors before reporting success.

## Git workflow

- Development branch for this session: `claude/gifted-tesla-tfx7mb`. Push there with `git push -u origin <branch>`.
- Commit messages should describe the gameplay or code change in the imperative mood, with a short body where the change is non-trivial.
- Do not create pull requests unless the user explicitly asks.
