# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small static project containing **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in the browser.

- `index.html` — the entire game: markup, CSS (inline `<style>`), and JavaScript (inline `<script>`, wrapped in an IIFE). There is no build step, no bundler, and no external dependencies.
- `README.md` — minimal project readme.

No package manager, test suite, or linter is configured.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server, for example:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000/`.

## Architecture notes (`index.html`)

- **Rendering:** a single `<canvas id="gameCanvas">` with a fixed logical resolution of `BASE_W = 480` × `BASE_H = 720`, scaled to fit the viewport in `resize()`.
- **Game loop:** `loop(now)` calls `update(dt)` then `draw()` each frame.
- **Persistence (`localStorage`):** keys are namespaced under `skyfighter.*`:
  - `skyfighter.bestScore`
  - `skyfighter.muted`
  - `skyfighter.difficulty`
  - `skyfighter.reducedMotion`
- **Difficulty:** defined in the `DIFFICULTIES` table (Easy / Normal / Hard). Changing difficulty goes through `setDifficulty()`.
- **Progression:** `KILLS_PER_STAGE` regular kills trigger a boss in each stage. Bosses cycle through the `BOSSES` table and their attack patterns (`BOSS_PATTERNS`, `fire*` helpers). Background/theme cycles through `THEMES`.
- **Enemies:** `ENEMY_TYPES` lists enemy kinds with a `minStage` gate; `spawnEnemy()` picks from the types available at the current stage.
- **Weapons and power-ups:** Vulcan and Laser weapons, each with power levels, managed by `fireWeapon()` and `applyPowerUp()`. Smart bombs are handled by `useBomb()`.
- **Score:** `addScore()` applies a kill-chain multiplier that resets through `breakChain()`.
- **Audio:** a small WebAudio synth (`beep`, `noiseBurst`, and the `sfx` table). Audio is only started from a user gesture via `ensureAudio()`.
- **Accessibility:** a live region (`#srLive`) announces key events through `announce()`. Reduced motion is honored from `prefers-reduced-motion` and can be toggled in-game; it disables screen shake, hit flashes, and pulses.
- **Input:**
  - Keyboard: arrows or WASD to move, Space to fire, X or Shift for a bomb, P or Escape to pause.
  - Mouse: move the cursor over the canvas to steer; press to fire.
  - Touch: virtual joystick on the left (`#moveZone`), FIRE and BOMB buttons on the right (`#actionZone`).
- **Performance:** `trackPerf(dt)` monitors frame timing.

## Conventions for changes

- Keep the game as a single self-contained `index.html` unless the user asks for a restructure. Do not introduce a build system or external dependencies without an explicit request.
- Preserve the `skyfighter.*` localStorage key names; changing them would reset players' saved data.
- Keep the game playable on phones: maintain the viewport meta, `touch-action: none`, and the touch control layout.
- Any new motion effect should respect the reduced-motion setting.
- Any new user-facing event should be announced through `announce()` for screen readers.
- Keep the logical canvas size (`BASE_W` × `BASE_H`) stable unless the change requires otherwise; drawing and collision code assumes it.

## Verifying changes

There are no automated tests. Verify by:

1. Loading `index.html` in a browser and checking the browser console for errors.
2. Playing through at least one stage boss on each difficulty when touching gameplay, balance, or boss code.
3. Checking the layout at a phone-sized viewport when touching HUD, overlay, or touch-control CSS.

## Git

- Develop on the branch assigned to the session; do not push to `main` without explicit permission.
- Write commit messages that describe the gameplay or code change, not the tooling used.
