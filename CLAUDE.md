# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small static web project. Its only app is **Sky Fighter**, a
Raiden-style vertical shoot-'em-up written as a single HTML5 canvas page.

- `index.html` — the entire game: inline `<style>`, markup, and one inline
  `<script>` (about 1,670 lines). No external dependencies, assets, or build step.
- `README.md` — a stub with only the project title.

## Working in this repo

- **No build, lint, or test tooling exists.** There is no `package.json`,
  Makefile, or test suite. Do not invent `npm` or test commands. To verify a
  change, open `index.html` in a browser (or serve the directory with any static
  server) and play it.
- Keep the game self-contained in `index.html`. Do not add frameworks, bundlers,
  or external CDN scripts unless the user asks for them.
- Keep changes focused. This is a single file, so review diffs carefully and do
  not reformat unrelated sections.
- The page is designed for both desktop and touch. Preserve the mobile layout
  (`viewport-fit=cover`, safe-area insets, joystick and touch controls) when
  changing the UI.

## Game architecture (inside `index.html`)

- **Rendering:** a single `<canvas id="gameCanvas">` drawn each frame by `loop`,
  `update`, and `draw`.
- **Weapons:** `fireWeapon` dispatches to pattern helpers such as `fireRadial`,
  `fireSpiralBurst`, `fireHomingSeeded`, and `fireCross`. Vulcan and Laser
  systems have three power levels.
- **Bombs:** `useBomb` / `flashBomb` clear the screen and damage bosses.
- **Stages and bosses:** stage-based waves, with `spawnBoss`, `updateBoss`,
  `drawBossShip`, and `killBoss`.
- **Scoring:** `addScore` with a kill-chain multiplier handled by `breakChain`
  and shown by `showComboPop`.
- **Power-ups:** `maybeSpawnPowerUp` and `applyPowerUp` (weapon level, bomb,
  extra life).
- **Audio:** Web Audio via `ensureAudio`, `beep`, `noiseBurst`, and `panFor`.
  Audio starts only after a user gesture.
- **Input:** keyboard (`keys[e.code]`), pointer, and joystick handlers
  (`joystickStart` / `joystickMove` / `joystickEnd`).
- **Pause and endings:** `togglePause`, `loseLife`, `endGame`, and `resetGame`.

### Controls

| Action        | Keys                                  |
|---------------|---------------------------------------|
| Move          | Arrow keys or `W` `A` `S` `D`         |
| Fire          | `Space` (hold)                        |
| Smart bomb    | `X` or `Shift`                        |
| Pause         | `P` or `Escape`                       |

If you change a binding, update the `keydown` handler and this table together.

### Persistence

Settings and scores are stored in `localStorage` under these keys. Reads and
writes are wrapped in a way that falls back to defaults, so keep that behavior
if you touch them:

| Key                       | Purpose                    |
|---------------------------|----------------------------|
| `skyfighter.bestScore`    | Best score                 |
| `skyfighter.muted`        | Audio mute (`'1'` = muted) |
| `skyfighter.difficulty`   | Difficulty (default `normal`) |
| `skyfighter.reducedMotion`| Reduced-motion toggle      |

Renaming a key silently discards players' saved data, so treat these names as
stable.

## Conventions

- Use plain HTML, CSS, and JavaScript (ES2015+ is fine; the file already uses
  `const`/`let`, arrow functions, and template literals).
- Keep the existing naming style: `camelCase` functions and variables,
  `UPPER_SNAKE_CASE` for constants such as the `STORAGE_*` keys.
- Keep commit messages descriptive and in the imperative mood, matching the
  existing history (for example, "Add Sky Fighter: ...").
- Do not commit secrets or personal data. Nothing in this repo needs credentials.

## Git

- Develop on the branch assigned to the session. Do not push to other branches
  without explicit permission.
- Do not open a pull request unless the user asks for one.
