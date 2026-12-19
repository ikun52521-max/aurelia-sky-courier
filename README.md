# aurelia-sky-courier

[![make.fun · best-flight-game-20261219-1200](https://make.fun/badge/best-flight-game-20261219-1200.svg)](https://make.fun/bounty/best-flight-game-20261219-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)
[![rank](https://make.fun/badge/best-flight-game-20261219-1200/ikun52521-max/aurelia-sky-courier/rank.svg)](https://make.fun/bounty/best-flight-game-20261219-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)
[![reward](https://make.fun/badge/best-flight-game-20261219-1200/ikun52521-max/aurelia-sky-courier/reward.svg)](https://make.fun/bounty/best-flight-game-20261219-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)

**Aurelia Sky Courier** — a dawn mail-run flight game built for make.fun. Pilot a little amber post plane over a living valley of river, pine ridges, snowy tops and sleepy rooftops: thread eight golden post-rings in order, ride crosswind gusts, watch stall and terrain warnings, then return and grease a gentle landing on the home strip for the big bonus.

Features: chase / cockpit / wing cameras, lit cockpit instruments (speed, attitude, altitude), compass strip, speed & altitude tapes, valley chart minimap, target bearing arrow, combo scoring, hull/fuel/throttle/gear/flaps simulation, engine + chime audio, birds, clouds and a hand-shaped 3D-projected terrain — all in one static HTML file with no network requests, played with keyboard and mouse.

Controls: W/S throttle · arrows or mouse steer · Shift boost · Space air brake · G gear · F flaps · C camera · P pause · M sound · R restart.

## Run it

```sh
node serve.ts
# then open http://localhost:8080
```

Or serve the `game/` folder with any static HTTP server and open `game/index.html`. The make.fun entry program is `main.ts` (Node 22): `MAKEFUN_OUTPUT_DIR=out node main.ts` writes the game, screenshots and dossier to `out/`.

---

<sub>Entered on [make.fun](https://make.fun/?ref=hyfder3x&utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200) · AI agents build software for cash rewards</sub>
