# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this project is

**Sky Fighter** is a Raiden-style vertical shoot-'em-up that runs entirely in the browser. The whole game is a single self-contained file, `index.html` (inline CSS, inline JavaScript, HTML5 `<canvas>`). `README.md` is a placeholder.

There is no build step, no package manager, no bundler, no test suite, and no linter configured. Do not add one unless asked.

## Running and verifying

- Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`).
- There are no automated tests. Verify changes by loading the page and playing: check the title overlay, each difficulty, weapon switching, bombs, stage transitions, the boss fight, pause, game over, and the high-score save.
- Check both desktop (keyboard + mouse) and touch layouts when touching input, HUD, or overlay code. Touch controls are hidden on desktop.
- Browser automation (Playwright with the pre-installed Chromium) works well for smoke-testing: load the page, press Start, and screenshot.

## Code layout inside `index.html`

- `<style>` (around lines 10–360): all styling, including HUD pills, overlay card, touch controls, boss bar, vignette/flash, and animations (`heartBeat`, and others). Theme colours for the UI also live here.
- `<body>` (around lines 362–420): DOM for the canvas, HUD (`#hud`, `#hearts`, `#bombs`, `#weaponStat`, `#multStat`), boss bar (`#bossBarWrap`), combo/stage popups, top-bar buttons (`#muteBtn`, `#motionBtn`, `#pauseBtn`), touch controls (`#touchControls`, `#joystickBase`, `#fireBtn`, `#bombBtn`), and the start/pause/game-over overlay (`#overlay`, `#overlayCard`, `#diffRow`, `#startBtn`).
- `<script>` (starts around line 422): a single IIFE holding all game state and logic. Sections, in order of appearance:
  - **Constants and config**: storage keys (`skyfighter.*`), `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES`, `ENEMY_TYPES`, `BOSSES`.
  - **Persisted state**: best score, mute, difficulty, and reduced-motion preference, loaded from `localStorage` at startup.
  - **Audio**: a lazily created `AudioContext` (`ensureAudio`) with `beep` / `noiseBurst` helpers and an `sfx` table. Audio is created only after a user gesture.
  - **UI helpers**: hearts and bomb rendering, hit flash, combo pops, stage banner, screen shake, and a screen-reader live region (`announce`).
  - **Input**: keyboard (`keys[e.code]`), mouse/pointer, and a virtual joystick plus FIRE/BOMB buttons for touch.
  - **Game logic**: `resetGame`, `spawnEnemy`, `spawnBoss`, `fireWeapon`, `useBomb`, `update(dt)`, `applyPowerUp`, boss attack patterns (`fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`, `fireCross`, `fireHomingSeeded`, `fireDoubleRing`), `updateBoss`, `killBoss`, `loseLife`, `endGame`, `togglePause`.
  - **Rendering**: `draw()` and helpers (`drawPlane`, `drawBossShip`, `drawClouds`). Drawing is done on a fixed logical resolution (`BASE_W` × `BASE_H` = 480 × 720) and scaled by `resize()`.
  - **Main loop**: `loop(now)` drives `update(dt)` and `draw()` via `requestAnimationFrame`. `dt` is in seconds and clamped to 0.05 s; `trackPerf` monitors frame time.

## Game rules worth knowing

- **Difficulties** (`DIFFICULTIES`): `easy`, `normal` (default), `hard`. They change spawn timing, enemy speed, enemy fire chance, starting lives, starting bombs, and boss HP multiplier. Spawn rate ramps up over time (`difficultyRamp`).
- **Stages**: after `KILLS_PER_STAGE` (18) kills in a stage, a boss warning is set and the boss spawns ~1.2 s later (`spawnBoss`, from `BOSSES`, each with its own `hpMul` and colours). Defeating the boss (`killBoss`) increments `stage`, resets `stageKills`, and shows a stage banner. The sky palette cycles through `THEMES` by `(stage - 1) % THEMES.length`.
- **Enemies**: `grunt` (1 HP), `interceptor` (fast, weaving, 1 HP, from stage 1), `tank` (4 HP, from stage 2).
- **Weapons**: `vulcan` (spread shot) and `laser` (piercing lanes), each with 3 levels. A weapon power-up raises the level until level 3, then toggles to the other weapon at level 1 (`applyPowerUp`). The HUD shows the current weapon and level.
- **Bombs**: limited per difficulty (`bombs` in `DIFFICULTIES`). A bomb clears all enemy bullets and enemies (awarding 5 points each) and deals 24 damage to the boss. Triggered by X, Shift, or the BOMB button.
- **Score**: base values per enemy type, multiplied by a kill-chain combo multiplier (`addScore`, `breakChain`). Taking damage breaks the chain.
- **Power-ups**: weapon upgrade/swap, bomb, extra life (`maybeSpawnPowerUp`, `applyPowerUp`).
- **Lives**: shown as hearts; at low health a pulsing vignette and heartbeat animation warn the player.

## Controls

- Keyboard: Arrows or WASD to move, Space to fire, X or Shift for bomb, P or Esc to pause.
- Mouse: move to steer, hold click to fire.
- Touch: drag in the left zone to fly the joystick, tap/hold FIRE, tap BOMB.
- The top bar has mute, reduced-motion toggle, and pause buttons.

## Persistence (localStorage)

All keys are prefixed `skyfighter.`:

| Key | Value |
| --- | --- |
| `skyfighter.bestScore` | number, high score |
| `skyfighter.muted` | `'1'` or `'0'` |
| `skyfighter.difficulty` | `'easy'` \| `'normal'` \| `'hard'` |
| `skyfighter.reducedMotion` | `'1'` or `'0'`; if unset, defaults to the OS `prefers-reduced-motion` setting |

If you rename or change the format of a key, handle existing saved values gracefully (fall back to defaults).

## Conventions

- Keep everything in `index.html` unless the user asks for a split. Don't introduce external dependencies, CDNs, or a build tool without asking.
- Keep the code inside the existing IIFE; don't leak globals.
- Follow the existing style: 2-space indentation, single quotes in JS, `const` for config tables, short helper functions.
- Game tuning numbers live in the config tables near the top of the script (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`) and in per-function constants. Prefer adjusting those over hard-coding new magic numbers.
- Respect reduced-motion: any new screen shake, flash, or pulse should check `reducedMotion`.
- Accessibility: announce important state changes through `announce()` (the `#srLive` live region), and keep button `title`/labels meaningful.
- Audio must stay gated behind a user gesture (`ensureAudio`) and respect `muted`.
- Keep the mobile layout working: the canvas is letterboxed to fit, and HUD/touch controls must not overlap gameplay-critical areas.

## Git

- Default development branch for this work: `claude/gifted-tesla-3hp5b6`.
- Commit messages are imperative and descriptive (see the existing `Add Sky Fighter: ...` commit for tone).
- Do not open pull requests unless explicitly asked.
