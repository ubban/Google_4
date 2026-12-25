# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

`Google_4` is a small, dependency-free browser game called **Sky Fighter**: a Raiden-style vertical shoot-'em-up rendered on a `<canvas>`. The whole game lives in one file.

| File | Purpose |
| --- | --- |
| `index.html` | The entire game: CSS, markup, and one inline `<script>` (~1,670 lines). |
| `README.md` | Placeholder README. |

There is no build step, no package manager, no bundler, no test suite, and no CI configuration. Do not add any of these unless the user asks.

## Running the game

- Open `index.html` directly in a browser, or serve the directory with any static server.
- Nothing needs to be installed.
- For visual or behavioral checks, Playwright with the pre-installed Chromium works well. Load `file:///.../index.html`, click `#startBtn`, and drive input with the keyboard or with mouse events on `#gameCanvas`.

## Architecture of `index.html`

### Markup and styling
- `<style>` (approx. lines 10–359) holds all CSS. Layout is a centered `#container` that letterboxes the canvas to a fixed logical resolution.
- The body (approx. lines 361–421) contains:
  - `#gameCanvas`: the only rendered game surface.
  - `#hud`: score, best, multiplier, weapon label and level, hearts, bombs.
  - `#bossBarWrap`: boss name and health bar, shown during boss fights.
  - `#comboPop`, `#stageBanner`: transient text overlays.
  - `#topBar`: mute, reduced-motion, and pause buttons.
  - `#srLive`: an `aria-live` region used by `announce()` for screen readers.
  - `#touchControls`: virtual joystick (`#moveZone`, `#joystickBase`) plus FIRE and BOMB buttons for touch devices.
  - `#overlay` / `#overlayCard`: title, difficulty picker, end-of-game stats, and the Start button.

### Script
The script is a single IIFE with `'use strict'`. Nothing is exported and no globals are added, so keep new code inside that IIFE.

Major sections, in file order:

1. **Setup and DOM refs**: `const` references to every element by id.
2. **Persistence**: `localStorage` keys (below).
3. **Audio**: a lazily created `AudioContext` (`ensureAudio`), helpers `beep` and `noiseBurst`, and an `sfx` object of named sound effects. Audio can only start after a user gesture, so `ensureAudio()` is called from the start, fire, and bomb handlers.
4. **Feedback helpers**: hearts and bombs rendering, `flashHit`, `flashBomb`, combo pop, stage banner, and `screenShake`.
5. **Config tables**:
   - `DIFFICULTIES`: `easy` / `normal` / `hard`. Each entry sets spawn rates, enemy speed, shoot chance, starting lives and bombs, and boss HP multiplier.
   - `KILLS_PER_STAGE` (18).
   - `THEMES`: six sky palettes, cycled by stage.
   - `ENEMY_TYPES`: `grunt`, `interceptor` (weaving), and `tank` (4 HP, unlocks at stage 2).
   - `BOSSES`: six bosses, each with its own colors and HP multiplier.
6. **Input**: keyboard (`keys` map keyed by `KeyboardEvent.code`), touch joystick and buttons, and mouse steering and firing on the canvas.
7. **Game state**: `score`, `lives`, `bombCount`, `stage`, `kills`, `chain` / `multiplier`, and the `player`, `enemies`, `bullets`, `enemyBullets`, and `powerUps` arrays.
8. **Entities and spawning**: `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, `spawnExplosion`.
9. **Weapons**: `fireWeapon` (Vulcan and Laser, each with levels 1–3). Boss attacks are a list of functions in `BOSS_PATTERNS` that call shared helpers such as `fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`, `fireCross`, `fireHomingSeeded`, and `fireDoubleRing`.
10. **Update**: `update(dt)` moves entities, runs collisions (`rectsOverlap`), resolves chain and score, and handles bombs, power-ups, and deaths.
11. **Boss and game flow**: `updateBoss`, `killBoss`, `loseLife`, `endGame`, `togglePause`, `resetGame`.
12. **Render**: `draw()` paints the background themes, clouds, entities, and HUD effects. `drawPlane` and `drawBossShip` build the sprites from primitives. No image assets are used.
13. **Main loop**: `loop(now)` is a `requestAnimationFrame` loop. Delta time is clamped to 50 ms. `trackPerf` adjusts the `quality` level (0 full, 1 medium, 2 low) based on frame timing. Update and draw run only while `running && !paused`.

### Persistence keys (`localStorage`)

| Key | Meaning |
| --- | --- |
| `skyfighter.bestScore` | Highest score achieved. |
| `skyfighter.muted` | `'1'` when audio is muted. |
| `skyfighter.difficulty` | `easy`, `normal`, or `hard`. |
| `skyfighter.reducedMotion` | Reduced-motion preference. Defaults to the OS `prefers-reduced-motion` setting until the user changes it. |

Changing or renaming these keys resets player data, so treat them as a stable interface.

### Controls (for reference when testing)
- Keyboard: arrows or WASD to move, Space to fire, X or Shift for a bomb, P or Esc to pause.
- Mouse: move the pointer to steer, hold to fire, click the canvas to fire.
- Touch: drag in the left zone for the joystick, tap FIRE and BOMB.

## Conventions

- **Single file.** Keep the game in `index.html`. Do not split out JS or CSS files unless the user asks.
- **Vanilla JS and CSS only.** No frameworks, no CDN dependencies, no network requests. The game is offline-capable and the current code makes no `fetch` calls. Keep it that way.
- **Drawn graphics.** Sprites are drawn with canvas primitives. Do not introduce image or audio asset files without asking.
- **Naming.** `camelCase` for functions and variables, `UPPER_SNAKE_CASE` for config constants, and `STORAGE_*` for `localStorage` keys.
- **Frame-rate independence.** Movement and timers use `dt` in seconds. Use `dt`, not frame counts, for any new timed behavior.
- **Accessibility.** Respect the reduced-motion setting for shake, flash, and pulse effects. Announce important state changes through `announce()`. Keep new controls keyboard-operable and labeled.
- **Mobile.** Any new control must work with touch, and the layout must still fit the letterboxed container.

## Verifying changes

There is no automated test suite. Before reporting a change as working:

1. Open the game in a browser, or load it with Playwright, and confirm there are no console errors.
2. Start a game on each difficulty and confirm HUD values update.
3. Exercise the code path you changed. For gameplay changes, run long enough to reach the affected stage or boss.
4. If the change touches visuals, take a screenshot and check it.

If you cannot run the game in a browser, say so explicitly and limit your claims to what you verified by reading the code.

## Git workflow

- Develop on the branch specified for this session (currently `claude/gifted-tesla-beqd6m`). Do not push to `main` without explicit permission.
- Do not open a pull request unless the user asks for one.
- Keep commits focused. Write messages that describe the gameplay or code change, not the process.
