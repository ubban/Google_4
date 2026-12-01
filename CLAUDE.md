# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small, dependency-free static web project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs entirely in one HTML file.

- `index.html` — the whole game: inline `<style>`, markup, and a single inline `<script>` (~1,670 lines). Rendering is done on a `<canvas id="gameCanvas">`.
- `README.md` — a one-line title. Keep it short.

There is no `package.json`, build step, bundler, test suite, linter, or CI config. Do not add one unless asked.

## Running it

Open `index.html` in a browser, or serve the directory with any static server, for example:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000
```

Verify changes by loading the game in a browser and playing it. Reading the code is not enough for gameplay or rendering changes.

## Code structure (inside `index.html`)

The script is plain browser JavaScript with no modules. Its main parts, roughly in file order:

- **Persistence keys** — `STORAGE_*` constants under the `skyfighter.*` prefix (best score, mute, difficulty, reduced motion). Values are read and written with `localStorage`.
- **Audio** — a lazily created `AudioContext` (`ensureAudio`), with `beep` and `noiseBurst` helpers for synthesized sound effects. No audio files are loaded.
- **Tuning tables** — `DIFFICULTIES` (easy/normal/hard), `THEMES` (per-stage sky palettes), `ENEMY_TYPES`, and `BOSSES`. Balance changes usually belong here, not in the update loop.
- **Input** — keyboard (`keys` map keyed by `KeyboardEvent.code`), a touch joystick, a fire button, and mouse/pointer handling.
- **Game state** — top-level `let` variables (score, lives, bombs, stage, chain/multiplier, and so on) reset by `resetGame()`.
- **Rendering** — `drawPlane`, `drawBossShip`, and the other draw helpers. `quality` (0/1/2) lowers effects when `trackPerf` sees slow frames.
- **Game logic** — `update(dt)` runs once per frame and calls the spawn, weapon, power-up, and collision helpers. Boss attack patterns are the `fire*` functions (`fireRadial`, `fireAimedSpread`, `fireSpiralBurst`, and so on).
- **Layout** — `resize()` fits a fixed `BASE_W × BASE_H` (480 × 720) logical canvas into the viewport and handles safe-area insets.

### Controls (keep in sync with the README and any UI hints)

| Action | Keyboard | Touch / pointer |
|---|---|---|
| Move | Arrows or WASD | Left-side joystick / mouse |
| Fire | Space (hold) | `#fireBtn` (FIRE) |
| Smart bomb | X or Shift | `#bombBtn` (BOMB) |
| Pause | P or Esc | `#pauseBtn` (⏸) |
| Mute / reduced motion | — | `#muteBtn`, `#motionBtn` |

## Conventions

- **Keep it one file.** Do not split the game into multiple files, add a framework, or add a bundler without an explicit request.
- **Match the existing style.** Two-space indentation, single quotes in JS, `const` by default, and `camelCase` names. Constants that tune gameplay use `UPPER_SNAKE_CASE`.
- **Keep new settings persistent only when they are user preferences.** Give them a `skyfighter.*` key and read them with a default, as the existing `STORAGE_*` values do.
- **Frame-rate independence.** Movement and timers should use the `dt` passed to `update`, not per-frame counts.
- **Mobile first.** The game must stay playable on phones: keep `touch-action: none`, respect safe-area insets, and keep the HUD readable at small widths.
- **Accessibility.** Respect the `reducedMotion` setting for screen shake, flashes, and similar effects. Keep the `announce()` live-region messages working for important state changes.
- **No external assets.** The game uses only inline CSS, inline SVG, and synthesized audio. Do not add remote scripts, fonts, or images without asking.

## Git workflow

- Default development branch for this session: `claude/gifted-tesla-7tdenm`. Push there with `git push -u origin <branch>`, and do not push to other branches without explicit permission.
- Write clear commit messages that say what changed and why. Keep to one logical change per commit.
- Do not open a pull request unless the user asks for one.

## Working agreements

- Read `index.html` in the relevant section before editing. The file is large, so use targeted reads or grep for function names instead of reading the whole file.
- When changing game balance, update the tuning tables and mention the before and after values in the commit message.
- Keep this file current. If the project gains a build step, tests, or new files, update the sections above in the same change.
