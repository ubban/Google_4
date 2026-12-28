# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small static web project. Its only product is **Sky Fighter**, a
Raiden-style vertical shoot-'em-up that runs as a single HTML5 canvas page.

- `index.html` — the entire game: markup, CSS, and one inline `<script>`. No build step, no dependencies.
- `README.md` — placeholder; the repo has no other documentation.

There is no package manager, test suite, linter, or CI configuration in the repo.

## Running the game

Open `index.html` directly in a browser, or serve the folder with any static server, for example:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000
```

## Architecture of `index.html`

The inline script is organized roughly in this order:

1. **Storage keys** — `skyfighter.*` keys in `localStorage` for best score, mute, difficulty, and reduced-motion.
2. **Difficulty table** (`DIFFICULTIES`) — `easy` / `normal` / `hard`, controlling spawn rate, enemy speed, enemy fire chance, starting lives and bombs, and boss HP multiplier.
3. **Stage and boss data** — `KILLS_PER_STAGE` kills trigger a boss; `BOSSES` holds the per-stage boss designs and `BOSS_PATTERNS` holds their attack patterns.
4. **Input** — keyboard listeners on `window`, plus on-screen touch controls (move zone, fire, bomb) when a touch device is detected.
5. **Game state and reset** — `resetGame()` initializes the run.
6. **Entities and rendering** — `drawPlane`, `drawBossShip`, enemy and explosion spawners, and `draw()`.
7. **Update** — `update(dt)` advances the simulation; `updateBoss(dt)` drives boss behavior.
8. **Loop** — `loop(now)` is driven by `requestAnimationFrame`.

### Controls

| Action | Keyboard | Touch |
| --- | --- | --- |
| Move | Arrow keys or WASD | Move zone |
| Fire (hold) | Space | Fire button |
| Smart bomb | X or Shift | Bomb button |
| Pause | P or Escape | — |

Weapons: Vulcan and Laser. Weapon power-ups raise the weapon level (1–3); once at
level 3, the next weapon pickup swaps Vulcan ↔ Laser and resets the level to 1.
Weapons are changed through pickups, not a key (see the pickup handling near
`player.weapon`).

## Conventions

- **Keep it a single file.** The game is deliberately self-contained in `index.html`. Do not introduce a build system, bundler, or external runtime dependencies without asking first.
- **Preserve the storage keys.** Renaming any `skyfighter.*` key silently resets players' saved best score, mute, difficulty, and motion settings.
- **Tune through the tables.** Difficulty, stage, and boss balance live in `DIFFICULTIES`, `KILLS_PER_STAGE`, `BOSSES`, and `BOSS_PATTERNS`. Prefer editing those over adding special cases in the update loop.
- **Respect reduced motion.** The `reducedMotion` flag (user toggle, defaulting to the OS `prefers-reduced-motion` setting) scales down screen shake and skips some flashes and pulses. New visual effects should check it too.
- **Mobile matters.** The page sets `touch-action: none` and uses fixed touch zones. Test any control change on a touch-sized viewport.
- **Keep the frame loop allocation-light.** `update` and `draw` run every frame; avoid creating new objects or closures in hot paths where a reused value works.

## Verifying changes

There are no automated tests. For any gameplay or rendering change:

1. Open the page in a browser and start a run on each difficulty.
2. Check keyboard and, if relevant, touch controls.
3. Trigger a boss (or temporarily lower `KILLS_PER_STAGE` locally and revert before committing).
4. Confirm the HUD, pause, game-over, and best-score persistence still behave.

For visual checks, a headless Chromium with Playwright works well; capture screenshots at `deviceScaleFactor: 2`.

## Git workflow

- Develop on the branch assigned for the session (currently `claude/gifted-tesla-w3a4v4`). Do not push to other branches without explicit permission.
- Write commit messages in the imperative mood, with a short subject line and a body that explains the why when it isn't obvious.
- Do not open pull requests unless explicitly asked.
