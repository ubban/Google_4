# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small static web project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-'em-up rendered on an HTML `<canvas>`. The whole game lives in one self-contained file, `index.html` (~1,670 lines: inline `<style>`, markup, and an inline `<script>`). There is no build step, no package manager, and no external dependencies.

Files:

- `index.html` — the entire game (markup, CSS, and JavaScript).
- `README.md` — a one-line title placeholder.
- `CLAUDE.md` — this file.

## Running the project

There is nothing to install or compile. Open the file directly in a browser:

```bash
xdg-open index.html        # Linux desktop
open index.html            # macOS
```

Or serve the directory with any static server (for example `python3 -m http.server` and then visit `http://localhost:8000`). Serving over HTTP is useful when testing on a phone.

## Architecture of `index.html`

The file is organized as one IIFE-style script with these regions, roughly in order:

1. **Head/meta** — viewport meta disables user zoom (mobile-first), `theme-color`, and an inline SVG favicon. Styles use `color-scheme: dark` and a fixed full-screen `#container` that centers `#gameCanvas`.
2. **Markup** — the canvas, HUD elements (`#hud`, hearts and bomb indicators, stage banner, combo pop), mobile touch controls (joystick zone, FIRE and BOMB buttons), the mute and motion toggles, and the start/difficulty overlay (`#controlsHint` describes controls).
3. **Persistent settings** — stored in `localStorage` under these keys:
   - `skyfighter.bestScore`
   - `skyfighter.muted`
   - `skyfighter.difficulty`
   - `skyfighter.reducedMotion`
4. **Audio** — a Web Audio helper (`ensureAudio`, `beep`, `noiseBurst`, `panFor`). Audio is created lazily on the first user gesture, which browsers require.
5. **UI helpers** — `announce` (screen-reader live text), `renderHearts`, `renderBombs`, `flashHit`, `flashBomb`, `showComboPop`, `showStageBanner`, `screenShake`, and `setDifficulty`.
6. **Input** — keyboard (`keydown`/`keyup` on `window`, populating a `keys` map keyed by `KeyboardEvent.code`), touch (joystick and buttons with `passive: false` so `preventDefault` works), and mouse (canvas steering and click-to-fire). `resize()` scales the canvas to the viewport.
7. **Game state and logic** — `resetGame`, `update(dt)`, `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, `applyPowerUp`, `fireWeapon`, `useBomb`, `addScore`/`breakChain` (combo system), `loseLife`, `killBoss`, `endGame`, and `togglePause`.
8. **Boss patterns** — a family of `fire*` functions (`fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`, `fireCross`, `fireHomingSeeded`, `fireDoubleRing`) driven by `updateBoss`.
9. **Rendering** — `draw()` and its helpers (`drawPlane`, `drawBossShip`, `drawClouds`). Drawing is done entirely with canvas 2D primitives; there are no image assets.
10. **Main loop** — `loop(now)` drives `update` and `draw` each frame. `trackPerf` tracks frame timing.

When making changes, keep to this structure: put new game-logic functions near related logic, new drawing code in the rendering section, and any new persisted setting alongside the existing `STORAGE_*` constants.

## Conventions

- **Single file.** Keep the game in `index.html` unless the user asks for a split. Do not introduce a bundler, framework, or package.json without being asked.
- **No external network dependencies.** Don't add remote scripts, fonts, or images. The favicon is an inline data URI; keep it that way.
- **Use `KeyboardEvent.code`** (for example `KeyP`, `Space`) rather than `key`, matching the existing handlers so layouts stay consistent.
- **Guard storage access.** Reads and writes to `localStorage` should tolerate being unavailable (private mode, blocked storage). Wrap them in try/catch if you add new ones.
- **Respect reduced motion.** The `reducedMotion` setting exists for a reason. New screen shakes, flashes, or particle-heavy effects should check it.
- **Mobile first.** The layout must work at phone width with touch controls. Keep `touch-action: none` on the game surface and don't add scrolling content to the canvas area.
- **Accessibility.** Announce important state changes through the existing `announce()` helper, not only through visuals.

## Controls (for reference when testing)

- Mouse: move to steer, click to fire.
- Arrows / WASD: move. Space: fire.
- X or Shift: smart bomb.
- P or Esc: pause.
- Touch: drag on the left to fly, tap FIRE, tap BOMB.

## Testing

There is no automated test suite or linter in the repo. Verify changes by:

1. Opening `index.html` in a browser and playing through at least one stage, including a boss fight.
2. Checking pause/resume, bomb use, and game over, then restarting.
3. Toggling mute, difficulty, and reduced motion, and reloading to confirm they persist.
4. Checking the layout at phone width (for example using browser device emulation) and that touch controls respond.
5. Watching the browser console for errors while playing.

If you add a test harness later, document how to run it here.

## Git workflow

- Default development branch for this session: `claude/gifted-tesla-mehlmf`.
- Commit with clear messages describing the gameplay or code change.
- Do not open pull requests unless the user explicitly asks.
