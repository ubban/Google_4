# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

`Google_4` is a small, dependency-free static web project. Its only game is **Sky Fighter**, a Raiden-style vertical shoot-'em-up built as a single-page HTML5 canvas app.

Files:

- `index.html` (~1,670 lines): the entire game. Inline `<style>`, the markup for the HUD and overlays, and one inline `<script>` IIFE containing all game logic.
- `README.md`: placeholder title only.

There is no build system, package manager, test suite, linter, or CI config. Do not add one unless asked.

## Running it

Open `index.html` directly in a browser, or serve the directory with any static server, for example `python3 -m http.server`. No install step is needed.

## Architecture of `index.html`

- **Structure:** all CSS is in one `<style>` block, the DOM is in `<body>` (`#gameCanvas`, `#overlay`, HUD elements, `#touchControls`), and the script is a single `(function () { 'use strict'; ... })()`. Nothing is exported and there are no globals to keep in sync.
- **Loop:** one `requestAnimationFrame` loop. `dt` is clamped to 50 ms. Each frame runs `update(dt)` then `draw()`, and only while `running && !paused`.
- **Entities:** the player, enemies (`ENEMY_TYPES`: grunt, interceptor, tank), bullets, power-ups, explosions, and bosses are plain arrays and objects mutated in `update`.
- **Difficulty:** `DIFFICULTIES` (`easy` / `normal` / `hard`) sets spawn rates, enemy speed, shot chance, starting lives and bombs, and boss HP multiplier. Changing a value here changes game balance everywhere it is used.
- **Stages:** `KILLS_PER_STAGE` kills advance the stage. `THEMES` supplies per-stage palettes. `BOSSES` defines the stage bosses.
- **Boss attacks:** `BOSS_PATTERNS` is an array of pattern sequences built from helpers such as `fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`, `fireCross`, `fireHomingSeeded`, and `fireDoubleRing`.
- **Power-ups:** `applyPowerUp` handles `life`, `bomb`, and `weapon` types. Weapons are Vulcan and Laser, each with 3 levels.
- **Scoring:** `addScore` applies a kill-chain multiplier that `breakChain` resets.
- **Audio:** Web Audio, created lazily by `ensureAudio()` on the first user gesture. Sounds come from `beep` and `noiseBurst`. Muting is persisted.
- **Persistence:** `localStorage` keys are prefixed `skyfighter.` (`bestScore`, `muted`, `difficulty`, `reducedMotion`). Every read is currently unguarded, so wrap any new storage access in try/catch, since storage can be blocked or throw.
- **Accessibility:** `prefers-reduced-motion` is honored by default and can be toggled in the UI. `announce()` writes to the `srLive` live region.
- **Responsive input:** `resize()` scales a fixed `480x720` logical canvas (`BASE_W`, `BASE_H`) to the viewport. Touch devices get a joystick and fire and bomb buttons.

## Controls

- Move: arrow keys or WASD. Touch: drag the joystick.
- Fire: hold Space. Touch: hold the fire button.
- Bomb: `X` or Shift. Touch: bomb button.
- Pause: `P` or Escape.

## Conventions

- Keep the game as a single self-contained HTML file unless the user asks for a split. Do not introduce external CDNs, frameworks, or bundlers without asking.
- Match the existing style: `const` and `let`, arrow functions for callbacks, two-space indentation, and section comments for grouped logic.
- Tune game balance through the named constant tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `BOSS_PATTERNS`) rather than scattering magic numbers.
- Preserve the `reduced motion` and screen-reader hooks when changing visuals or messages.
- Touch and mouse input paths must both keep working. Test changes to input code on both if you can.

## Verification

There are no automated tests. For changes to gameplay or rendering, open `index.html` in a headless browser (Playwright is available in the cloud environment, using `/opt/pw-browsers/chromium` if a pinned version needs it) and confirm the page loads without console errors, the start overlay works, and the changed behavior runs. Say plainly in the summary when you could not verify something this way.

## Git

- Develop on the branch the session specifies, currently `claude/gifted-tesla-dx702k`. Do not push to other branches without permission.
- Do not open a pull request unless the user asks for one.
