# EMBERWATCH — C8 Model Input

## Task

Continue developing the existing ./index.html game. Do not rebuild a different game. Unless changed below, preserve the following existing systems: the title card with `Enter`/`R`, the night street with the engine refill, the first-person firefighter with the `C` camera and 3.2/4.8 u/s movement (0.7 carried), the hose ballistics (12 u/s, gravity 10, tank 100, drain 4/s, cooling 20/s, wetting 25/s), the full cell state machine, the three-floor grid and spread engine (30/18/9 heat/s horizontally, 24 heat/s vertically), the wind roster, the doors with the temperature formula and the 3 u backdraft, the victims with 120 s coma bars and pickup/carry/rescue, the six beams with 45 s burn-through, the room smoke formula, the three hydrants with 3 s connection, unlimited flow, and 25 u reach, the corner minimap with floor switching, the thermal view `V`, the HUD, the WebAudio set, the 12× `T` scale, the fixed 1/60 s step, and the `window.__arena_state` export.

Keep the existing local classic Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

`index.html` must remain directly runnable by double-clicking it through `file://`, and the complete game must stay in this single `index.html`.

This round adds three hazard variants and a fixed incident roster.

### Incident Roster

`N` at the title card cycles the roster; `Enter` starts the selection. Entry one is TENEMENT — the standing three-floor incident with its two victims V1 (8, 7) and V2 (3, 10). Switching entries resets fire, victims, doors, beams, and clock deterministically; every entry loads identically each time.

### CHEM LAB

Ignition: six flaming cells at x 12–14, z 6–7 in room E; one victim at (12, 10). Every cell of room E counts as chemical storage: heat injection from FLAMING cells inside room E is multiplied by 1.5 — downwind 0.75 cells/s (45 heat/s), crosswind 0.45 (27), upwind 0.225 (13.5). A chemical haze tint marks the room.

### BRUSH LINE

The backyard is wildland shrub fuel: cells x 0–15, z 12–19, open to the full wind. Ignition: five flaming cells at x=0, z 14–18 and five smolder cells at x=1, z 14–18. One victim: a groundskeeper at (15, 18). Spot fires: every 8 s of incident clock while at least one yard cell is FLAMING, one ember launches from the downwind-most flaming yard cell (ties broken by smallest x, then smallest z), arcs as a glowing particle, and lands on the cell 6 u downwind (rounded to the nearest cell); if that landing cell is DRY shrub it becomes SMOLDER with heat 20. The ember schedule is a pure function of the clock and fire state — no randomness.

### BASEMENT

The basement slab opens: cells x 2–13, z 2–11, reached by a railed stair descending from ground-floor room B through a 2×2 opening at cells x 4–5, z 10–11. Ignition: nine flaming cells at x 6–8, z 5–7. One victim at (12, 8); a load beam b6 at (7, 5) sits inside the ignition patch with its 45 s burn-through running from the start. The wind roster never reaches underground: all four directions spread at 0.3 cells/s (18 heat/s flat). Basement smoke carries a 1.5 multiplier: `s = (0.15 × flaming + 0.05 × smolder) × 1.5`. The stair opening follows the vertical rule: while a cell inside its footprint is FLAMING, the cells bordering the hole on the floor above take 24 heat/s.

Extend `window.__arena_state` with the selected roster entry and its per-variant counters.

Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file. Never use `Math.random()` or any other source of randomness anywhere in the game.
