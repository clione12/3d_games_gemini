# EMBERWATCH — C2 Model Input

## Task

Continue developing the existing ./index.html game. Do not rebuild a different game. Unless changed below, preserve the following existing systems: the English title card with `Enter` start and full `R` reset, the night street scene with the fire engine and its 2 u-radius 25/s refill, the first-person firefighter with the `C` external camera and 3.2/4.8 u/s movement, the ballistic hose stream (12 u/s, gravity 10, tank 100, drain 4/s, cooling 20/s, wetting 25/s), the cell state machine with every threshold (heat > 0, 60, 150, heat < 0 AND water ≥ 60, 45 s burnout), the ROOM CLEAR banner, the thermal view `V`, the HUD with tank gauge and cell readout, the synthesized WebAudio set, the 12× `T` time scale, the fixed 1/60 s step, and the `window.__arena_state` export.

Keep the existing local classic Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

`index.html` must remain directly runnable by double-clicking it through `file://`, and the complete game must stay in this single `index.html`.

This round opens the tenement's whole ground floor and puts the fire on the wind.

### The Ground Floor

The burning shop was the street-front corner of a full ground floor: a 16×12-cell slab (cells x 0–15, z 0–11, each 1 u, anchor at world (0,0)), the shop being cells x 6–15, z 0–4. Interior walls with one-cell doorway gaps: wall along x=6 (z 0–11, gap at z=4), wall along x=11 (z 0–11, gap at z=8), wall along z=5 (x 6–15, gap at x=9), wall along z=7 (x 0–5, gap at x=2). This makes rooms A (x 0–5, z 0–6), B (x 0–5, z 7–11), C (x 6–15, z 0–4), D (x 6–10, z 5–11), E (x 11–15, z 5–11). The street-front entrance stays at z=0, x=9; a rear doorway opens on z=12 at x=12 into a backyard. A visible wall is exactly a collision wall: it blocks walking and blocks fire.

The incident starts from the same shop ignition (six flaming cells x 8–10, z 1–2 and the ten-cell smolder ring) — and the fire grows.

### Spread Engine (all numbers fixed)

Fire spreads cell to cell across the 4-neighborhood only, and only when no wall lies on the shared edge. Every FLAMING cell injects heat into each open neighbor at `60 × rate` heat/s, the rate set by the dot product of the step direction with the wind direction:

- dot ≥ 0.5 → rate 0.5 (downwind),
- dot ≤ −0.5 → rate 0.15 (upwind),
- otherwise → rate 0.3 (crosswind).

A DRY cell with heat > 0 becomes SMOLDER; a SMOLDER cell at heat ≥ 60 becomes FLAMING. So a downwind neighbor flames 2 s after its neighbor (front speed 0.5 cells/s), a crosswind one in 3.33 s (0.3 cells/s), an upwind one in 6.67 s (0.15 cells/s); left alone 30 s a front covers 15 cells downwind, 9 across, 4.5 against. Contributions from several flaming neighbors sum. Heat stays clamped to [−40, 120]; hosing still cools at 20/s and wets at 25/s.

### The Wind Roster (fixed, no randomness)

Wind direction follows the incident clock, changing every 30 s and repeating every 240 s: East (0–30), Southeast (30–60), South (60–90), Southwest (90–120), West (120–150), Northwest (150–180), North (180–210), Northeast (210–240). East = +x, South = +z, North = −z, West = −x. With a diagonal wind, two orthogonal steps count as downwind (0.5) and two as upwind (0.15) by the dot rule. The HUD shows a wind arrow; smoke and flame tongues lean downwind.

### Minimap and State

Add a small corner minimap drawing the ground-floor grid, one colored square per cell: red FLAMING, gray SMOLDER, blue EXTINGUISHED, black CHARRED, dark DRY — matching the real cell states every frame. Extend `window.__arena_state` with the wind slot and per-room fire counts.

Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file. Never use `Math.random()` or any other source of randomness anywhere in the game.
