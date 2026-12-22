# EMBERWATCH — C6 Model Input

## Task

Continue developing the existing ./index.html game. Do not rebuild a different game. Unless changed below, preserve the following existing systems: the title card with `Enter`/`R`, the night street with the engine refill, the first-person firefighter with the `C` camera and 3.2/4.8 u/s movement (0.7 carried), the hose ballistics (12 u/s, gravity 10, tank 100, drain 4/s, cooling 20/s, wetting 25/s), the full cell state machine, the ground-floor grid and spread engine (30/18/9 heat/s by the wind dot rule), the wind roster, the six doors with the temperature formula and the 3 u backdraft, the victims with 120 s coma bars and pickup/carry/rescue, the two ground-floor beams with the 45 s burn-through and 3×3 rubble collapse, the corner minimap, the thermal view `V`, the HUD, the WebAudio set, the 12× `T` scale, the fixed 1/60 s step, and the `window.__arena_state` export.

Keep the existing local classic Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

`index.html` must remain directly runnable by double-clicking it through `file://`, and the complete game must stay in this single `index.html`.

This round moves the fire upstairs: two more floors, two vertical shafts, and chimney smoke.

### Upper Floors

Floors 2 and 3 open above the same 16×12 footprint, 3 u story height. Each upper floor is partitioned by a wall along x=6 (gap at z=7) and a wall along z=6 (gap at x=4), giving rooms NW (x 0–5, z 0–5), NE (x 6–15, z 0–5), SW (x 0–5, z 6–11), SE (x 6–15, z 6–11). Two vertical openings:

- The stairwell: footprint cells x 13–15, z 9–11. These cells are stair floor on every level — a railed switchback ramp climbs from F1 to F2 to F3; the player walks all three floors.
- The service shaft: a 2×2 open hole at cells x 7–8, z 8–9 piercing the F2 and F3 slabs (railed, no floor cells in the hole; the F1 cells beneath are ordinary floor in room D).

Upper-floor windows glow when rooms burn; smoke drifts downwind.

### Vertical Spread (fixed)

- While a cell inside the stairwell footprint is FLAMING, the stacked cell directly above it on the next floor takes 24 heat/s (rate 0.4 cells/s — it flames 2.5 s after its lower neighbor).
- While a cell inside the shaft footprint on the floor below is FLAMING, every cell sharing an edge with the hole on the floor above takes 24 heat/s.
- Vertical injection does not stack with more flaming cells below, and sums with horizontal injection on the receiving cell.

### Smoke (derived from fire counts only)

Each room carries a smoke level `s = 0.15 × flaming + 0.05 × smolder` in that room. At s ≥ 0.5 a haze fills the room; at s ≥ 0.8 visibility drops to 3 u (a fog volume around the camera). Chimney effect: a room whose footprint sits above a room with flaming cells inside a shared vertical opening adds `0.1 ×` the lower room's flaming count to its own s. Smoke volumes derive only from fire-cell counts — no timers, no randomness. The thermal view reads through smoke.

### Clear Condition, Beams, Minimap

- The incident clears only with no FLAMING or SMOLDER cell on any floor: show BUILDING CLEAR. The HUD gains per-floor fire counts (F1/F2/F3); the minimap switches floors with `[` and `]`.
- The beam table grows: b3 at (3, 3) and b4 at (8, 4) on F2, b5 at (12, 9) on F3, same rules as the ground-floor beams. A collapse on an upper floor opens a hole in that floor: a player standing in the 3×3 zone falls through to the floor below with a 2 s stun; a victim in the zone is LOST.

Extend `window.__arena_state` with floor indices, per-floor counts, and room smoke levels.

Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file. Never use `Math.random()` or any other source of randomness anywhere in the game.
