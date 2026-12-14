# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small, dependency-free web project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in the browser as a single HTML5 canvas page.

- `index.html` — the entire game: markup, CSS (inline `<style>`), and JavaScript (inline `<script>` wrapped in an IIFE). About 1,670 lines.
- `README.md` — a one-line title only.
- No build step, package manager, bundler, test suite, or linter is configured.

## Running the game

No install is needed. Either open `index.html` directly in a browser, or serve the directory with any static server, for example:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000/
```

## Code layout inside `index.html`

The script is one IIFE with these main parts, roughly in file order:

- **DOM references and constants** — `STORAGE_*` localStorage keys, `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES`, `BOSSES`.
- **Persistence and settings** — best score, mute, difficulty, and reduced-motion preference are stored in `localStorage` (wrapped so the game still works if storage is unavailable).
- **Audio** — lazily created `AudioContext` via `ensureAudio()`; `beep`, `noiseBurst`, and the `sfx` table. Audio must only start after a user gesture.
- **Input** — keyboard (`keys[e.code]`), mouse/pointer, and touch controls (joystick, fire, bomb buttons) under `isTouchDevice`.
- **Game logic** — `update(dt)` for the frame, `spawnEnemy`, `spawnBoss`, `updateBoss`, `spawnExplosion`, power-ups, and the kill-chain score multiplier.
- **Rendering** — `draw()`, `drawPlane`, `drawBossShip`, `drawClouds`; `loop(now)` drives everything through `requestAnimationFrame`.
- **Performance tracking** — `trackPerf(dt)` keeps a rolling frame-time average.

### Controls (for reference when changing input code)

- Move: arrow keys / WASD; mouse or touch drag moves the ship toward the pointer; touch also has an on-screen joystick.
- Fire: hold Space, hold the mouse button, or hold the on-screen fire button.
- Weapons: Vulcan and Laser, each with 3 power levels. Weapon power-ups raise the level; once at level 3, the next weapon power-up switches to the other weapon and resets the level to 1.
- Bomb: `X` or Shift (limited per difficulty). Bombs clear the screen and damage bosses.
- Pause: `P` or `Escape`.

### Gameplay rules worth knowing

- Difficulty (`easy` / `normal` / `hard`) sets spawn rate, enemy speed and fire chance, starting lives and bombs, and boss HP multiplier. Change numbers in `DIFFICULTIES` rather than scattering magic numbers.
- Each stage lasts `KILLS_PER_STAGE` kills (18), then a boss fight. There are six bosses and six themes; stages cycle through them.
- Enemy types unlock by stage (`minStage`).

## Conventions

- Keep the game as a **single self-contained HTML file** unless the user asks for a restructure. Do not add a bundler or framework.
- Keep CSS and JS inline in `index.html`; there are no external script or stylesheet references, and the page should stay that way (works offline).
- Put tunable values in the existing constant tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`) instead of hard-coding them in logic.
- Preserve the `localStorage` keys (`skyfighter.*`) so players keep their saved best score and settings.
- Keep the page usable on phone widths: the viewport meta, `touch-action: none`, and the touch control layer are intentional.
- Respect the reduced-motion setting when adding new animation (screen shake, flashes, heart pulse).
- Accessibility: announcements go through `announce()` / the `srLive` live region; keep it working when adding new status messages.

## Working in this repo

- Development branch for this session: `claude/gifted-tesla-p27s1w`. Commit and push there; do not push to other branches without explicit permission.
- Do not create a pull request unless the user asks for one.
- Before committing, verify the game still loads without console errors (open the page in a browser or run it with a headless browser). There is no automated test suite yet.
- Keep changes focused; avoid unrelated refactors of the game loop.

## Git history

- `Initial commit` — repository setup.
- `Add Sky Fighter: Raiden-style vertical shoot-em-up game` — the game itself, including weapons, bombs, bosses, stages, and the polish pass.
