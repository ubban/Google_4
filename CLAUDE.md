# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small, dependency-free web project. Its only real content is
**Sky Fighter**, a Raiden-style vertical shoot-'em-up rendered on an HTML5
`<canvas>`. The whole game lives in a single file, `index.html`
(~1,670 lines: inline `<style>` plus one inline `<script>` IIFE).

`README.md` is a placeholder (one heading, no setup instructions).

## Repository layout

```
.
├── index.html   # The entire game: markup, CSS, and JavaScript
├── README.md    # Placeholder heading only
└── CLAUDE.md    # This file
```

There is no `package.json`, no build step, no bundler, no test suite, and no
linter configuration. Nothing needs to be installed.

## Running and verifying

- Run it by opening `index.html` in a browser, or serve the directory with any
  static server (e.g. `python3 -m http.server`) and visit it.
- There are no automated tests. Verify changes by playing the game in a browser,
  covering at least: start, movement, firing, bombs, pause, a stage transition,
  a boss fight, game over, and restart.
- For mobile-facing changes, check the touch controls (joystick, fire, bomb) at a
  phone-sized viewport.

## Architecture of `index.html`

### Markup and styling
- `<style>` holds all CSS: HUD pills, hearts/bombs indicators, glassmorphic
  overlay card, combo/stage banners, boss health bar, vignette and hit-flash
  layers, and the `.reduced-motion` body class.
- The DOM contains: `#gameCanvas`, the HUD (`#score`, `#best`, `#mult`,
  `#weaponName`, `#weaponLvl`, `#hearts`, `#bombs`, `#bossBarWrap`), the overlay
  (`#overlay`, `#startBtn`, `#finalScore`, etc.), toolbar buttons (`#muteBtn`,
  `#motionBtn`, `#pauseBtn`), difficulty buttons (`.diffBtn`), and touch controls
  (`#touchControls`, `#moveZone`, `#fireBtn`, `#bombBtn`).
- `#srLive` is an ARIA live region; use the `announce(text)` helper to send
  screen-reader messages.

### Script (`<script>` IIFE)
The script is wrapped in `(function () { 'use strict'; ... })()`. Nothing is
exported to `window`; keep new code inside the IIFE.

Main sections, roughly in file order:

| Section | Purpose |
| --- | --- |
| Constants | `STORAGE_*` localStorage keys, `DIFFICULTIES`, `KILLS_PER_STAGE = 18`, `THEMES` (6 stage palettes), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (6 bosses) |
| Persistence | Best score, mute, difficulty, and reduced-motion preference in `localStorage` under the `skyfighter.*` prefix |
| Adaptive quality | `trackPerf(dt)` samples the last 45 frame times and steps `quality` 0–2 (full/medium/low) |
| Audio | Lazy `ensureAudio()` on first user gesture; `beep()` and `noiseBurst()` synthesize all sound effects (WebAudio, no asset files); `sfx.*` helpers |
| HUD helpers | `renderHearts`, `renderBombs`, `flashHit`, `flashBomb`, `showComboPop`, `showStageBanner`, `screenShake` |
| Input | Keyboard (`keys[]` by `e.code`), touch joystick + buttons, mouse-follow on canvas, `firing` flag for held fire |
| Game state | `resetGame()` builds `player`, `bullets`, `enemies`, `boss`, `powerUps`, etc. |
| Rendering | `drawPlane`, `drawBossShip`, `drawClouds`, `draw()`; `loop(now)` drives `update(dt)` then `draw()` via `requestAnimationFrame` |
| Spawning | `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, `spawnExplosion` |
| Scoring | `addScore`, kill-chain multiplier (`chainTimer`, `breakChain`) |
| Weapons and bombs | `fireWeapon()` (Vulcan or Laser, 3 power levels), `useBomb()` (clears the screen, damages bosses), `applyPowerUp()` |
| Boss patterns | `BOSS_PATTERNS` and helpers (`fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`, `fireCross`, `fireHomingSeeded`, `fireDoubleRing`); `updateBoss`, `killBoss` |
| Lifecycle | `loseLife`, `endGame`, `togglePause` (`P` or `Escape`), start button handler |

### Game rules worth knowing before editing
- **Controls:** move with arrows or WASD, or drag/mouse-follow; fire with
  Space (held) or the fire button; bomb via the bomb button; pause with `P`/`Escape`.
- **Difficulty** (`DIFFICULTIES`) sets spawn rate, enemy speed, enemy fire
  chance, starting lives, starting bombs, and boss HP multiplier.
- **Stages:** every `KILLS_PER_STAGE` (18) kills triggers a boss; stage index
  selects `THEMES[(stage - 1) % THEMES.length]` and `BOSSES`.
- **Enemies:** `tank` unlocks at stage 2; `grunt` and `interceptor` from stage 1.
- **Power-ups** include weapon level/type toggle (Vulcan ↔ Laser), bombs, and
  extra life.
- **Persistence:** best score and settings survive reloads via `localStorage`.
  Clearing the `skyfighter.*` keys resets them.

## Conventions

- Keep everything in `index.html` unless the user asks for a split. Do not add a
  build step, framework, or dependency without an explicit request.
- Match the existing style: 2-space indentation, `const`/`let`, arrow functions
  for callbacks, single quotes in JS, and the section comment banners
  (`// ---------- Name ----------`).
- Use `dt` (seconds since last frame) for all time-based motion so behavior is
  frame-rate independent.
- Respect the `reducedMotion` setting for new screen shake, flashes, or
  particle-heavy effects, and the `quality` level for expensive draw work.
- Any new user-facing status change should also call `announce()` so it reaches
  screen readers.
- Keep new sounds procedural (`beep`/`noiseBurst`); the project ships no audio
  files.

## Git workflow

- Development branch for this task: `claude/gifted-tesla-7ui3fs`.
- Commit messages: short imperative summary line, followed by a body that
  explains the change when it is non-trivial.
- Do not open pull requests unless the user explicitly asks.
