# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small static web project. Its only game is **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in a single HTML file, `index.html` (~1,670 lines, inline CSS and JavaScript, no build step, no dependencies).

Files:

- `index.html` — the entire game: markup, styles, and the game loop in one inline `<script>`.
- `README.md` — minimal project readme.
- `CLAUDE.md` — this file.

There is no `package.json`, bundler, test suite, or linter. Nothing needs to be installed.

## Running it

Open `index.html` in a browser. No server is required. For a quick local server:

```
python3 -m http.server 8000
```

then visit `http://localhost:8000/`.

## Architecture of `index.html`

Everything is structured as plain globals inside one `<script>` block. Major sections, roughly in file order:

- **Config constants** — `STORAGE_*` localStorage keys (`skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`), `DIFFICULTIES` (easy/normal/hard tuning), `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six boss definitions).
- **Persistence and settings** — best score, mute, difficulty, and reduced-motion are read from and written to `localStorage`.
- **Audio** — a lazily created Web Audio context (`ensureAudio`) with `beep` and `noiseBurst` helpers. Audio is initialized on first user input.
- **HUD and feedback** — hearts, bombs, combo pop, stage banner, screen shake, and hit/bomb flashes.
- **Input** — keyboard (`keys[e.code]`), mouse, and a touch joystick plus fire/bomb buttons (`#touchControls`, shown only on touch devices).
- **Canvas sizing** — `BASE_W = 480`, `BASE_H = 720`; `resize()` scales the canvas to fit the viewport.
- **Game state** — globals such as `score`, `lives`, `bombCount`, `stage`, `kills`, `chain`, `multiplier`, `player`, plus arrays of enemies, bullets, and power-ups. `resetGame()` reinitializes them.
- **Update and draw** — `update(dt)` advances the simulation (movement, firing, spawning, collisions, boss patterns); drawing helpers include `drawPlane` and `drawBossShip`.
- **Weapons and boss patterns** — `fireWeapon()` (vulcan and laser), `useBomb()`, `applyPowerUp()`, and boss attack helpers such as `fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`, `fireCross`, `fireHomingSeeded`, and `fireDoubleRing`.
- **Perf scaling** — `trackPerf(dt)` adjusts a `quality` level (0 full, 1 medium, 2 low) from a rolling average of 45 frame times: it steps down when frames are slow and back up when they are fast.

### Gameplay facts to keep consistent

- Controls: move with arrow keys or WASD; hold Space (or touch fire) to shoot; `X`, `Shift` drop a smart bomb; `P` or `Escape` pauses.
- Difficulty presets set spawn rate, enemy speed, enemy fire chance, starting lives and bombs, and boss HP multiplier.
- Power-ups include a weapon switch (vulcan ↔ laser) and bombs.
- Stages advance after `KILLS_PER_STAGE` kills; each stage cycles through a `THEMES` entry and ends in a boss from `BOSSES`.

## Conventions

- Keep the game self-contained in `index.html`. Do not introduce a build step, package manager, or external script/CDN dependencies unless the user asks for it.
- Match the existing style: 2-space indentation, `const`/`let`, single quotes in JavaScript, and tuning values grouped in the config objects at the top of the script rather than hard-coded in logic.
- When adding a new enemy, boss, or theme, extend the existing config table and the relevant spawn/draw logic instead of creating a parallel path.
- Keep the layout working at phone width. Touch-specific behavior is gated on `isTouchDevice`.
- Respect the reduced-motion setting when adding screen shake, flashes, or other motion effects.
- Keep `localStorage` access tolerant of failure (private windows or blocked storage) so the game still runs without it.

## Verification

There are no automated tests. To verify a change:

1. Open `index.html` in a desktop browser and play through at least one stage and boss.
2. Check keyboard controls and pause/resume.
3. Check the touch controls with browser device emulation at phone width.
4. Check the console for errors (`Console` in devtools should be clean during play).
5. Confirm the best score persists across reloads.

If a Playwright or headless browser is available, a quick smoke test that loads the page and checks for console errors is a reasonable substitute for manual play.

## Git

- Development branch for this session: `claude/gifted-tesla-hhgthq`. Push there with `git push -u origin <branch>`; do not push to other branches without explicit permission.
- Commit messages are short, imperative summaries (e.g. `Add Sky Fighter: ...`).
- Do not open a pull request unless the user explicitly asks for one.
