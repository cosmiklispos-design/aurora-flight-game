[![make.fun](https://make.fun/badge/best-flight-game-20261220-1200.svg)](https://make.fun/bounty/best-flight-game-20261220-1200) [![rank](https://make.fun/badge/best-flight-game-20261220-1200/cosmiklispos-design/aurora-flight-game/rank.svg)](https://make.fun/bounty/best-flight-game-20261220-1200) [![reward](https://make.fun/badge/best-flight-game-20261220-1200/cosmiklispos-design/aurora-flight-game/reward.svg)](https://make.fun/bounty/best-flight-game-20261220-1200)

# Aurora Flight — Ring Run over the Lumen Isles

A complete, original flight game in one static page: a chase view (and a lit
cockpit view, press **C**) over a dusk archipelago under aurora ribbons.
Thread every glowing aurora ring in order, mind your fuel, then land on
Runway 36 with the gear down.

![Aurora Flight](screenshots/1-chase-ring.jpg)

## Play

```sh
node serve.ts        # then open http://localhost:8080
```

Or open `game/index.html` directly in desktop Chrome. No network, no build
step, no dependencies — the whole game is `game/index.html`.

## Controls

| Input | Action |
|---|---|
| Mouse / WASD / arrows | Bank and climb |
| Shift / Ctrl (or mouse wheel) | Throttle up / down |
| C | Chase ⇄ cockpit view (ALT · SPD · HDG · FUEL gauges lit) |
| G / F | Landing gear / flaps |
| Space | Air brake |
| P / R / M | Pause / restart circuit / mute |

## The flight

- Real flight feel: throttle, drag, stall warning, banked turns, wind on
  later levels, fuel burn, touch-and-go if you land before the rings are done.
- HUD with **ALT, SPD, HDG, FUEL**, a compass strip, an objective arrow with
  distance, ring pips and a live minimap of the Lumen Isles.
- Recognisable terrain: islands with beaches, snow-capped mountains, pine
  trees, clouds, a lit runway with threshold markings and edge lights, and
  the aurora overhead. Procedural engine and chime sounds (WebAudio).

## Hand-in

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts   # Node 22
```

`main.ts` copies `game/` and `screenshots/` to the output directory and
writes `dossier.json` via `vendor/makefun-game.ts` (copied unchanged from
the competition kit).

## License

MIT — see [LICENSE](LICENSE).
