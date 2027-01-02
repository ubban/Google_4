# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

`Google_4` is a small static project. Its only real content is **Sky Fighter**, a
Raiden-style vertical shoot-em-up written as a single self-contained HTML5 canvas page.

| Path | Purpose |
| --- | --- |
| `index.html` | The whole game: markup, CSS (`<style>`), and game logic (one `<script>` IIFE). ~1,700 lines. |
| `README.md` | Placeholder; contains only the project name and a timestamp. |

There is no build system, package manager, test suite, or bundler. Nothing needs to be
installed. Open `index.html` directly in a browser, or serve the folder with any static
server, to play.

## Working conventions

- **Keep it a single file.** The game is intentionally one HTML file with no external
  dependencies, no CDN links, and no build step. Do not split it into modules or add a
  bundler or framework unless the user asks.
- **No network calls.** The game uses only `localStorage`, Web Audio, and Canvas 2D.
  Don't add analytics, fetches, or remote assets.
- **Match the existing style.** Plain ES2015+ JavaScript inside the IIFE with `'use strict'`,
  `const`/`let`, arrow functions, and 2-space indentation. Keep game logic in the IIFE;
  don't leak globals.
- **Verify in a browser.** There are no automated tests. For gameplay or UI changes, load
  the page in a browser (or use Playwright) and check the affected behavior: start, fire,
  bombs, pause, stage transitions, boss fight, game over, and mobile touch controls.
- **Don't commit or push** unless the user asks. Work on the branch the session specifies.

## Architecture of `index.html`

The script is organized into sections, in roughly this order:

1. **DOM references** — cached `getElementById` handles for the canvas, HUD, overlay,
   touch controls, and buttons.
2. **Persistence keys** — `localStorage` keys under the `skyfighter.*` prefix:
   `bestScore`, `muted`, `difficulty`, `reducedMotion`.
3. **Adaptive performance** — `trackPerf` samples frame times and steps a `quality` level
   (0 full, 1 medium, 2 low) to reduce effects on slow devices.
4. **Tuning data** — these constants drive balance; change them here rather than inline:
   - `DIFFICULTIES` — `easy` / `normal` / `hard`: spawn rate, enemy speed, enemy fire chance,
     starting lives, starting bombs, and boss HP multiplier.
   - `KILLS_PER_STAGE` (18) — kills needed before a boss wave.
   - `THEMES` — six sky palettes that cycle per stage.
   - `ENEMY_TYPES` — `grunt`, `interceptor` (weaving), `tank` (4 HP, minimum stage 2).
   - `BOSSES` — six bosses that cycle by stage, each with its own colors and HP multiplier.
5. **Audio** — `ensureAudio` lazily creates the `AudioContext` on first user gesture.
   `beep`, `noiseBurst`, and the `sfx` table synthesize all sounds; there are no audio files.
6. **Input** — keyboard (`keydown`/`keyup` on `e.code`), touch joystick and fire/bomb
   buttons, and mouse/pointer tracking on the canvas.
7. **Game state and spawning** — `resetGame`, `spawnEnemy`, `spawnBoss`,
   `maybeSpawnPowerUp`, `spawnExplosion`, `addScore` (with kill-chain multiplier),
   `breakChain`.
8. **Weapons and bombs** — `fireWeapon` (Vulcan or Laser, levels 1–3), `useBomb`
   (screen-clearing, damages bosses), `applyPowerUp`.
9. **Update** — `update(dt)` moves entities, resolves collisions, and handles stage
   progression. `updateBoss` runs boss attack patterns from `BOSS_PATTERNS`
   (radial, aimed spread, columns, spiral, cross, homing, double ring).
10. **Lifecycle** — `loseLife`, `killBoss`, `endGame`, `togglePause`.
11. **Rendering** — `draw()` renders parallax clouds, sky, entities, HUD effects, and the
    vignette. Planes and bosses are drawn procedurally with Canvas 2D paths.
12. **Main loop** — `loop(now)` clamps `dt` to 50 ms and runs `update` and `draw` only
    while the game is running and not paused.

### Gameplay rules worth knowing

- **Stages:** killing `KILLS_PER_STAGE` enemies triggers a boss. Defeating the boss
  increments `stage`, which changes the theme and boss (`(stage - 1) % BOSSES.length`).
- **Power-ups:** `life` (+1 life, capped), `bomb` (+1 bomb, capped), `weapon` (raises
  weapon level to 3, then toggles between Vulcan and Laser).
- **Score:** kill-chain multiplier shown in `#mult`; the chain breaks when the player is hit.
- **Controls:** arrows or WASD move; Space or hold-to-fire fires; X, Shift, or the bomb
  button uses a bomb; P or Escape pauses. Touch uses a left-side joystick and right-side
  fire/bomb buttons.
- **Accessibility:** respects `prefers-reduced-motion` (overridable in-game); announces
  status messages through the `#srLive` live region (`announce()`).

## Guidelines for changes

- Keep balance changes in the tuning tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`,
  `BOSS_PATTERNS`) so they stay easy to adjust.
- Preserve `localStorage` key names; changing them silently resets players' saved best
  score, mute, difficulty, and motion settings.
- Anything that touches the loop must respect `paused` and `running`, and `dt` should
  stay frame-rate independent.
- Keep the page usable on touch devices and with reduced motion enabled.
