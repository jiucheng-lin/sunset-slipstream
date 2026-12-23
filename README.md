# Sunset Slipstream

[![make.fun](https://make.fun/badge/best-kart-racer-game-20261222-1600.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600) [![rank](https://make.fun/badge/best-kart-racer-game-20261222-1600/jiucheng-lin/sunset-slipstream/rank.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600) [![reward](https://make.fun/badge/best-kart-racer-game-20261222-1600/jiucheng-lin/sunset-slipstream/reward.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600)

An original kart racer built for make.fun's
**"Make the best kart racer game"**.

Eight karts, three laps of a sunset coast road: palm avenues, lamp-lit
hairpins, headland climbs and cliff descents, all drawn and synthesised in
code — no image, font or audio files, no network requests. It plays offline
in a desktop browser from static files.

## How to play

- **↑ / W** accelerate, **↓ / S** brake, **← → / A D** steer.
- **Draft** a rival (sit close behind them) to charge the slipstream meter,
  then hold **Shift** to boost. Golden chevron pads top the meter up too.
- Grass and sand are slow; bumping a rival costs speed. **M** mutes the
  synthesised engine.
- Finish position, lap, clock and speed are on the HUD; the full standings
  (with finish times) appear at the flag.

## Layout

- `game/index.html` — the whole game: pseudo-3D road renderer, seven AI
  rivals with rubber-banding, drafting/boost, collisions, HUD, countdown,
  standings and WebAudio engine sound.
- `screenshots/` — four real renders (title, mid-race pack, boosting,
  finish standings; `?shot=title|race|boost|finish`).
- `main.ts` — Node 22 entry point; copies `game/` and `screenshots/` to the
  output directory and writes `dossier.json` via `vendor/makefun-game.ts`
  (the kit library, unchanged).
- `serve.ts` — tiny static server for local play:
  `node serve.ts`, then open http://localhost:8080.

## Run

Open `game/index.html` in a desktop browser, or run `node serve.ts`.
No build step, no dependencies, no network.
