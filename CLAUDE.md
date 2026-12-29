# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

Google_4 is a single-page browser game, **Sky Fighter**: a Raiden-style vertical shoot-'em-up. There is no build system, no package manager, and no test suite. The entire game is one self-contained file:

- `index.html` (~1,670 lines) — markup, CSS in a `<style>` block, and all game logic in one inline `<script>` IIFE.
- `README.md` — minimal project title only.

Open `index.html` directly in a browser to play. Nothing needs to be installed.

## Layout of `index.html`

1. **`<head>`** — meta tags, an inline SVG favicon, and the `<style>` block (dark theme, `#container`, HUD, boss bar, touch controls, overlay).
2. **`<body>` markup** — `#container` holds `#gameCanvas`, `#vignette`, `#flash`, `#hud` (score/hearts/bombs), `#bossBarWrap`, `#comboPop`, `#stageBanner`, `#topBar` (mute/motion/pause buttons), `#touchControls` (joystick + fire/bomb), `#overlay` (title/game-over card with difficulty buttons and stats).
3. **Single `<script>` IIFE**, roughly in this order:
   - Constants: `STORAGE_*` keys, `DIFFICULTIES`, `KILLS_PER_STAGE` (18), `THEMES` (6 stage palettes, cycled by stage), `ENEMY_TYPES` (`grunt`, `interceptor`, `tank`), `BOSSES` (6 bosses, one per stage), `BOSS_PATTERNS` (per-boss bullet-pattern functions).
   - Persistence: best score, mute, difficulty, and reduced-motion preference via `localStorage`.
   - Adaptive quality: `trackPerf(dt)` lowers `quality` (0 full / 1 medium / 2 low) when frame times are poor.
   - Audio: lazily created `AudioContext` (`ensureAudio`), `beep()` and `noiseBurst()` synth helpers, and a `sfx` table.
   - UI helpers: hearts/bombs rendering, combo pop, stage banner, screen shake, screen-reader announcements (`announce`).
   - Input: keyboard (`keys` map), touch joystick and buttons, and mouse-to-canvas aiming.
   - Game state and loop: `resetGame()`, `update(dt)`, `draw()`, `loop(now)`, plus `togglePause`, `loseLife`, `endGame`.
   - Drawing: `drawPlane`, `drawBossShip`, `drawClouds`, explosions, and power-up sprites.
   - Spawning and weapons: `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, `fireWeapon`, boss attack helpers (`fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`, `fireCross`, `fireHomingSeeded`, `fireDoubleRing`).

## Controls

| Action | Keyboard | Touch |
|---|---|---|
| Move | Arrow keys or A/D | Left-side joystick |
| Fire | Space (hold) | Fire button (hold) |
| Bomb | X or Shift | Bomb button |
| Pause | P or Escape | Pause button |
| Aim | — | Mouse position over canvas |

## Game mechanics (quick reference)

- **Difficulty** (`DIFFICULTIES`): easy / normal / hard change spawn rate, enemy speed, enemy fire chance, starting lives, starting bombs, and boss HP multiplier.
- **Stages**: each stage ends after 18 kills and spawns a boss. Stage number selects the theme and boss (wraps via modulo over the 6 entries).
- **Enemies**: `grunt` (stage 1+), `interceptor` (weaving, stage 1+), `tank` (4 HP, stage 2+).
- **Power-ups**: `life`, `bomb`, and `weapon`. Weapon power-ups toggle between `vulcan` and `laser`.
- **Chain/combo**: kills build a chain that raises the score multiplier; the chain breaks when its timer runs out or the player is hit.
- **Persistence**: best score and settings are stored in `localStorage` under `skyfighter.*` keys. Changing these keys will reset players' saved data.

## Conventions

- Keep the game as a single self-contained HTML file unless the user asks for a restructure. Do not introduce a build step, bundler, or external dependencies without asking.
- Keep code inside the existing IIFE; do not add new globals.
- Match the existing style: 2-space indentation, `const`/`let`, single quotes in JS, and short helper functions.
- Keep `localStorage` key names stable (`skyfighter.*`); they are user-visible state.
- Preserve accessibility hooks when editing UI: `aria-live` announcements via `announce()`, the reduced-motion toggle, and keyboard controls.
- Preserve touch support. Any new control needs both keyboard and touch paths.

## Working on the code

- There are no automated tests or linters configured. Verify changes by opening `index.html` in a browser (or a headless browser) and playing through the affected path: start, fire, take a hit, use a bomb, clear a stage, and fight a boss.
- When a change affects balance, check all three difficulties.
- Visual or audio changes should be checked with reduced motion both on and off.
- Commit messages and PRs: follow the attribution requirements given in the session instructions; do not add attribution lines beyond those.

## Git

- Default branch work happens on the feature branch for the session. Do not push to other branches without explicit permission.
- Do not create pull requests unless the user asks for one.
