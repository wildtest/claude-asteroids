# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Asteroids clone in plain HTML5 canvas and ES6+. No dependencies, bundler or `package.json`: keep it that way unless asked. All game logic lives in `game.js`, loaded by `index.html` as a classic script (not a module), so it also works when opened from `file://`.

Code comments, on-screen text and the README are in Spanish.

## Commands

```bash
npx serve .            # serve at http://localhost:3000 (or just open index.html)
node --check game.js   # syntax check
```

There is no build, linter or test suite. Verify changes by playing the game in a browser.

## Architecture

`game.js` runs one `requestAnimationFrame` loop: `update(dt)` then `draw()`. `dt` is in seconds and capped at 0.05.

- **State machine:** the global `state` is `'playing'`, `'dead'` (2 s respawn delay) or `'gameover'`. `update()` returns early for the last two, so each state chooses what keeps moving. In `'dead'` only asteroids and particles update; bullets freeze but are still drawn.
- **Entities:** `Ship`, `Bullet`, `Asteroid`, `Particle` and `PowerUp` each have `update(dt)` and `draw()`. Removal is by setting `dead = true` and filtering the array afterwards, never splicing mid-iteration. `Ship` is a single instance that is reused through `reset()`.
- **Collisions:** circle-distance checks inside `update()`. Asteroid fragments are collected in `newAsteroids` and appended after the bullet loop. The ship check shrinks the asteroid radius (`* 0.82`) to be forgiving.
- **Power-up:** triple shot, dropped once per game (`killsToDrop`). Its timer `ship.tripleShot` is kept out of `Ship.reset()` so it survives level changes; `killShip()` clears it.
- **World:** fixed 800×600, set both in the `W`/`H` constants and in the `<canvas>` attributes in `index.html`. Positions wrap with `wrap()` (particles do not), but `dist()` ignores wrapping, so collisions do not register across edges.
- **Asteroid tuning:** `RADII`, `SPEEDS` and `POINTS` are indexed by size 1–3 (index 0 is unused).
- **Input:** `keys` holds held keys (rotate, thrust); `pressed(code)` consumes a one-shot press (shoot, restart). A new key that would scroll the page must be added to the `preventDefault` list.

## README

Keep the README's controls and scoring tables in sync when changing them.
