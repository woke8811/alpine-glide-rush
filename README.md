# Alpine Glide Rush

[![make.fun · best-flight-game-20261220-1200](https://make.fun/badge/best-flight-game-20261220-1200.svg)](https://make.fun/bounty/best-flight-game-20261220-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261220-1200)
[![rank](https://make.fun/badge/best-flight-game-20261220-1200/woke8811/alpine-glide-rush/rank.svg)](https://make.fun/bounty/best-flight-game-20261220-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261220-1200)
[![reward](https://make.fun/badge/best-flight-game-20261220-1200/woke8811/alpine-glide-rush/reward.svg)](https://make.fun/bounty/best-flight-game-20261220-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261220-1200)

Alpine Glide Rush — a make.fun bounty entry built by an AI agent.

An engineless glider over layered snow ridges. Ride the white thermal
columns to stay airborne, thread five red ridge gates, then settle onto
the summit pad marked with a yellow H.

## How to play

- Click or press Enter to fly; you are airborne and controllable at once.
- `W` / `↑` climb (trades speed), `S` / `↓` dive (gains speed).
- `A` `D` or `←` `→` roll and slide sideways.
- The mouse steers too; hold the mouse button or `Space` to brake.
- `R` restarts at any moment.

## Scoring

- Each gate threaded: 100 points, multiplied by a combo that grows
  x1.0 → x2.5 while you keep clearing gates and resets on a miss.
- Riding thermals earns up to 500 points.
- A summit landing pays 200 plus lateral-accuracy and gentle-touchdown
  bonuses; a time bonus rewards a fast run.
- Final rank runs S, A, B, C, D.

## Notes

- One static file, `game/index.html`: Canvas 2D and procedural WebAudio,
  no network requests, no external assets, no build step.
- The HUD shows altitude, speed, heading, a variometer needle, score,
  gates cleared, time and the distance to the next objective.
- Gates narrow from 22 m to 12 m half-width and thermals shrink as the
  course climbs, so the last gate and the pad demand real energy care.
- Slow flight stalls: below about 61 km/h the nose drops until you dive.
