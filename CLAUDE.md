# CLAUDE.md

Guidance for working in this repository.

## Project overview

`Google_4` is a single-page HTML5 canvas game, **Sky Fighter**: a Raiden-style vertical shoot-'em-up.

- The whole app is one file: `index.html` (~1,670 lines). It contains the markup, the inline `<style>`, and one inline `<script>` wrapped in an IIFE.
- `README.md` is a placeholder with no project documentation.
- There is no build step, no package manager, no bundler, and no test suite. Open the file in a browser to run it.
- Only external dependency: none. Everything (audio, graphics, persistence) uses browser APIs.

## Running and verifying

- Run locally by opening `index.html` in a browser, or serve the directory with any static server (for example `python3 -m http.server`).
- There are no automated tests or linters configured. When changing gameplay or UI, verify by playing in a browser, including the touch controls if the change touches input or layout.
- Check both desktop (keyboard/mouse) and touch layouts when changing HUD, overlay, or control code. Touch controls appear only when the device reports touch support.

## Code layout inside `index.html`

Rough order of the inline script:

1. **DOM references**: `getElementById` lookups for the canvas, HUD, overlay, touch controls, and buttons.
2. **Storage keys**: `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion` (all `localStorage`).
3. **Adaptive performance**: `trackPerf` moves a `quality` level (0 full, 1 medium, 2 low) based on a rolling frame-time average.
4. **Config tables**:
   - `DIFFICULTIES`: spawn rates, enemy speed and fire chance, starting `lives`, starting `bombs`, and `bossHpMul`.
   - `KILLS_PER_STAGE` (18): kills needed to advance a stage.
   - `THEMES`: six sky palettes, one per stage cycle.
   - `ENEMY_TYPES`: `grunt`, `interceptor` (weaving), `tank` (4 HP, appears from stage 2).
   - `BOSSES`: six bosses (VANGUARD through TITAN), each with a `hpMul`.
5. **Audio**: a lazily created `AudioContext` (`ensureAudio`), `beep` and `noiseBurst` primitives, and a named `sfx` table.
6. **Input**: keyboard (`keys` map by `e.code`), a virtual joystick for touch, fire and bomb buttons, and mouse aiming on the canvas.
7. **Game state**: `resetGame()` initializes `player`, `bullets`, `enemies`, `enemyBullets`, `particles`, `powerUps`, and `boss`.
8. **Simulation**: `update(dt)` handles spawning, movement, collisions, scoring, and power-up pickup. Boss attacks live in `BOSS_PATTERNS` and `updateBoss`.
9. **Rendering**: `draw()` plus helpers (`drawPlane`, `drawBossShip`, `drawClouds`). Called from the `loop(now)` requestAnimationFrame loop.

### Game rules to keep consistent

- **Weapons**: Vulcan and Laser, each with 3 power levels. A `weapon` power-up raises `player.level` up to 3; once at level 3, the next one switches weapon (Vulcan ↔ Laser) and resets the level to 1.
- **Power-ups**: `life` (red), `bomb` (amber), and `weapon` (green). Picked up by overlapping the player.
- **Bombs**: limited per difficulty. They clear the screen and damage bosses. Triggered by `X`, either Shift key, or the BOMB button.
- **Score**: base points per enemy, multiplied by a kill-chain multiplier that `breakChain()` resets when the chain ends.
- **Bosses**: appear at the end of each stage's kill quota. Each has a health bar (`bossBarWrap`) and cycles through attack patterns.
- **Lives**: `loseLife()` removes one; `endGame()` shows the overlay with final score, stage, and best.
- **Pause**: `P` or `Escape`, or the pause button (`togglePause`).

### Controls

| Action | Keyboard | Touch |
| --- | --- | --- |
| Move | Arrow keys / WASD (via `keys`) | Left-side joystick; mouse move steers the ship on the canvas |
| Fire | Hold Space | FIRE button; mouse click (hold) on the canvas |
| Bomb | `X` or Shift | BOMB button |
| Pause | `P` or `Escape` | Pause button |
| Mute | Mute button | Mute button |

## Conventions

- Keep the game in **one HTML file** unless the user asks for a restructure. Do not add a build system or a framework without an explicit request.
- Preserve the existing style: 2-space indentation, `const` by default, small named helper functions, and config values in the top-level constant tables rather than hard-coded in logic.
- Use `try`/`catch` (or a guard) around `localStorage` reads and writes. Storage can be unavailable in private windows or with blocked site data. Keep the game working without it.
- Respect the reduced-motion setting: screen shake, hit flashes, and the low-health pulse are gated by `reducedMotion` / the `reduced-motion` body class. New visual effects that move the screen should honor it too.
- Keep the fixed logical resolution (`BASE_W` 480 × `BASE_H` 720) as the coordinate space; `resize()` scales the canvas to fit.
- Accessibility: announcements for screen readers go through `announce()` into the `srLive` region. Use it for important state changes (stage change, boss, game over).
- Use `dt`-based movement in `update`, not per-frame increments, so behavior stays consistent across frame rates.

## Git and workflow

- Default working branch for this task: `claude/gifted-tesla-9iifq9`. Push there with `git push -u origin <branch>`. Do not push to other branches without explicit permission.
- Commit messages in this repo follow a short imperative subject followed by a bullet-point body describing the feature area (see `git log`).
- Do not open a pull request unless explicitly asked.
