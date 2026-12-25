# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo is **Sky Fighter**, a single-file, Raiden-style vertical shoot-'em-up game.

- Everything lives in `index.html`: markup, CSS (inline `<style>`), and JavaScript (inline `<script>`), plus a canvas-based game loop.
- There is no build step, no package manager, no bundler, and no framework. Dependencies: none.
- `README.md` is a stub and contains no setup instructions.

## Running the game

No build is needed. Open `index.html` directly in a browser, or serve the directory with any static server, for example:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000
```

There are no automated tests and no linter configured. Verify changes by playing the game in a browser (desktop and a mobile-sized viewport), and check the browser console for errors.

## Code layout inside `index.html`

Rough order, top to bottom:

1. **`<head>`**: meta tags, inline SVG favicon, and the `<style>` block. The page is dark-themed (`color-scheme: dark`), uses `touch-action: none`, and disables text selection because it is a full-screen game.
2. **Markup**: `#container` wraps `<canvas id="gameCanvas">` and overlays. HUD elements (`#hud`, `#hearts`, `#bombs`, `#weaponStat`, `#multStat`, `#bossBarWrap`), `#stageBanner`, `#comboPop`, `#flash`, `#vignette`, touch controls (`#touchControls`, `#joystickBase`, `#fireBtn`, `#bombBtn`), and the start/pause overlay (`#overlay`, `#overlayCard`, `#diffRow`, `#controlsHint`). `#srLive` is a screen-reader live region.
3. **Script constants** (around line 460 onward):
   - `STORAGE_*` keys for `localStorage`: best score, mute, difficulty, reduced motion. All are prefixed `skyfighter.`.
   - `DIFFICULTIES` (`easy`, `normal`, `hard`): spawn rates, enemy speed, enemy shoot chance, starting lives, starting bombs, and boss HP multiplier.
   - `KILLS_PER_STAGE` (18), `THEMES` (stage backgrounds), `ENEMY_TYPES`, `BOSSES` (name, colors, HP multiplier), and `BOSS_PATTERNS`.
   - `BASE_W = 480`, `BASE_H = 720`: the logical play-field size. The canvas scales to fit the window.
4. **Audio**: a lazily created `AudioContext` (`ensureAudio()`), with `sfx.*` helpers built from oscillators and noise (`beep`, `noiseBurst`, `EXPLODE_SFX`). Audio starts only after a user gesture.
5. **Game state and systems**: enemies, bullets, power-ups, combo chain (`breakChain`, `showComboPop`), bombs (`useBomb`, `flashBomb`), weapons (`fireWeapon` and the `fire*` pattern functions such as `fireRadial`, `fireCross`, `fireSpiralBurst`, `fireHomingSeeded`), bosses (`spawnBoss`, `updateBoss`, `killBoss`), particles and screen shake, and `trackPerf` (frame-time tracking).
6. **Input**: keyboard (`keys[e.code]`), mouse (`canvas` mousemove and mousedown), touch (`moveZone` joystick and `fireBtn`/`bombBtn`), and `resize`/`orientationchange`.
7. **Main loop**: `loop(ts)` drives `update(dt)` then `draw()` via `requestAnimationFrame`. Pause is handled by `togglePause()`.

## Controls (keep in sync with `#controlsHint`)

- Mouse: move to steer, click to fire.
- Arrow keys or WASD: move. Space: fire. X or Shift: bomb. P or Esc: pause.
- Touch: drag on the left to fly, tap FIRE, tap BOMB.

If you change a key binding, update the `#controlsHint` text and the `keydown` handler together.

## Conventions and guidelines

- **Keep it a single file** unless the user asks to split it. Don't introduce a build system, package manager, or external dependencies without asking.
- **Match the existing style**: 2-space indentation, single quotes in JS, `const` for constants and `let` for mutable state, and `UPPER_SNAKE_CASE` for config tables.
- **Put tunable numbers in the config tables** (`DIFFICULTIES`, `BOSSES`, `ENEMY_TYPES`, `KILLS_PER_STAGE`) rather than hard-coding them in logic.
- **Frame-rate independence**: game logic uses `dt` from the loop. Keep new movement and timers scaled by `dt`.
- **Respect the reduced-motion setting**: check `reducedMotion` before adding screen shake, flashes, or heavy particle effects.
- **Respect mute**: route all sounds through the existing `sfx` helpers so the mute toggle applies.
- **Persistence**: store settings only through the existing `STORAGE_*` keys, and wrap `localStorage` access so it fails safely (private mode, disabled storage).
- **Touch and mobile**: every new control needs a touch path as well as keyboard and mouse. Keep the `touch-action: none` behavior intact on the canvas and controls.
- **Accessibility**: announce important state changes (stage start, boss, game over) through `#srLive`, as the existing code does.

## Verification checklist

Before reporting a change as done:

1. Load `index.html` in a browser with no console errors.
2. Start a game, then check the affected feature: movement, firing, bombs, scoring, stage transitions, boss fights, pause and resume, and game over.
3. Confirm the best score, mute, difficulty, and reduced-motion settings persist across reloads.
4. Check the layout at a desktop size and a narrow mobile size, and confirm the HUD still fits.
5. If you changed controls, update `#controlsHint` and check both keyboard and touch.

## Git

- Development branch for this work: `claude/gifted-tesla-ka0f6w`.
- Write clear, present-tense commit messages that describe the change.
- Do not open a pull request unless the user asks for one.
