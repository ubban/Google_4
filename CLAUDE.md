# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a single-page HTML5 canvas game called **Sky Fighter**, a Raiden-style vertical shoot-'em-up. The entire game lives in one file, `index.html` (~1,670 lines): inline CSS in `<style>`, markup in `<body>`, and one IIFE in a single `<script>` block. There is no build step, no bundler, no package manager, and no test suite. `README.md` is a placeholder.

## Running and verifying

- Open `index.html` directly in a browser. Nothing needs to be installed or compiled.
- There are no automated tests or linters configured. Verify changes by loading the page and playing: start a game, fire, use a bomb, pause, and reach a stage boss if the change touches that logic.
- For scripted checks, use the pre-installed Chromium via Playwright (`require('playwright')`, `chromium.launch()` with no options). Do not run `playwright install`.
- Test both desktop and mobile layouts when touching controls, HUD, or the overlay. The page is designed for phones (viewport meta disables zoom, `touch-action: none`, safe-area insets).

## Code architecture

All game code sits inside one IIFE in `index.html`. Major sections, roughly in file order:

- **Constants and persistence** (~L463–525): `STORAGE_*` keys, `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES`, `ENEMY_TYPES`, `BOSSES`. Persisted state uses `localStorage` with keys prefixed `skyfighter.` (`bestScore`, `muted`, `difficulty`, `reducedMotion`).
- **Audio** (~L545–680): lazily created `AudioContext` via `ensureAudio()`, with `beep()` and `noiseBurst()` helpers. Audio is created only after a user gesture.
- **UI helpers** (~L680–750): HUD rendering (hearts, bombs), hit/bomb flashes, combo pops, stage banners, screen shake, mute and difficulty toggles.
- **Input** (~L753–865): canvas resize to `BASE_W` × `BASE_H` (480 × 720) with scaling, keyboard, virtual joystick and fire/bomb buttons for touch, and mouse steering.
- **Game state** (~L871–912): `resetGame()` initializes all mutable state.
- **Drawing primitives** (~L913–1020): `drawPlane`, `drawBossShip`, clouds, and the rest of the rendering code.
- **Spawning and combat** (~L1022–1150): enemies, bosses, power-ups, explosions, scoring with a kill-chain multiplier, bombs, and weapon firing.
- **Update loop** (~L1148–1303): `update(dt)` handles movement, collisions, and wave progression.
- **Boss AI** (~L1372–1455): `BOSS_PATTERNS` are bullet-pattern functions (`fireRadial`, `fireAimedSpread`, `fireCross`, and so on) used by `updateBoss`.
- **Game flow** (~L1456–1506): `loseLife`, `endGame` (writes best score), `togglePause`.
- **Render and loop** (~L1507–1665): `draw()` and `loop(now)`. `dt` is clamped to 0.05 s. `update` and `draw` run only while `running && !paused`.

Key facts:

- Game logic and rendering use a fixed logical coordinate space (`BASE_W` × `BASE_H`). Keep new entities and HUD positions in that space; the canvas is scaled to fit.
- Time-based behavior must use `dt`, not frame counts, so it stays consistent across refresh rates.
- Gameplay tuning (speeds, spawn rates, difficulty multipliers, boss HP) is in the constant tables at the top of the script. Prefer changing those over hard-coding numbers in the logic.

## Controls (keep these in sync with the on-screen hint)

- Move: mouse, Arrow keys, or WASD. Touch: drag on the left zone.
- Fire: Space (held), or hold the mouse, or the FIRE button.
- Bomb: X or Shift, or the BOMB button.
- Pause: P or Escape.
- The control hint text is in `#controlsHint` (~L417). Update it whenever a binding changes.

## Conventions

- Keep the game as a single self-contained HTML file unless the user asks for a restructure. Do not add a build system, framework, or external dependencies without asking.
- Match the existing style: `const` and `let`, semicolons, two-space indentation, and everything inside the IIFE scope. Do not add globals.
- Use the existing `skyfighter.*` naming for any new persisted key.
- Keep UI changes working at phone width. Do not introduce horizontal page scroll; the body is `overflow: hidden` by design.
- Preserve the `prefers-reduced-motion` / in-game reduced-motion option when adding screen shake, flashes, or particle effects. Gate new motion effects on `reducedMotion`.
- Keep the `announce()` helper in mind for any new state change that should be announced to assistive tech.

## Git workflow

- Develop on the branch assigned for the session (currently `claude/gifted-tesla-t9inso`). Do not push to other branches without explicit permission.
- Do not open a pull request unless the user asks for one.
- Commit messages should describe the gameplay or UI change in the imperative mood, with a short body listing notable details, matching the style of the existing history.
