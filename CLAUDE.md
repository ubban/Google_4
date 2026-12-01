# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs as a single static web page. There is no build step, no bundler, and no package manager.

- `index.html` — the entire game: inline `<style>`, markup, and one IIFE-wrapped `<script>` (~1,670 lines).
- `README.md` — placeholder; currently only a title.

There are no tests, no lint config, and no `package.json`/`Makefile`. Verify changes by opening `index.html` in a browser (or Playwright; see the environment notes).

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server, e.g. `python3 -m http.server` and visit `http://localhost:8000`.

## Architecture of `index.html`

The script is a single IIFE. Within it, the code is organized roughly in this order:

1. **Persistence keys** — `localStorage` keys prefixed `skyfighter.`: `bestScore`, `muted`, `difficulty`, `reducedMotion`. All reads/writes to storage go through these constants. Keep the prefix and key names stable, since changing them resets saved player data.
2. **Tuning tables** — these are the main knobs for balance and look:
   - `DIFFICULTIES` (`easy` / `normal` / `hard`): spawn rate, enemy speed, enemy fire chance, starting `lives`, starting `bombs`, `bossHpMul`.
   - `KILLS_PER_STAGE` — kills needed to advance a stage (boss fight follows).
   - `THEMES` — per-stage sky gradient, cloud/sun tints, and display name. Cycles by stage.
   - `ENEMY_TYPES` — `grunt`, `interceptor` (weaves), `tank` (4 HP). Each has `minStage`, so later stages introduce them.
   - `BOSSES` — six bosses (`VANGUARD` → `TITAN`) with colors and `hpMul`.
   - `BOSS_PATTERNS` — bullet patterns (radial, aimed spread, columns, spiral, cross, homing, double ring) used by `updateBoss`.
3. **Audio** — `ensureAudio()` lazily creates the `AudioContext` (browsers require a user gesture). `beep()` and `noiseBurst()` are the synth primitives; `sfx.*` wraps them. Audio is muted via the `muted` flag.
4. **UI helpers** — HUD rendering (`renderHearts`, `renderBombs`), flashes, combo pops, stage banners, screen shake, `announce()` for screen readers, and `trackPerf()`.
5. **Input** — keyboard (`keydown`/`keyup` write into a `keys` map by `e.code`), touch joystick (`joystickStart/Move/End`), on-screen fire and bomb buttons, and mouse on the canvas (`canvasPointFromEvent`).
6. **Game state** — `resetGame()` initializes everything; `update(dt)` advances the simulation; `draw()` renders. Scoring goes through `addScore()` and the kill-chain multiplier (`breakChain()` resets it).
7. **Weapons and power-ups** — `fireWeapon()` (Vulcan/Laser, 3 power levels), `applyPowerUp()`, `maybeSpawnPowerUp()`, and `useBomb()` (screen-clearing, damages bosses).
8. **Boss fight** — `spawnBoss()`, `updateBoss()`, `killBoss()`.
9. **Lifecycle** — `loseLife()`, `endGame()` (updates best score), `togglePause()`.
10. **Main loop** — `loop(now)` clamps `dt` to 50 ms, updates when `running && !paused`, then draws.

### Controls

| Action | Keyboard | Touch |
|---|---|---|
| Move | Arrow keys or WASD | Left joystick zone |
| Fire | Space (hold) | Fire button |
| Bomb | X or Shift | Bomb button |
| Pause | P or Escape | Pause button |

## Conventions

- **Single file.** Keep the game in `index.html` unless there is a clear reason to split it. If you do split it, update this document.
- **No dependencies.** Don't add CDN scripts or npm packages without an explicit request.
- **Game-loop code is frame-rate independent.** Scale movement and timers by `dt` (seconds); don't assume 60 FPS.
- **Respect the reduced-motion setting.** Screen shake and similar effects should check `reducedMotion`.
- **Keep the mobile layout working.** The canvas is sized in `resize()` against `BASE_W` × `BASE_H` (480 × 720) and must stay usable on phones; `touch-action: none` is set deliberately.
- **Accessibility:** announce important state changes through `announce()`.
- **Don't break saved data.** Changing a `skyfighter.*` storage key or its value format loses players' progress.

## Making changes

- Balance changes belong in the tuning tables at the top of the script, not scattered through the logic.
- When adding a boss pattern, add it to `BOSS_PATTERNS`. `updateBoss` picks one by `designIndex` and falls back to pattern 0 if the index is out of range.
- After editing, test by playing through at least one stage transition and one boss fight, on desktop keyboard and in a narrow mobile viewport.
- Commit messages should describe the gameplay or code change in plain language.
