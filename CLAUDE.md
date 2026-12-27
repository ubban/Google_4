# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a single-page browser game, **Sky Fighter**: a Raiden-style vertical shoot-'em-up. The entire game lives in one file, `index.html` (about 1,670 lines: inline `<style>`, markup, and one inline `<script>` IIFE). `README.md` is a placeholder.

There is no build step, package manager, bundler, test suite, or linter. To run the game, open `index.html` in a browser (or serve the directory with any static server).

## Repository layout

- `index.html`: the whole game (HTML, CSS, JS).
- `README.md`: minimal project readme.
- `CLAUDE.md`: this file.

## Code structure of `index.html`

- **Markup**: a `<canvas id="gameCanvas">` at logical size 480x720 (`BASE_W`, `BASE_H`), a HUD (score, best, multiplier, weapon, lives as hearts, bombs), an `#overlay` start/pause/game-over screen, a `#stageBanner`, `#vignette` and `#flash` effects, mute/motion/pause buttons, a touch control layer (`#touchControls`: joystick, fire, bomb), and a `#srLive` aria-live region.
- **Config constants** (top of the script):
  - `DIFFICULTIES`: `easy`, `normal`, `hard`, each with spawn timing, enemy speed, shoot chance, starting `lives`, starting `bombs`, and `bossHpMul`.
  - `KILLS_PER_STAGE` (18): kills needed to trigger a boss.
  - `THEMES`: six sky palettes that cycle by stage.
  - `ENEMY_TYPES`: `grunt`, `interceptor` (weaving), `tank` (4 HP). `minStage` gates which enemies appear.
  - `BOSSES`: six boss designs cycled by `(stage - 1) % 6`. Boss HP is `(70 + stage * 35) * hpMul`.
- **Persistence**: `localStorage` keys, all prefixed `skyfighter.`: `bestScore`, `muted`, `difficulty`, `reducedMotion`. Preserve these key names so saved player data keeps working.
- **Audio**: a Web Audio synth (`ensureAudio`, `beep`, `noiseBurst`, and an `sfx` object). No audio files. Audio is created lazily on the first user gesture.
- **Adaptive quality**: `trackPerf` samples frame times and steps a `quality` level (0 full, 1 medium, 2 low) to reduce effects when frame rate drops.
- **Game loop**: `update(dt)` for simulation, `draw()` for rendering, `loop(now)` driven by `requestAnimationFrame`. `resetGame()` initializes state at the start of each run.
- **Weapons**: `player.weapon` is `vulcan` or `laser`, with a `player.level` power level. Weapon power-ups toggle the weapon type or raise the level (`applyPowerUp`).
- **Power-ups**: `life`, `bomb`, `weapon` (`maybeSpawnPowerUp`).
- **Boss patterns**: `BOSS_PATTERNS` and helpers such as `fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`, `fireCross`, `fireHomingSeeded`, `fireDoubleRing`. `updateBoss` drives them.
- **Controls**:
  - Keyboard: arrow keys or WASD move, Space fires (held), `X`/Shift drops a bomb, `P`/Escape pauses.
  - Mouse: the ship follows the pointer on the canvas, and mouse down fires.
  - Touch: virtual joystick on the left, fire and bomb buttons on the right.
- **Accessibility**: `prefers-reduced-motion` is respected and can be toggled in-game (`body.reduced-motion` CSS class). Status changes are announced via `announce()`.

## Working conventions

- Keep the game as a single self-contained file unless the user asks for a split. Do not add a build step or dependencies without a clear reason.
- Prefer small, targeted edits. Use `edit_version`/`Edit` rather than rewriting the file.
- Keep gameplay tuning in the constant tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`) rather than hard-coding numbers in logic.
- Keep the `skyfighter.*` storage keys stable.
- Preserve the existing 480x720 logical resolution and the responsive scaling in `resize()`.
- Before reporting a change as working, load `index.html` in a browser and exercise the affected path (start, fire, bomb, pause, game over, and any touch path if touched). There are no automated tests to rely on.

## Git

- Development branch for this work: `claude/gifted-tesla-91dnqg`. Push there; do not push to other branches without explicit permission.
- Do not open pull requests unless the user asks.
- Commit messages: short imperative summary line, then a body if needed.
