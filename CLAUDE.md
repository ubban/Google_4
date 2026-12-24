# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small static web project. Its only real content is **Sky Fighter**, a
Raiden-style vertical shoot-'em-up rendered on an HTML5 `<canvas>`.

| File | Purpose |
|------|---------|
| `index.html` | The entire game: markup, CSS (`<style>`), and JavaScript (one IIFE `<script>`). ~1,670 lines. |
| `README.md` | Placeholder readme (title only). |
| `CLAUDE.md` | This file. |

There is no build step, no package manager, no bundler, no test suite, and no server
code. The game runs by opening `index.html` in a browser.

## Commands

- **Run:** open `index.html` directly in a browser, or serve the directory with any static
  server (e.g. `python3 -m http.server` and visit `http://localhost:8000`).
- **Build / lint / test:** none configured. Verify changes by running the game and playing
  through the affected feature. Headless Playwright (`require('playwright')`, Chromium at
  `/opt/pw-browsers/chromium` in the cloud environment) has been used for past QA runs and
  is a good fit for scripted checks: firing, collisions, boss patterns, stage advance, and
  console errors.

## Architecture of `index.html`

The file is organized top to bottom as: `<head>` meta + `<style>` → `#container` markup →
one `<script>` IIFE. Keep all game code inside that IIFE; nothing is exported to `window`.

### Markup (DOM IDs the script depends on)

- Canvas: `#gameCanvas`; effects overlays: `#vignette` (low-health pulse), `#flash` (hit flash).
- HUD: `#hud` (`#score`, `#best`, `#mult`, `#weaponName`, `#weaponLvl`, `#hearts`, `#bombs`),
  boss bar `#bossBarWrap` / `#bossBarFill` / `#bossName`, pops `#comboPop` and `#stageBanner`.
- Top bar: `#muteBtn`, `#motionBtn`, `#pauseBtn`.
- Touch: `#touchControls` with `#moveZone` (virtual joystick), `#fireBtn`, `#bombBtn`.
- Start/game-over: `#overlay` / `#overlayCard`, `#startBtn`, `#statsRow`, `#diffRow` with
  `.diffBtn[data-diff]`, `#controlsHint`.
- Accessibility: `#srLive` is an `aria-live` region used by `announce()`.

If you rename or remove any of these IDs, update the `getElementById` / `querySelector` calls
in the script at the same time.

### Constants (top of the IIFE)

- `BASE_W = 480`, `BASE_H = 720` — logical play-field size; `resize()` scales the canvas to fit.
- `DIFFICULTIES` — `easy` / `normal` / `hard`, each with `spawnBase`, `spawnMin`, `enemySpeed`,
  `enemyShootChance`, `lives`, `bombs`, `bossHpMul`.
- `KILLS_PER_STAGE = 18` — kills needed to advance a stage.
- `THEMES` — six stage backdrops (sky gradient, cloud/sun tints, name). Cycled by stage.
- `ENEMY_TYPES` — `grunt`, `interceptor` (weaving), `tank` (4 HP). Each has `minStage`.
- `BOSSES` — six boss designs (VANGUARD, BEHEMOTH, SPECTER, DREADNOUGHT, WRAITH, TITAN) with
  colors and `hpMul`. Cycled by stage. Their attack sets live in `BOSS_PATTERNS`.

### Persistence

`localStorage` keys (all prefixed `skyfighter.`):

- `skyfighter.bestScore`
- `skyfighter.muted` (`'1'` / `'0'`)
- `skyfighter.difficulty` (`easy` / `normal` / `hard`)
- `skyfighter.reducedMotion` (`'1'` / `'0'`; defaults to the OS `prefers-reduced-motion` setting
  when unset)

Keep the prefix convention when you add new keys. The script reads these at startup and writes
them on change.

### Main systems (function names to search for)

- **Game state & lifecycle:** `resetGame()`, `endGame()`, `loseLife()`, `togglePause()`,
  `startBtn` click handler, `loop(now)` (requestAnimationFrame; `dt` clamped to 0.05 s).
- **Update / draw:** `update(dt)` (movement, firing, collisions, spawning) and `draw()`
  (parallax clouds, themed sky, planes, bullets, HUD-adjacent effects). Helpers: `drawPlane`,
  `drawBossShip`, `drawClouds`.
