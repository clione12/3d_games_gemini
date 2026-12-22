# EMBERWATCH — C10 Model Input

## Task

Continue developing the existing ./index.html game. Do not rebuild a different game. Unless changed below, preserve the following existing systems: the title card with `Enter`/`R`/`N` and the four drill entries, the night street with the engine refill, the first-person firefighter with the `C` camera and 3.2/4.8 u/s movement (0.7 carried), the hose ballistics (12 u/s, gravity 10, tank 100, drain 4/s, cooling 17/s, wetting 25/s), the full cell state machine, the three-floor grid and spread engine (downwind 36, crosswind 18, upwind 9, vertical 24 heat/s), the wind roster, the doors with the temperature formula and the 3 u backdraft, the victims with 100 s coma bars, pickup/carry/rescue, the six beams, the smoke formula, the hydrant network, the thermal view `V`, the HUD, the WebAudio set, the 12× `T` scale, the fixed 1/60 s step, and the `window.__arena_state` export.

Keep the existing local classic Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

`index.html` must remain directly runnable by double-clicking it through `file://`, and the complete game must stay in this single `index.html`.

This round binds everything into a five-incident duty season with a rated scorecard.

### The Duty Season

The roster gains a first entry, DUTY SEASON, and it becomes the default; `N` still cycles, `Enter` starts the selection, and the four drills stay intact. The season runs five fixed incidents in order, each with a fixed layout loading identically every run:

1. GROUND FLOOR: the shop ignition (six flaming cells x 8–10, z 1–2 with the smolder ring); one victim at (8, 7).
2. CHEM LAB: six flaming cells x 12–14, z 6–7 in room E with the 1.5 chemical multiplier; one victim at (12, 10).
3. UPPER FLOORS: four flaming cells on F2 at x 11–12, z 7–8 beside the stairwell; two victims — F2 (8, 2) and F3 (4, 8).
4. BRUSH LINE: the yard fire line with its 8 s embers; one victim at (15, 18).
5. BASEMENT: nine flaming cells x 6–8, z 5–7; one victim at (12, 8); beam b6 under the patch.

Six victims in total across the season. An incident ends when no FLAMING or SMOLDER cell remains anywhere — extinguished and burned-out both count as ended. After each incident an intermission card shows the running tallies (cleared, rescued, lost, hose-discipline flag); `Enter` continues. `Tab` opens the running results screen any time; the final card after incident five shows the full formula and rating.

### Scoring (fixed formula)

`TOTAL = CLEARED × 150 + RESCUED × 200 + HOSE DISCIPLINE 300 − LOST × 100`

- CLEARED: one per ended incident, at most five.
- RESCUED: one per victim delivered to the street exit glow, at most six.
- HOSE DISCIPLINE +300: kept only when the whole season records zero DRY LINE events — squeezing the trigger with an empty tank while not connected to a hydrant shows a DRY LINE banner the moment it happens and forfeits the bonus (inside drills the banner shows with no further effect).
- LOST: one per victim lost (coma bar, backdraft, or collapse), −100 each.

Ratings: **S ≥ 1100, A ≥ 900, B ≥ 700**, otherwise C. Ceiling: 5 × 150 + 6 × 200 + 300 = 2250. Worked samples: 2 cleared + 4 rescued + no bonus − no losses = 1100 → S; 4 × 150 + 2 × 200 − 100 = 900 → A; 2 × 150 + 2 × 200 = 700 → B.

`R` performs the full reset as always and clears the season ledger with it. Extend `window.__arena_state` with the season ledger: incident index, tallies, dry-line flag, total, and rating.

Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file. Never use `Math.random()` or any other source of randomness anywhere in the game.
