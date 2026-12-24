# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

`Google_4` is a small, single-page HTML5 game project. The whole game ("Sky Fighter", a Raiden-style vertical shoot-'em-up) lives in one file:

- `index.html` (~1,670 lines): inline `<style>`, markup, and one IIFE `<script>` containing all game logic, rendering, input, and audio.
- `README.md`: a one-line title. Nothing else is in the repo.

There is no build step, no package manager, no bundler, no test suite, and no dependencies. Do not add any unless the user asks.

## Running and verifying

- Open `index.html` directly in a browser, or serve the directory with any static server.
- Verification so far has been done headlessly with Playwright (pre-installed in the cloud environment; use `require('playwright')` and `chromium.launch()` with no extra options). Prior commits exercised firing, collisions, weapon pickups, boss patterns, stage advance, all three difficulties, mouse steering, and mute/reduced-motion/pause, and checked for console errors.
- For any gameplay change, run the page headlessly and confirm there are no console errors before committing.

## Code layout inside `index.html`

Everything is inside one `(function () { 'use strict'; ... })()` IIFE. Key areas, roughly in file order:

- **DOM references**: `const` lookups by element id at the top of the script. If you rename or remove an element id, update these lookups.
- **Persistence keys** (`localStorage`): `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`. Keep these names stable; changing them resets players' saved state.
- **Audio**: a synthesized engine (`ensureAudio`, `beep`, `noiseBurst`) with a master gain through a dynamics compressor and stereo panning via `panFor(x)`. Sounds are short layered sequences, not single tones.
- **Difficulty**: `DIFFICULTIES` table (`easy` / `normal` / `hard`) controls spawn rate, enemy speed, enemy fire chance, starting lives, starting bombs, and boss HP multiplier. Tune balance here rather than hard-coding numbers elsewhere.
- **Progression**: `KILLS_PER_STAGE` (18) kills trigger a boss; bosses cycle through a roster of designs by stage (`spawnBoss`, `updateBoss`, `killBoss`). Stages also cycle backdrop themes.
- **Enemies and bosses**: three enemy archetypes (`spawnEnemy`), and boss attack patterns (`fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`, `fireCross`, `fireHomingSeeded`, `fireDoubleRing`). Bosses telegraph before each attack so patterns read as fair.
- **Weapons and power-ups**: `fireWeapon` (Vulcan/Laser, 3 levels), `applyPowerUp`, `maybeSpawnPowerUp`. Bombs via `useBomb`.
- **Scoring**: `addScore`, with a kill-chain multiplier reset by `breakChain`.
- **Game state**: `resetGame`, `loseLife`, `endGame`, `togglePause`.
- **Adaptive quality**: `quality` (0 full, 1 medium, 2 low) is driven by `trackPerf(dt)`, a rolling frame-time monitor. It trims particle counts and disables `shadowBlur` glow when frames drop, and steps back up on recovery. Any new visual effect should respect `quality`.
- **Rendering**: `draw()`, plus helpers `drawPlane`, `drawBossShip`, `drawClouds`. Drawing happens on a 2D canvas each frame from `loop(now)` via `requestAnimationFrame`.
- **Input**: keyboard (`keys` map; arrows/WASD move, Space fires, `KeyX`/Shift bomb, `KeyP`/Escape pause), mouse (move glides the plane, capped at 1.7x speed; button fires; crosshair reticle), and touch (joystick in `moveZone`, `fireBtn`, `bombBtn`). Keyboard and touch take priority over mouse steering when active.
- **Accessibility**: a reduced-motion toggle (defaults to `prefers-reduced-motion`) dampens screen shake and disables flash/pulse animations. Life loss, boss defeats, and game over are announced through the `#srLive` aria-live region via `announce()`. Keep these in sync when you add new game events.

## Conventions

- Keep the game a single self-contained HTML file unless the user asks to split it. Do not introduce external CDNs or network requests.
- Match the existing style: 2-space indentation, `const`/`let`, arrow functions for callbacks, and helper functions declared inside the IIFE.
- Overlays and HUD elements sit at explicit `z-index` values. The top bar must stay above the start overlay so controls are clickable before a run starts. Check z-index when adding UI.
- Respect the reduced-motion setting and the `quality` tier for any new animation or particle effect.
- Do not add a `window.` global; keep state inside the IIFE.

## Git

- Develop on the branch assigned for the session (currently `claude/gifted-tesla-vkneag`). Do not push to other branches without explicit permission.
- Commit messages in this repo are descriptive and bulleted for larger changes. Co-author lines are added per the session's attribution rules.
- Do not open a pull request unless the user asks for one.
