# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small static web project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in the browser.

- `index.html` — the entire game: inline `<style>`, markup, and one inline `<script>` (about 1,670 lines). There is no build step, no bundler, no package manager, and no external dependencies.
- `README.md` — a one-line placeholder.

There is no test suite, linter, or CI configuration in the repository.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server, for example:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000/
```

## Architecture of `index.html`

Everything lives in one inline script. Key pieces, roughly in file order:

- **Persistence keys** (`STORAGE_*`): `localStorage` keys `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`. Reads are not wrapped in try/catch, so keep that in mind if you change them.
- **`DIFFICULTIES`**: `easy` / `normal` / `hard` tuning (spawn rates, enemy speed, enemy fire chance, starting lives, starting bombs, boss HP multiplier).
- **`KILLS_PER_STAGE`** (18) and **`THEMES`** / **`BOSSES`**: stage progression and boss definitions. Boss attacks are defined in `BOSS_PATTERNS` (`fireRadial`, `fireAimedSpread`, `fireSpiralBurst`, `fireHomingSeeded`, etc.).
- **Audio**: `ensureAudio()`, `beep()`, `noiseBurst()` — synthesized with the Web Audio API; no audio files.
- **Input**: keyboard listeners on `window`, touch joystick and fire/bomb buttons, and mouse controls on the canvas (`canvasPointFromEvent`).
- **Game state**: `resetGame()` initializes state; `update(dt)` advances the simulation; `draw()` renders each frame; `loop(now)` drives the requestAnimationFrame loop.
- **Canvas sizing**: logical resolution is `BASE_W` × `BASE_H` (480 × 720), scaled by `resize()`.
- **Pause / end**: `togglePause()`, `loseLife()`, `endGame()`, `killBoss()`.

### Controls

| Action | Keyboard | Touch / mouse |
| --- | --- | --- |
| Move | Arrow keys or WASD | Left joystick zone / mouse on canvas |
| Fire | Space (hold) | Fire button / mouse down |
| Smart bomb | X or Shift | Bomb button |
| Pause | P or Escape | — |

## Conventions

- **Keep it a single file.** The project is deliberately dependency-free. Do not introduce a build step, framework, or external CDN dependency without asking first.
- **Keep the existing style.** Use the same 2-space indentation, `const`/`let` declarations, and inline styles inside the one `<style>` block.
- **Respect the mobile layout.** The page sets `touch-action: none`, `user-select: none`, and a viewport that disables zoom. Any new UI must work at phone width and inside safe-area insets (`env(safe-area-inset-*)`).
- **Respect reduced motion.** There is a `reducedMotion` setting and a `body.reduced-motion` class; new animations should honor it.
- **Preserve the HUD and overlays.** Stat elements (`#hud`, `#hearts`, `#bombs`, `#weaponStat`, `#multStat`), the boss bar (`#bossBarWrap`), and the stage banner (`#stageBanner`) are updated from script. Keep their IDs stable.
- **Frame-rate independence.** Movement and timers use the `dt` passed to `update(dt)`. Keep new mechanics consistent with that.

## Verifying changes

There are no automated tests. After changing gameplay or rendering code:

1. Open `index.html` in a browser (or use the Playwright browser available in the environment) and start a game.
2. Check the affected path: movement, firing, bombs, power-ups, boss phases, pause, and game over.
3. Check the layout at a narrow (phone) viewport as well as a desktop one.
4. Check the browser console for errors.

## Git workflow

- Develop on the branch assigned for the session (currently `claude/gifted-tesla-k80d4o`). Do not push to other branches without explicit permission.
- Commit with clear, present-tense messages describing the gameplay or file change.
- Do not open a pull request unless the user explicitly asks for one.
