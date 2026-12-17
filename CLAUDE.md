# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this project is

**Sky Fighter** — a Raiden-style vertical shoot-'em-up, delivered as a single-page HTML5 canvas game.

- The entire game lives in `index.html` (~58 KB): inline `<style>`, markup, and one inline `<script>` IIFE.
- No build step, no package manager, no dependencies, no test suite. There is no `package.json`.
- `README.md` contains only the project title.

## Running it

- Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`) and visit `http://localhost:8000/`.
- Touch controls appear on touch devices; desktop uses keyboard and mouse.

## Verifying changes

There are no automated tests. Before committing changes to the game script:

1. Syntax-check the inline script:
   ```bash
   awk '/<script>/{f=1;next}/<\/script>/{f=0}f' index.html > /tmp/game.js && node --check /tmp/game.js
   ```
   (Prefer your scratchpad directory over `/tmp` if you have one.)
2. Load `index.html` in a browser and play through at least one start → game-over cycle, plus pause/resume, when the change touches gameplay, HUD, or UI.

## Code layout (`index.html`)

- **Markup/CSS**: HUD pills (`#hud`, `.stat`), overlay card (`#overlay`), touch controls (`#touchControls`, joystick and fire/bomb buttons), vignette/flash/boss-bar elements. Colors and sizing are inline in the `<style>` block; there are no CSS variables.
- **Canvas**: fixed logical size `BASE_W = 480`, `BASE_H = 720`, scaled to fit the viewport in `resize()` (max scale 1.6). Keep all game coordinates in this logical space.
- **Config tables** (top of the script): `DIFFICULTIES` (easy/normal/hard spawn rate, speed, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six bosses, cycled by stage).
- **State**: module-level `let` variables (`score`, `lives`, `stage`, `chain`, `multiplier`, `running`, `paused`, `gameOver`, etc.) reset by `resetGame()`.
- **Update/draw**: `update(dt)` advances the simulation; `draw()` renders. `loop(now)` runs every animation frame, clamps `dt` to 0.05 s, and calls `trackPerf(dt)` for adaptive quality. Update and draw run only when `running && !paused`.
- **Weapons and bosses**: `fireWeapon()` (Vulcan/Laser, 3 power levels), `useBomb()`, `applyPowerUp()`, and `BOSS_PATTERNS` (per-boss attack patterns built from `fire*` helpers).
- **Audio**: a lazily created `AudioContext` (`ensureAudio()`) and a small synthesized `sfx` set (`beep`, `noiseBurst`). No audio files. Mute is persisted.
- **Input**: keyboard (`keys` map; P/Esc pause, X/Shift bomb, Space fire), mouse on the canvas, and touch joystick plus buttons.

## Persistence

`localStorage` keys, all prefixed `skyfighter.`:

| Key | Meaning |
| --- | --- |
| `skyfighter.bestScore` | High score |
| `skyfighter.muted` | `'1'` when muted |
| `skyfighter.difficulty` | `easy` / `normal` / `hard` |
| `skyfighter.reducedMotion` | `'1'` / `'0'`; defaults to the `prefers-reduced-motion` media query when unset |

Renaming or repurposing a key silently drops players' saved data. Add new keys rather than changing the meaning of existing ones.

## Conventions

- Keep everything in `index.html` unless there is a clear reason to split it out. If you do split files, update this document.
- Keep the code style already in the file: 2-space indentation, single quotes in JS, `const` by default, small named helper functions, and tuning values in the config tables rather than scattered as magic numbers.
- Respect accessibility hooks: announce status changes through `announce()` (the `srLive` live region), and honor reduced-motion (`body.reduced-motion`) for new visual effects such as shake or flashes.
- Maintain mobile support: the layout uses `viewport-fit=cover`, safe-area insets, and `touch-action: none`. Check that new UI works at phone width and does not depend on hover.
- Do not add external scripts, fonts, or CDN links without a specific reason; the game is self-contained.
- Use `requestAnimationFrame` timing (`dt`) for movement so behavior stays consistent across frame rates.

## Git

- Development branch for this work: `claude/gifted-tesla-qizbhh`. Push there, and do not push to `main` without explicit permission.
- Commit messages in this repo use an imperative subject line followed by a bulleted or paragraph body describing the change (see `git log`).
- Do not create pull requests unless explicitly asked.
