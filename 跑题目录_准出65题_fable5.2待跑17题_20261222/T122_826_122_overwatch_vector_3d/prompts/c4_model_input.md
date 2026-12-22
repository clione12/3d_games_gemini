# OVERWATCH VECTOR — C4 Model Input

## Task

Continue developing the existing ./index.html game. Do not rebuild a different game. Unless changed below, preserve the following existing systems: the title card/Enter/`R`/`T`, the scope, commands, deterministic intercepts, the six-fighter flight with layer discipline, the HUD, WebAudio, determinism, and the `window.__arena_state` export.

Keep the existing local classic Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

`index.html` must remain directly runnable by double-clicking it through `file://`, and the complete game must stay in this single `index.html`.

This round adds the wave schedule and the two ledgers.

### Waves and Ledgers

Four training waves arrive on a fixed schedule — `t = 30 / 60 / 90 / 120`, one or two drones each, rotating corner gates, straight lines to the sector center at `8` units/s. Fuel drains `4` per `10` s of cruise (so at `t = 120` a fighter has burned 48); below `25` its strip turns red. Missiles stay 4 per fighter. A drone that crosses within `10` units of the sector center undestroyed counts as a **leak** — a banner now, worth −100 in the scoring to come. Clearing all four waves plays a wave-board settlement.

Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file. Never use `Math.random()` or any other source of randomness anywhere in the game.
