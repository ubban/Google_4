# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in the browser. It is a single self-contained file: `index.html` holds the markup, CSS, and JavaScript together. There is no build step, no package manager, and no test suite.

Files:

- `index.html` — the entire game (about 58 KB; game script starts near line 423 inside an IIFE).
- `README.md` — minimal project title.
- `CLAUDE.md` — this file.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server, for example:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000/`.

## Architecture

All game code lives in one IIFE inside a `<script>` tag at the bottom of `index.html`. Roughly in order:

- **Constants and persistence** — `STORAGE_*` keys (`skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`), `DIFFICULTIES`, `THEMES`, `ENEMY_TYPES`, `BOSSES`, `KILLS_PER_STAGE`, and the base play field `BASE_W = 480`, `BASE_H = 720`.
- **Audio** — a Web Audio layer (`ensureAudio`, `beep`, `noiseBurst`, `panFor`). Audio is created lazily on the first user gesture; keep it that way to satisfy browser autoplay rules.
- **HUD and feedback** — hearts/bombs rendering, hit and bomb flashes, combo pops, stage banners, and screen shake. Screen shake and other motion effects must respect the `reducedMotion` setting.
- **Input** — keyboard (`keys[e.code]`), touch joystick and fire/bomb buttons, and mouse on the canvas. Touch handlers use `preventDefault` with `{ passive: false }`.
- **Responsive canvas** — `resize()` scales the canvas to fit the viewport while keeping the `BASE_W × BASE_H` aspect ratio.
- **Game state** — `resetGame()` initializes state; `update(dt)` advances one frame of simulation; drawing helpers (`drawPlane`, `drawBossShip`) render sprites procedurally with canvas primitives, not image assets.
- **Spawning and combat** — `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, `fireWeapon`, `useBomb`, `applyPowerUp`, and boss attack patterns (`fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`).
- **Scoring** — `addScore` and combo chain handling via `breakChain`.

Sprites, sounds, and levels are generated in code. There are no external asset files, so keep it that way unless the user asks otherwise.

## Conventions

- **Keep it a single file.** Add new CSS, JS, and markup to `index.html` unless the user asks for a split. Don't introduce a bundler, framework, or npm dependency without asking.
- **No external network requests.** The game runs offline. Don't add CDN scripts or fonts without asking.
- **Use the existing style.** Vanilla JavaScript, `const`/`let`, arrow functions for callbacks, and two-space indentation in the existing code. Match the surrounding code rather than reformatting.
- **Frame-rate independence.** Game logic uses the `dt` passed to `update(dt)`. Don't hard-code per-frame movement without scaling by `dt`.
- **Persist settings through `localStorage`** using the existing `skyfighter.*` keys. Wrap reads and writes so the game still works if storage is unavailable (private mode, blocked site data).
- **Respect accessibility settings.** Honor `reducedMotion` for any new shake, flash, or motion effect, and keep the mute toggle covering all new sound.
- **Mobile first.** The layout must work on phone-sized viewports with the touch joystick and fire/bomb buttons. Don't break `touch-action: none` or the safe-area insets.

## Verifying changes

There are no automated tests or linters configured. To verify a change:

1. Load `index.html` in a browser and play through at least one stage, including a boss.
2. Check keyboard and, if relevant, touch controls.
3. Check the console for errors.
4. Confirm that difficulty, mute, and reduced-motion settings persist across a reload.
5. Resize the window or use a phone-sized emulator to confirm the canvas still scales.

Browser-driven checks with Playwright are a reasonable option when a change needs repeatable verification.

## Git

- Default development branch for this session: `claude/gifted-tesla-30ikvm`.
- Write clear, imperative commit messages that describe the gameplay or code change.
- Don't open a pull request unless the user asks for one.
