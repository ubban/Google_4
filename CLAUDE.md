# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small, dependency-free browser game called **Sky Fighter**: a Raiden-style vertical shoot-'em-up. The entire game ships as one file:

- `index.html` — inline CSS, inline JavaScript, and an HTML `<canvas>` (`#gameCanvas`). No external scripts, stylesheets, or fonts are loaded.
- `README.md` — a one-line project title.

There is no build step, package manager, bundler, test suite, or linter. To run the game, open `index.html` in a browser (or serve the directory with any static file server).

## Repository layout

```
index.html   # The whole game (~1,670 lines)
README.md    # Project title
CLAUDE.md    # This file
```

Keep the game as a single self-contained HTML file unless the user asks for a split. Do not add external CDN dependencies without an explicit request.

## Structure of `index.html`

The inline `<script>` is organized roughly as follows (names as they appear in the file):

- **Persistence keys** — `STORAGE_BEST`, `STORAGE_MUTE`, `STORAGE_DIFF`, `STORAGE_REDUCED` (all prefixed `skyfighter.`), read and written via `localStorage`.
- **Tuning data** — `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES`, `ENEMY_TYPES`, `BOSSES`. Balance changes usually belong here.
- **Audio** — Web Audio API helpers `ensureAudio`, `beep`, `noiseBurst`, `panFor`. Audio is created lazily on the first user gesture.
- **HUD and feedback** — `renderHearts`, `renderBombs`, `flashHit`, `flashBomb`, `showComboPop`, `showStageBanner`, `screenShake`, `announce` (screen-reader announcements).
- **Layout and input** — `resize` (fits a `BASE_W × BASE_H` = 480 × 720 logical canvas), joystick and touch handlers, mouse handlers, and keyboard handlers on `window`.
- **Game state** — top-level `let` variables (`score`, `lives`, `bombCount`, `stage`, `chain`, `multiplier`, etc.), reset by `resetGame()`.
- **Simulation** — `update(dt)` is the main per-frame step; `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, `applyPowerUp`, `useBomb`, `fireWeapon`, and `breakChain` drive gameplay.
- **Boss patterns** — `fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`, `fireCross`, `fireHomingSeeded`, `fireDoubleRing`.
- **Rendering** — `drawPlane`, `drawBossShip`, plus particle and explosion helpers. `trackPerf` adjusts a `quality` level (0 full, 1 medium, 2 low) when frame times slip.

Persisted state that should survive reloads uses the `skyfighter.*` localStorage keys. Do not rename these keys without a migration, or players lose their saved best score and settings.

## Working conventions

- **Preserve the single-file design.** Keep CSS in the `<style>` block and JS in the `<script>` block of `index.html`.
- **Mobile and desktop parity.** The game supports touch (joystick plus fire and bomb buttons) and keyboard/mouse. A change to input handling usually needs to be checked on both.
- **Respect reduced motion and mute.** Visual effects such as screen shake and vignette flashes are gated by the reduced-motion setting, and audio by the mute setting. New effects should honor both.
- **Accessibility.** Use the existing `announce()` helper for important state changes that need to reach screen readers.
- **Frame-rate independence.** Gameplay logic takes a `dt` argument in `update(dt)`. Keep movement and timers based on `dt`, not frame counts.
- **Keep the HUD readable at phone width.** The HUD uses `clamp()` sizing and wraps; verify changes to it at narrow viewports.

## Verification

There is no automated test suite. When changing gameplay or UI:

1. Open `index.html` in a browser and play through at least one stage, including a boss.
2. Check both keyboard/mouse and touch-emulation input if input code changed.
3. Check the browser console for errors.
4. Confirm that the best score, mute, difficulty, and reduced-motion settings still persist across a reload.

If a change adds tooling (tests, a linter, a build), document the commands in this file in the same change.

## Git

- Default development branch for this repository's remote work: `claude/gifted-tesla-etwnzt`.
- Commit messages should be short, imperative, and describe the gameplay or repo change (for example, `Add Sky Fighter: Raiden-style vertical shoot-em-up game`).
- Do not commit secrets or local settings files.
