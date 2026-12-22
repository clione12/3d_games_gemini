# EMBERWATCH — C3 Model Input

## Task

Continue developing the existing ./index.html game. Do not rebuild a different game. Unless changed below, preserve the following existing systems: the title card with `Enter`/`R`, the night street with the engine refill, the first-person firefighter with the `C` camera and 3.2/4.8 u/s movement, the hose ballistics (12 u/s, gravity 10, tank 100, drain 4/s, cooling 20/s, wetting 25/s), the full cell state machine with every threshold, the 16×12 ground-floor grid with all four interior walls, the spread engine (30/18/9 heat/s by the wind-dot rule), the 30 s wind roster, the corner minimap, the thermal view `V`, the HUD, the WebAudio set, the 12× `T` scale, the fixed 1/60 s step, and the `window.__arena_state` export.

Keep the existing local classic Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

`index.html` must remain directly runnable by double-clicking it through `file://`, and the complete game must stay in this single `index.html`.

This round makes every doorway a real door — with a temperature and a backdraft.

### Doors

Six door panels at the fixed gaps: interior D1 (x=6, z=4), D2 (x=11, z=8), D3 (z=5, x=9), D4 (z=7, x=2), plus the exterior front door (z=0, x=9) and rear door (z=12, x=12). Press `E` within 1.5 u to toggle a door with a swing animation and a creak. A closed door is a wall segment — it blocks fire spread and walking; an open door lets the front cross its cell.

### Door Temperature (fixed formula)

Each door tracks the rooms on both sides and takes the flaming count F of the hotter side. Effective temperature = `20 + 25 × F − cooling`, shown on the HUD as `DOOR <t>°C` whenever the nozzle points at the panel. Hosing a door adds cooling at 5/s, stored per door, persistent, capped at 100. Worked anchors: three flaming cells beyond → 95; hosing 10 s adds 50 cooling → 45; a room with eight flaming cells reads 220 and even at the 100 cooling cap reads 120 — seven or more flaming cells stay backdraft-dangerous after maximum cooling.

### Backdraft

Opening a door whose effective temperature is ≥ 80 triggers a backdraft: a fireball 3 u in radius from the door center, a synthesized boom and screen flash, the player knocked back about 2 u and stunned 1.5 s (no movement, stream cuts off), the door slamming back closed, and every DRY cell within 3 u of the door on the side it was opened from flashing to SMOLDER with heat 10. Cool the door below 80 before opening and it opens without a blast.

Extend `window.__arena_state` with per-door open flag, effective temperature, and stored cooling.

Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file. Never use `Math.random()` or any other source of randomness anywhere in the game.
