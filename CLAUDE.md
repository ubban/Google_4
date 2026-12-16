# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in the browser. It is a single self-contained page:

- `index.html` — the entire game: inline `<style>`, markup, and one inline `<script>` (an IIFE). There is no build step, no bundler, no framework, and no external dependencies.
- `README.md` — a stub.

There is no `package.json`, test suite, or linter configured.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server, for example:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000
```

## Verifying changes

No automated tests exist. Before committing changes to `index.html`:

1. Check that the inline script parses. Extract the `<script>` body to a file outside the repo (for example, the session scratchpad) and run `node --check` on it:
   ```bash
   awk '/<script>/{f=1;next}/<\/script>/{f=0}f' index.html > "$SCRATCH/sf-check.js" && node --check "$SCRATCH/sf-check.js"
   ```
   where `SCRATCH` is any scratch directory outside the repository.
2. Load the game in a browser and play through the affected feature: start a game, check the HUD, and, for gameplay changes, exercise firing, bombs, power-ups, and the boss fight.
3. Check mobile layout if you touched the HUD, overlay, or touch controls. The page is designed to work at phone width with on-screen joystick, FIRE, and BOMB buttons.

## Code architecture (`index.html`)

The script is organized roughly in this order. Search for these names when navigating:

- **Config tables** — `DIFFICULTIES` (spawn rates, enemy speed/shot chance, lives, bombs, boss HP multiplier per easy/normal/hard), `KILLS_PER_STAGE`, `THEMES` (per-stage palettes), `ENEMY_TYPES`, `BOSSES`.
- **Persistence** — `localStorage` keys prefixed `skyfighter.`: `bestScore`, `muted`, `difficulty`, `reducedMotion`. Every read and write should stay guarded so the game still works when storage is unavailable.
- **Audio** — `ensureAudio`, `beep`, `noiseBurst`, and the `EXPLODE_SFX` map. Audio is created lazily on the first user gesture; keep it that way to satisfy browser autoplay rules.
- **Input** — keyboard handlers on `window` (`keys[e.code]`), mouse steering and click-to-fire on the canvas (`canvasPointFromEvent`), and the touch joystick and buttons (`joystickStart/Move/End`).
- **Game state** — `resetGame()` initializes state; `update(dt)` advances the simulation; `draw()` renders the frame. Game logic and rendering are separated, and `loop(now)` drives them via `requestAnimationFrame`. `dt` is clamped to 50 ms.
- **Weapons and bombs** — `fireWeapon()` (Vulcan/Laser, 3 power levels), `useBomb()`, `applyPowerUp()`.
- **Bosses** — `spawnBoss()`, `BOSS_PATTERNS` (radial, aimed spread, columns, spiral, cross, homing, double ring), `updateBoss()`, `killBoss()`.
- **Scoring** — `addScore()` with a kill-chain multiplier; `breakChain()` resets it when the player is hit.
- **Lifecycle** — `loseLife()`, `endGame()`, `togglePause()`.
- **Layout** — `resize()` scales a fixed `BASE_W × BASE_H` (480 × 720) logical canvas to fit the viewport.
- **Accessibility** — `announce()` writes to the `#srLive` live region; a reduced-motion toggle disables screen shake, flashes, and the low-health pulse.
- **Performance** — `trackPerf(dt)` monitors frame timing.

## Conventions

- Keep everything in `index.html` unless there is a clear reason to split files. The single-file, no-build design is intentional.
- Do not add external CDN scripts or fonts without a reason; the game is meant to run offline from one file.
- Use `const`/`let`, the existing 2-space indentation, and the existing naming style (camelCase functions, `UPPER_SNAKE` for config constants, `STORAGE_*` for storage keys).
- Gameplay numbers live in the config tables near the top of the script. Prefer tuning those over hard-coding magic numbers in update logic.
- Preserve the `prefers-reduced-motion`-style toggle behavior when adding new visual effects that shake, flash, or pulse the screen.
- Keep touch and keyboard controls working together: any new action should be reachable from both.

## Git workflow

- Develop on the branch assigned for the session (currently `claude/gifted-tesla-9l2fv2`). Do not push to other branches without explicit permission.
- Do not open a pull request unless explicitly asked.
- Commit messages should describe the gameplay or UI change in the imperative mood, matching the style of the existing history (for example, "Add Sky Fighter: Raiden-style vertical shoot-em-up game").
