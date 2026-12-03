# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this project is

**Sky Fighter** — a Raiden-style vertical shoot-'em-up that runs in the browser on an HTML5 `<canvas>`. Players switch weapons, drop smart bombs, and fight stage bosses.

The whole game is one file: `index.html`. It contains the markup (~lines 1–420), the CSS in an inline `<style>` block (~lines 10–421), and the game logic in one inline `<script>` IIFE (~lines 422–1669).

## Repository layout

```
index.html   # The entire game: markup, CSS, and JS
README.md    # Minimal project readme
CLAUDE.md    # This file
```

There is no `package.json`, build step, bundler, linter, test suite, or external dependency. Nothing needs to be installed.

## Running and testing

- **Run:** open `index.html` directly in a browser. No server is required.
- **Test:** there is no automated test suite. Verify changes by playing the game in a browser. Cover at least: start, a full weapon cycle, a bomb, pause/resume, game over, and the difficulty buttons. Check touch controls too if the change touches input or layout.
- Do not add a build system, framework, or npm dependency unless the user asks for one. Keeping it a single static file is intentional.

## Code structure (inside the main `<script>` IIFE)

- **Config tables** near the top of the script: `DIFFICULTIES` (spawn rates, enemy speed, lives, bombs, boss HP multiplier), `THEMES` (stage backgrounds, cycled per stage), `ENEMY_TYPES` (`grunt`, `interceptor`, `tank`, with the stage each unlocks at), `BOSSES` (name, colors, HP multiplier), and `KILLS_PER_STAGE` (18). Tune gameplay here rather than hard-coding numbers in functions.
- **Persistence:** `localStorage` keys are prefixed `skyfighter.` (`bestScore`, `muted`, `difficulty`, `reducedMotion`). Keep that prefix for any new key.
- **Audio:** Web Audio API, built lazily by `ensureAudio()`. Sound effects are built from `beep()` and `noiseBurst()`, and `sfx` groups them by event. Audio must start from a user gesture, so `ensureAudio()` is called from input handlers.
- **Game state:** top-level `let`s around line 865 (`score`, `lives`, `running`, `paused`, `gameOver`, and so on). `resetGame()` initializes the player and entity arrays, and `update(dt)` / `draw()` run each frame.
- **Main loop:** `loop(now)` at the bottom computes a clamped `dt` (max 0.05 s), calls `trackPerf(dt)`, and runs `update` then `draw` only when `running && !paused`.
- **Performance scaling:** `trackPerf` watches frame times and sets `quality` (0 full, 1 medium, 2 low). Respect this when adding particles or other per-frame effects.
- **Bosses:** `spawnBoss()` and `updateBoss(dt)`, with attack patterns `fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`, `fireCross`, `fireHomingSeeded`, and `fireDoubleRing`. Boss HP and bar live in `#bossBarWrap`.
- **HUD:** DOM elements at the top of the script (`#hud`, `#hearts`, `#bombs`, `#weaponStat`, `#multStat`). Update them through the `render*` helpers and `scoreEl` / `bestEl` and similar references, not by querying the DOM inside the loop.

## Controls

| Action | Keyboard | Touch |
| --- | --- | --- |
| Move | Arrow keys or WASD | Joystick (left zone) |
| Fire | Space (hold) | FIRE button (hold) |
| Smart bomb | X or Shift | BOMB button |
| Pause | P or Escape | ⏸ button |
| Mute | — | 🔊 button |
| Reduced motion | — | 🎆 button (disables shake, flash, pulse) |

Weapon power-ups toggle between `vulcan` and `laser` (see the `type === 'weapon'` branch in the pickup handler).

## Conventions

- **Keep it single-file and dependency-free.** New code goes into the existing `index.html` unless the user asks for a split.
- **Match the existing style:** 2-space indentation, single quotes in JS, `const` by default, and small named functions grouped by concern. Keep CSS in the `<style>` block, using hex colors and `clamp()` for responsive sizing.
- **Respect the scaling model.** The canvas is a fixed `BASE_W × BASE_H` (480 × 720) and `resize()` scales it to fit. Coordinates and sizes are in base units, not CSS pixels.
- **Accessibility:** announce important game events through `announce()`, which feeds the `#srLive` live region. Keep the reduced-motion path working when you add shake, flash, or pulse effects. Honor `prefers-reduced-motion` as the default.
- **Mobile first:** the page uses `touch-action: none` and `user-select: none`, and the layout must work at phone width without scrolling. Test in a touch-emulated viewport when you change controls or HUD layout.
- **Don't break the game-over and high-score flow:** `bestScore` updates and `newBestEl` shows when a new record is set. Keep the best-score write alongside any change to the scoring path.

## Things to be careful about

- The `localStorage` reads and writes at the top of the script are not wrapped in try/catch. Private-browsing or blocked-storage environments can throw. If you touch storage, consider guarding it.
- The `pauseBtn` and the `Escape` key both call `togglePause()`. Keep the two paths in sync when changing pause behaviour.
- The `#hud` and `#hearts` markup is rebuilt by `renderHearts` / `renderBombs`. Avoid storing references to those child nodes.

## Git

- Develop and push on the branch the session specifies. Don't push to other branches without explicit permission.
- Write clear, present-tense commit messages that describe the gameplay or code change.
- Don't create pull requests unless the user explicitly asks.
