# PEARLBACK TIDES — C8 Model Input

## Task

Continue developing the existing ./index.html game. Do not rebuild a different game. Unless changed below, preserve the following existing systems: the title card/Enter/`R`/`T`/`P`, tide/gates/currents, vertical-plane unique rings, the complete calf/net/phased-orca state machine, unique salvage and stress rule, the three voyages with their deterministic start/reset table, three movement states, breath and stamina, cameras, HUD, WebAudio, determinism, and the `window.__arena_state` export.

Keep the existing local classic Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

`index.html` must remain directly runnable by double-clicking it through `file://`, and the complete game must stay in this single `index.html`.

This round adds the full day/night cycle, the storm window, and the night crossing.

### Day and Night

The game clock runs 1 game hour = 30 real seconds from D1 06:00 (Enter/R set t=0). Lighting follows the clock through a full cycle; from 18:00 to 06:00 the world is dark and visibility shrinks. Three lighthouses — home cove `(0,10)`, Lighthouse Isle `(180,−50)`, southern grounds `(100,240)` — each light a 25-unit radius and blink on periods `1.5/2.0/3.0s`. For a period P, the lamp is visibly on during `[nP,nP+0.15)` from the most recent Enter/R epoch; count the flashes to identify it.

### The Storm Window

Every day from **18:00 to 21:00** a storm runs on a fixed schedule: wave height doubles (surface chop rocks the mount and surface speed drops to ×0.8), rain curtains cut visibility further, and lightning flashes for 0.12s at storm-relative times `0,7,14,…` seconds — visual only, never harmful.

### The Night Crossing (a fourth voyage on the chart)

The NIGHT CROSSING chart button is enabled only during 18:00–21:00. While early, holding `T` on the chart fast-forwards and automatically stops at 18:00. START places the mount at Lighthouse Isle `(180,−40)`, surface, heading west toward home, with full meters; clock/tide phase and lifetime ledgers persist. Bring the mount home to the cove pontoon, remaining inside the East Shore current band for at least 20 units of traveled path before leaving it. The debrief shows elapsed time and confirms the in-window start. Completion adds the unique NIGHT ID once; repeats do not add score.

Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file. Never use `Math.random()` or any other source of randomness anywhere in the game.
