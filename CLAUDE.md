# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a single-file, Raiden-style vertical shoot-'em-up that runs in the browser.

- `index.html` — the entire game: HTML markup, inline `<style>`, and one inline `<script>` block (roughly lines 422–1669).
- `README.md` — minimal project readme.

There is no build step, no package manager, no dependencies, and no test suite. The game is plain HTML, CSS, and vanilla JavaScript drawn on a `<canvas id="gameCanvas">`.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server, for example:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000/index.html`.

## Code layout inside `index.html`

The script is organized roughly in this order:

1. **Persistence keys** — `STORAGE_BEST`, `STORAGE_MUTE`, `STORAGE_DIFF`, `STORAGE_REDUCED` (all prefixed `skyfighter.`), read via `localStorage`.
2. **Config tables** — `DIFFICULTIES` (easy / normal / hard), `KILLS_PER_STAGE`, `THEMES` (background palettes per stage), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES`, and `BOSS_PATTERNS`.
3. **Audio** — `ensureAudio`, `beep`, `noiseBurst`, and an `sfx` object. Audio is created lazily on the first user gesture.
4. **UI helpers** — hearts/bombs HUD, flash effects, combo pops, stage banners, screen shake, mute and motion toggles, `announce()` for screen readers.
5. **Input** — keyboard (`keys[e.code]`), touch joystick plus fire/bomb buttons, and mouse/canvas pointer handling.
6. **Game state** — `resetGame()`, `update(dt)`, spawning (`spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`), combat (`fireWeapon`, `useBomb`, `loseLife`, `endGame`), and boss logic (`updateBoss`, `killBoss`).
7. **Rendering** — `draw()`, `drawPlane`, `drawBossShip`, `drawClouds`.
8. **Loop** — `loop(now)` drives `update` and `draw` with a delta-time value.

Canvas logical size is fixed at **480×720** (`BASE_W`, `BASE_H`) and scaled by `resize()`.

## Conventions

- **Keep it a single file.** Do not split the game into modules or add a build step unless the user asks. Keep CSS in the `<style>` block and JS in the existing `<script>` block.
- **No external dependencies.** Do not add CDN scripts or libraries without explicit approval.
- **Tune gameplay through the config tables** (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`, `KILLS_PER_STAGE`) rather than hard-coding magic numbers in the update or draw code.
- **Respect the existing persistence keys.** Changing a `skyfighter.*` key orphans players' saved best score, mute, difficulty, or motion settings; only change one deliberately and mention it.
- **Preserve accessibility hooks.** Keep the `announce()` live-region calls and the `prefers-reduced-motion` handling (`reducedMotionPreferred`) working when changing effects.
- **Preserve touch support.** Controls must keep working on touch devices; the layout is designed for phone widths as well as desktop.
- **Scale per-frame movement by `dt`** in `update(dt)` where practical, so gameplay speed doesn't depend on frame rate. Check the surrounding code before assuming a value is already time-scaled.

## Controls (for reference when testing)

- Move: arrow keys or WASD / mouse / touch joystick.
- Fire: Space (or hold the fire button on touch / mouse down).
- Bomb: `X` or Shift (or the bomb button).
- Pause: `P` or `Escape`.

## Testing and verification

There is no automated test suite. When changing game logic:

1. Open the page in a browser and play through at least one stage, a boss fight, and a game-over.
2. Check all three difficulty levels if you changed values in `DIFFICULTIES`.
3. Confirm the browser console has no errors.
4. For UI or layout changes, check both a desktop-sized window and a phone-sized viewport.

## Git

- Development branch for this work: `claude/gifted-tesla-fz5b92`.
- Commit messages should be short and describe the gameplay or code change.
