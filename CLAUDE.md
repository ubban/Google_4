# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

`Google_4` is a small static web project. Its only real content is **Sky Fighter**, a
Raiden-style vertical shoot-'em-up that runs entirely in the browser.

Files:

- `index.html` (~1,670 lines): the whole game. Inline `<style>`, inline markup, and one
  inline `<script>` wrapped in an IIFE with `'use strict'`. No external assets, no network calls.
- `README.md`: a one-line title. Nothing else documents the project yet.

There is no build step, no package manager, no bundler, no test suite, and no linter
configured. Do not add any of these unless the user asks.

## Running it

Open `index.html` in a browser, or serve the directory with any static server, for example:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000/
```

## Structure of `index.html`

1. **`<head>`**: viewport meta (no user scaling, `viewport-fit=cover` for notches), theme color,
   and an inline SVG favicon.
2. **`<style>`**: all styling, including the `.reduced-motion` body class and touch-control layout.
3. **Markup**: `#container` holds the `<canvas id="gameCanvas">`, screen-flash and vignette layers,
   the HUD (`#hud`: score, best, multiplier, weapon, hearts, bombs), the boss bar (`#bossBarWrap`),
   combo and stage banners, the top bar (mute, reduced motion, pause), an `aria-live` region
   (`#srLive`), touch controls (`#touchControls`), and the start/pause overlay (`#overlay`).
4. **Script**, in this order inside the IIFE:
   - DOM lookups (all by id) and `STORAGE_*` keys (`skyfighter.*` in `localStorage`).
   - Adaptive quality: `trackPerf` samples frame times and steps `quality` between 0 (full), 1, and 2 (low).
   - Config tables: `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES` (one per stage, cycling),
     `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six bosses).
   - Audio: a lazily created `AudioContext` (`ensureAudio`), with `beep` and `noiseBurst` helpers
     and an `sfx` object. Mute is persisted.
   - Input: keyboard (`keys` map), a virtual joystick and fire/bomb buttons for touch, and mouse
     steering and firing on the canvas.
   - Game state and loop: `resetGame`, `update(dt)`, `draw()`, and `loop(now)` driven by `requestAnimationFrame`.
   - Gameplay systems: enemy spawning, the `BOSS_PATTERNS` bullet patterns, `applyPowerUp`
     (life, bomb, weapon), score multiplier and combo chain (`addScore`, `breakChain`),
     `useBomb`, `loseLife`, `endGame`, `togglePause`.

## Controls (for reference when testing)

| Action | Keyboard | Mouse / touch |
| --- | --- | --- |
| Move | Arrows / WASD | Mouse: move to steer. Touch: drag left zone |
| Fire | Space | Hold mouse button / hold FIRE |
| Bomb | X or Shift | BOMB button |
| Pause | P or Esc | Pause button |

## Gameplay constants worth knowing

- Difficulty (`easy`, `normal`, `hard`) changes spawn rate, enemy speed, enemy fire chance, starting
  lives and bombs, and boss HP multiplier. The choice is saved under `skyfighter.difficulty`.
- Stages advance every `KILLS_PER_STAGE` (18) kills. Each stage ends with a boss. Both the boss
  (`BOSSES[(stage - 1) % 6]`) and the background theme (`THEMES[(stage - 1) % 6]`) cycle with the stage number.
- Weapons: `vulcan` and `laser`, each with levels 1 to 3. Collecting a weapon power-up past level 3
  switches weapon and resets the level to 1.
- Best score is saved under `skyfighter.bestScore`. Reduced motion is saved under
  `skyfighter.reducedMotion`, and defaults to the OS `prefers-reduced-motion` setting.

## Conventions

- Keep the game in a single self-contained `index.html` unless the user asks to split it.
  Do not introduce external dependencies, CDNs, or network requests.
- Keep the code style already in use: `const` and `let`, arrow functions for callbacks,
  two-space indentation, and short section comments such as `// ---------- Section ----------`.
- Preserve the IIFE and `'use strict'`. Game code should not leak globals.
- Any new user-facing text should keep the existing `announce()` / `#srLive` pattern for screen
  readers where it fits.
- Respect `reducedMotion` for new screen shake, flashes, or pulsing effects. Use the existing
  `screenShake` and `flashHit` helpers as the model.
- Do not commit `node_modules`, build output, or editor files. The repo does not currently ignore them.

## Verifying changes

There are no automated tests. For gameplay or UI changes:

1. Serve the page locally and open it in a desktop browser.
2. Check the start overlay, each difficulty, a full run through at least one stage boss, pause and
   resume, game over, and the best-score update.
3. For touch changes, test in a mobile-sized viewport (the layout uses `BASE_W` 480 by `BASE_H` 720,
   scaled by `resize()`).
4. Check the console for errors.

## Git

- Development happens on the `claude/gifted-tesla-flkw1x` branch. Do not push to `main` without
  explicit permission.
- Commit messages are short and imperative, following the existing history
  (for example, "Add Sky Fighter: Raiden-style vertical shoot-em-up game").
