# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a single-page HTML5 canvas game called **Sky Fighter**, a Raiden-style vertical shoot-'em-up. The entire game lives in one file:

- `index.html` (~1,670 lines): inline `<style>` (lines ~10–359), markup, and one inline `<script>` (lines ~422–1667) containing an IIFE with all game logic.
- `README.md`: a placeholder; it has no setup or usage notes.

There is no build step, no package manager (no `package.json`), no dependencies, no test suite, and no CI configuration. Keep it that way unless the user asks otherwise.

## Running the game

Open `index.html` directly in a browser. No server is required. For a quick local server, `python3 -m http.server` from the repo root works.

## Architecture (inside the `<script>` block)

- **Config tables** near the top of the script: `DIFFICULTIES` (easy / normal / hard: spawn rates, enemy speed, enemy fire chance, starting lives and bombs, boss HP multiplier), `ENEMY_TYPES` (grunt, interceptor, tank, with `minStage` gating), `BOSSES` (six designs, cycled by stage), `THEMES` (six sky palettes, one per stage).
- **Storage keys**: `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`. These are read through plain `localStorage` calls.
- **Main loop**: `loop(now)` calls `update(dt)` then `draw()` each frame via `requestAnimationFrame`. `trackPerf` adjusts a `quality` level (0–2) from frame times.
- **Systems**: `fireWeapon` (Vulcan with spread by level, or Laser), `spawnEnemy` / `spawnBoss`, `updateBoss` with pattern functions in `BOSS_PATTERNS`, `applyPowerUp`, `useBomb`, `addScore` / `breakChain` (kill-chain multiplier), `loseLife` / `endGame`, `togglePause`.
- **Stages**: `KILLS_PER_STAGE` kills trigger a boss; `stage` controls enemy gating, boss choice (`(stage - 1) % BOSSES.length`), and boss HP (`70 + stage * 35`, scaled by difficulty and boss multiplier).
- **Audio**: Web Audio API synthesis (`beep`, `noiseBurst`, `sfx` object). No audio files. Audio starts on first user gesture via `ensureAudio()`.
- **Rendering**: all drawing is 2D canvas (`drawPlane`, `drawBossShip`, `drawClouds`, `draw`). HUD and overlays are DOM elements styled in the `<style>` block.
- **Accessibility**: a polite live region (`srLive`) is written through `announce()`. Reduced motion is honored from the `prefers-reduced-motion` media query and a user toggle.

## Controls

- Move: arrow keys or WASD; mouse/pointer moves the ship on canvas; touch joystick on mobile.
- Fire: Space (held) or mouse button / fire button.
- Smart bomb: X or Shift, or the bomb button.
- Pause: P or Escape, or the pause button.
- Mute and reduced-motion toggles are on-screen buttons (`muteBtn`, `motionBtn`).

## Conventions

- Keep the game self-contained in `index.html`. Do not add external scripts or stylesheets without a clear reason. Any CDN script must use a pinned version.
- Preserve the existing style: 2-space indentation, single quotes in JS, `const` / `let`, and IIFE scoping. Do not leak globals.
- Game balance lives in the config tables. Prefer changing those values over hard-coding numbers in logic.
- New `localStorage` keys should use the `skyfighter.` prefix and be wrapped so the game still runs when storage is unavailable.
- Keep the layout working on phone-sized viewports (`viewport-fit=cover`, safe-area insets, touch controls).

## Verification

There are no automated tests. For changes to gameplay or rendering, open the page in a browser and play through at least one stage, a boss fight, and a game over. Check the browser console for errors. When possible, use a headless browser to confirm the canvas renders without exceptions.

## Git

- Development branch: `claude/gifted-tesla-h86on5`. Commit and push there.
- Do not open pull requests unless the user asks for one.