- **Input:** keyboard (`keys` map, `window` keydown/keyup), mouse steering on the canvas
  (`canvasPointFromEvent`, capped at 1.7× speed), touch joystick (`joystickStart/Move/End`),
  and touch/mouse buttons for fire and bomb. Keyboard and joystick take priority over mouse.
- **Controls:** Arrows/WASD move, Space fires (or hold the mouse button), X / Shift bomb,
  P / Esc pause.
- **Weapons & power-ups:** `fireWeapon()`, `applyPowerUp(type)`, `maybeSpawnPowerUp()`,
  `weaponLabel()`. Two weapons (Vulcan, Laser) with 3 power levels; power-ups include weapon
  level, bomb, and extra life.
- **Bombs:** `useBomb()` clears the screen and damages bosses.
- **Scoring:** `addScore(base)` applies the kill-chain multiplier; `breakChain()` resets it.
- **Enemies & bosses:** `spawnEnemy()`, `spawnBoss()`, `updateBoss(dt)` (telegraph flash before
  each attack), `killBoss()`, and the pattern generators `fireRadial`, `fireAimedSpread`,
  `fireColumns`, `fireSpiralBurst`, `fireCross`, `fireHomingSeeded`, `fireDoubleRing`.
- **Effects:** `spawnExplosion`, `screenShake`, `flashHit`, `flashBomb`, `showComboPop`,
  `showStageBanner`, `renderHearts`, `renderBombs`.
- **Audio:** `ensureAudio()` lazily creates the `AudioContext` (must run after a user gesture).
  Synth helpers `beep()` and `noiseBurst()` build layered sounds routed through a master gain
  and a dynamics compressor. `sfx.*` exposes named cues (e.g. `sfx.uiClick`). Stereo panning
  uses `panFor(x)`. Mute is a flag, not a disconnect.
- **Performance:** `trackPerf(dt)` is a rolling frame-time monitor that steps through three
  quality tiers (fewer particles, no shadow-blur glow) and steps back up when frames recover.
- **Accessibility:** `announce(text)` writes to `#srLive`. Reduced-motion mode dampens screen
  shake and disables flash/pulse animations; keep that gate on any new motion effect.

## Conventions

- **Single file, no dependencies.** Do not add frameworks, npm packages, or external CDN
  scripts without a clear reason and the user's approval. Keep the game runnable by opening
  `index.html` directly.
- **Keep the IIFE intact.** New game logic goes inside it. Do not leak globals.
- **Use the constants.** New enemies, bosses, themes, or difficulty values belong in the
  existing tables (`ENEMY_TYPES`, `BOSSES`, `BOSS_PATTERNS`, `THEMES`, `DIFFICULTIES`) rather
  than hard-coded inline numbers.
- **Respect the quality and motion settings.** Any new particle effect should honor the
  performance tier (`trackPerf`) and the reduced-motion flag. Any new screen-shake or flash
  must go through `screenShake` / `flashHit` so the gate applies.
- **Respect mute.** New sounds go through `beep` / `noiseBurst` / `sfx.*` so the mute flag
  applies.
- **Announce important state changes** for screen readers via `announce()` (life lost, boss
  defeated, game over), matching the existing pattern.
- **Keep the mobile layout in mind.** Touch controls are only visible on touch input; new HUD
  elements must not overlap `#touchControls` or the top bar.
- **Z-order:** the top bar must stay above the start overlay so mute/motion/pause remain
  clickable before a run begins.
- **Randomness:** gameplay uses `Math.random()`. There is no seeded RNG.

## Git and workflow

- Develop on the feature branch assigned for the session (`claude/gifted-tesla-8nqu33` in the
  current cloud setup). Do not push to other branches without explicit permission.
- Commit messages in this repo are descriptive, multi-paragraph, and describe user-visible
  behavior and how it was verified. Follow that style.
- Do not create pull requests unless the user asks for one.

## Verification checklist for gameplay changes

Before reporting a change as done, ideally confirm in a browser:

1. The page loads with no console errors.
2. Start, pause/resume, and game over all work at each difficulty.
3. Firing, collisions, and weapon pickups behave as before.
4. Stage advance and boss spawn still cycle themes and bosses correctly.
5. Mute and reduced-motion toggles still apply, and their state persists across reloads.
6. Touch controls still work if the change touches input or layout.

If you cannot run a browser, say so and limit claims to what you verified by reading the code.
