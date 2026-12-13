# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs as a single-page HTML5 canvas game.

- `index.html` — the entire game: markup, CSS (inline `<style>`), and JavaScript (inline `<script>`, wrapped in one IIFE). About 1,670 lines.
- `README.md` — minimal project readme.
- No build step, package manager, test suite, or linter is configured. There is no `package.json`.

To run the game, open `index.html` in a browser (or serve the directory with any static server).

## Architecture of `index.html`

The file is organized top to bottom as: `<head>` meta and inline CSS, the HUD/overlay/controls markup, then one `<script>` IIFE containing all logic.

Key sections inside the script, roughly in order:

- **Storage keys** (`STORAGE_*`): all persisted state goes through `localStorage` under the `skyfighter.*` prefix (`bestScore`, `muted`, `difficulty`, `reducedMotion`). Reads and writes are not wrapped in try/catch; keep that in mind if you touch them, since storage can throw in some privacy modes.
- **Adaptive performance** (`trackPerf`, `quality`): a rolling frame-time average steps render quality between full, medium, and low.
- **Audio** (`ensureAudio`, `beep`, `noiseBurst`, `sfx`): Web Audio synthesized sounds, no audio files. Audio is created lazily on the first user gesture.
- **Difficulty** (`DIFFICULTIES`): `easy`, `normal`, `hard`, each setting spawn timing, enemy speed, enemy fire chance, starting lives and bombs, and boss HP multiplier.
- **Stages** (`KILLS_PER_STAGE`, `THEMES`, `BOSSES`): a stage ends after 18 kills, then a boss fight. Each stage cycles through the sky themes and boss designs by `(stage - 1) % length`. Boss HP scales as `70 + stage * 35`, times the difficulty multiplier.
- **Enemies and bosses** (`ENEMY_TYPES`, `spawnEnemy`, `spawnBoss`, `updateBoss`, `fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`, `fireCross`, `fireHomingSeeded`, `fireDoubleRing`): bosses use a set of bullet-pattern helpers.
- **Weapons and bombs** (`fireWeapon`, `useBomb`, `applyPowerUp`): two weapons, `vulcan` (default) and `laser`, toggled by the weapon power-up. Player `level` tracks power. Smart bombs clear the screen and damage bosses.
- **Scoring** (`addScore`, `breakChain`): a kill-chain multiplier that resets via `breakChain`.
- **Game loop** (`update(dt)`, `draw()`, `loop(now)`): `update` handles simulation, `draw` handles rendering, and `loop` drives both with `requestAnimationFrame`.
- **Input**: keyboard (arrows/WASD to move, Space or hold-to-fire, X/Shift for bomb, P/Escape to pause), mouse on the canvas, and touch controls (virtual joystick plus fire and bomb buttons). - **Accessibility**: a live region (`srLive`, via `announce`) announces stage changes, boss defeat, and game over. The `motionBtn` toggle sets reduced motion, which disables screen shake, hit flash, and pulse effects (checked in `screenShake` and the flash helpers).

## Working conventions

- **Keep it a single file** unless the user asks for a restructure. Inline CSS and JS are intentional; do not add a bundler or external dependencies without asking.
- **Preserve the mobile layout.** The viewport meta disables zoom, the canvas scales with `resize`, and `touch-action: none` is set. Check touch changes at phone width.
- **Frame-rate independence.** Movement and timers use the `dt` passed to `update`. Keep new timers in the same units.
- **Keep the storage keys stable.** Renaming a `skyfighter.*` key silently resets a player's saved best score or settings.
- **Audio starts on user gesture.** Any new sound must go through `ensureAudio()` so browsers do not block it.
- **Visual style:** shaded planes, glowing bullets, parallax clouds, and a pill-style HUD. Match the existing palette and the `THEMES` gradients when adding stages or effects.

## Verifying changes

There is no automated test suite. To check a change:

1. Open `index.html` in a browser and check the browser console for errors.
2. Play through at least one full stage, including the boss fight, on each difficulty you touched.
3. Test pause (P/Escape), bomb, weapon power-up pickup, and game over with the best-score update.
4. For touch or layout changes, check at phone width in device emulation.

If you add tooling later (a test runner, a linter, or a build), update this section with the exact commands.

## Git

- Develop on the branch the environment specifies. Do not push to other branches without explicit permission.
- Do not create pull requests unless the user asks for one.
- Commit messages should describe the gameplay or code change in plain language.
