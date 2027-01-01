# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

A small, dependency-free front-end project. The only real code is **Sky Fighter**, a Raiden-style vertical shoot-'em-up written as a single-page HTML5 canvas game.

| File | Purpose |
| --- | --- |
| `index.html` | The entire game: markup, CSS (`<style>`, ~lines 10–362), canvas/HUD/overlay markup (~363–421), and all JavaScript (`<script>`, ~422–1669). |
| `README.md` | Placeholder. Contains only the title and a timestamp line. |

There is no build step, no package manager, no test suite, and no linter configuration. Nothing needs to be installed.

## Running and verifying

- Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`).
- There are no automated tests. Verify changes by playing the game in a browser, checking both desktop (keyboard/mouse) and touch layouts where relevant.
- Keep the file self-contained. Do not add external libraries, CDN links, or a build pipeline unless the user asks for it.

## Architecture of `index.html`

The script is one IIFE (`(function () { ... })()`). Inside it, the code is organized in sections marked by `// ---------- Name ----------` comments:

- **Setup and DOM refs**: canvas and HUD element lookups (`scoreEl`, `heartsEl`, `bombsEl`, `bossBarFill`, and so on).
- **Persistence**: `localStorage` keys prefixed `skyfighter.` (`bestScore`, `muted`, `difficulty`, `reducedMotion`). Read them once at load and write them when the value changes.
- **Adaptive performance**: `trackPerf` samples frame time and steps a `quality` level (0 full, 1 medium, 2 low) to reduce effects on slow devices.
- **Config tables**: `DIFFICULTIES`, `THEMES` (six background palettes), `ENEMY_TYPES` (`grunt`, `interceptor`, `tank`), and `BOSSES` (six boss designs). Themes and bosses are both indexed with `(stage - 1) % length`, so they cycle after six stages.
- **Audio**: a lazily created `AudioContext` (`ensureAudio`), with `beep` and `noiseBurst` helpers. Audio is created only after a user gesture.
- **Input**: keyboard listeners, a touch joystick and fire/bomb buttons, and mouse steering and firing on the canvas. Keyboard and joystick input take priority when active.
- **Game state**: `resetGame()` sets the mutable globals (`score`, `lives`, `bombCount`, and others). Most state is `let` at module scope inside the IIFE.
- **Entities and spawning**: `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, `spawnExplosion`.
- **Weapons and bombs**: `fireWeapon` (Vulcan/Laser with power levels), `useBomb` (clears the screen and damages bosses).
- **Update loop**: `update(dt)` handles movement, firing, collisions, and scoring. `updateBoss(dt)` drives the boss attack patterns (`BOSS_PATTERNS`, built from `fire*` helpers).
- **Rendering**: `draw()` and its helpers (`drawPlane`, `drawBossShip`, `drawClouds`). The main loop is `loop(now)`, driven by `requestAnimationFrame`.

### Gameplay constants to know

- `KILLS_PER_STAGE = 18`. A stage ends after this many kills, which triggers a boss fight.
- Difficulty (`easy` / `normal` / `hard`) sets spawn rate, enemy speed, enemy shoot chance, starting lives, starting bombs, and boss HP multiplier. Changing any of these affects balance across the whole game, so check all three presets.
- Score uses a kill-chain multiplier (`addScore`, `breakChain`).
- Power-ups: `life`, `bomb`, and `weapon` (`applyPowerUp`).
- Game flow: `startBtn` → `running` → `paused` (P / Esc) → `gameOver` (`endGame`, which updates the best score).

## Conventions

- **Single file**: keep new game code in `index.html`, inside the existing IIFE and section comments. Follow the existing style: 2-space indentation, `const` for config, `let` for state, and short section headers.
- **Config over magic numbers**: add tunable values to the config tables near the top of the script, not inline in update or draw code.
- **Accessibility**: the game has a `reducedMotion` setting that disables screen shake and similar effects, and an `aria-live` region (`srLive`) read through `announce(text)`. Keep both working when adding new effects or messages.
- **Mobile**: the page scales to fit the viewport (`resize()`, base size 480×720). Touch controls are shown only on touch devices. Any new control needs a touch equivalent.
- **Persistence keys**: do not rename existing `skyfighter.*` keys, since that would reset players' saved best score, mute, difficulty, and motion settings.

## Git workflow

- Default branch is `main` (remote `origin` is `github.com/ubban/Google_4`).
- Development for this session happens on `claude/gifted-tesla-ex4mob`. Commit there and push with `git push -u origin claude/gifted-tesla-ex4mob`.
- Do not open a pull request unless the user explicitly asks for one.
- Commit messages: a short imperative summary line, then a body explaining the change (see the existing commit `c4dc8f6` for the house style).

## Keeping this file current

Update this CLAUDE.md when you change the structure of `index.html`, add a file, add a config table or persistence key, or change how the project is run or tested. Keep it factual: describe what exists in the repo now, not plans.
