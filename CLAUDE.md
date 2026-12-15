# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small, dependency-free browser game called **Sky Fighter**: a Raiden-style vertical shoot-'em-up. The entire game lives in one file, `index.html` (~1,670 lines), with inline CSS in `<style>` and inline JavaScript in a single `<script>` block wrapped in an IIFE.

`README.md` contains only the repo title and is a placeholder.

## Repository layout

```
index.html   # The whole game: markup, CSS, and JS
README.md    # Placeholder title
CLAUDE.md    # This file
```

There is no package manager, build step, bundler, test suite, linter, or CI configuration. Do not add one unless asked.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server, for example:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000
```

No install step is required.

## Code structure inside `index.html`

The script is organized by section comments. The main parts, in file order:

- **Config tables**: `DIFFICULTIES` (easy/normal/hard spawn rates, enemy speed, shoot chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES` (six sky palettes that cycle by stage), `ENEMY_TYPES` (grunt, interceptor, tank), and `BOSSES` (six bosses, each with a `hpMul`).
- **Persistence**: `localStorage` keys prefixed `skyfighter.` (`bestScore`, `muted`, `difficulty`, `reducedMotion`).
- **Audio**: a Web Audio API synth (`ensureAudio`, `beep`, `noiseBurst`, `panFor`). No audio files are loaded.
- **HUD and effects**: hearts, bombs, combo pop, stage banner, screen shake, flash, and vignette.
- **Input**: keyboard handlers on `window`, mouse and pointer handling on the canvas, and a touch joystick with FIRE and BOMB buttons. Touch controls appear only on touch-capable devices.
- **Game state**: `resetGame`, `update(dt)`, and `spawnEnemy` / `spawnBoss` / `maybeSpawnPowerUp`.
- **Weapons and power-ups**: `fireWeapon`, `applyPowerUp`, `useBomb`.
- **Boss patterns**: `BOSS_PATTERNS` and the `fire*` helpers (radial, aimed spread, columns, spiral, cross, homing, double ring). `updateBoss` and `killBoss` drive them.
- **Rendering**: `draw()`, `drawPlane`, `drawBossShip`, `drawClouds`, and `resize()` (fixed 480×720 logical canvas, scaled to fit).
- **Loop**: `loop(now)` runs on `requestAnimationFrame`. `trackPerf(dt)` monitors frame timing.

## Controls (for reference when changing input)

- Mouse: move to steer, click to fire
- Arrow keys or WASD: move
- Space: fire
- X or Shift: smart bomb
- P or Esc: pause
- Touch: drag left side to fly, tap FIRE, tap BOMB

## Conventions

- Keep it a single self-contained HTML file unless the user asks for a split. Do not introduce external CDNs or npm dependencies without a clear reason.
- Match the existing style: `const`/`let`, arrow functions for callbacks, two-space indentation, and section comments using `// ---------- Name ----------`.
- Use `localStorage` only through the `skyfighter.*` keys. Wrap new storage access in try/catch, since storage can be unavailable in private windows or when site data is blocked.
- Preserve accessibility hooks when editing UI: the `srLive` live region (`announce()`) and the reduced-motion option (`body.reduced-motion`, which defaults to the `prefers-reduced-motion` media query). Add `aria-*` attributes to new controls where they help.
- Existing `localStorage` calls are not wrapped in try/catch; new code should be.
- Keep the 480×720 logical resolution in mind. Gameplay constants are tuned to it.
- Keep game-balance numbers in the config tables near the top of the script rather than scattering magic numbers.

## Verification

There are no automated tests. To verify a change:

1. Load `index.html` in a browser and check the console for errors.
2. Play through at least one stage on each difficulty you touched.
3. Check that pause, mute, difficulty, and reduced-motion toggles persist across reloads.
4. For layout changes, check at phone width as well as desktop. The page uses `touch-action: none` and `overflow: hidden`, so verify that no part of the HUD is clipped.

## Git workflow

- Default development branch for this session: `claude/gifted-tesla-8kikmy`. Push with `git push -u origin <branch>`.
- Write small, focused commits with imperative subject lines.
- Do not open a pull request unless explicitly asked.
