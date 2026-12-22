# EMBERWATCH — C9 Model Input

## Task

Continue developing the existing ./index.html game. Do not rebuild a different game. Unless changed below, preserve the following existing systems: the title card with `Enter`/`R`/`N` and the four-entry incident roster, the night street with the engine refill, the first-person firefighter with the `C` camera and 3.2/4.8 u/s movement (0.7 carried), the hose ballistics (12 u/s, gravity 10, tank 100, drain 4/s, wetting 25/s), the full cell state machine, the three-floor grid and spread engine, the wind roster, the doors with the temperature formula and the 3 u backdraft, the victims with pickup/carry/rescue, the six beams with 45 s burn-through, the room smoke formula, the three hydrants with 3 s connection, unlimited flow, and 25 u reach, the thermal view `V`, the HUD, the WebAudio set, the 12× `T` scale, the fixed 1/60 s step, and the `window.__arena_state` export.

Keep the existing local classic Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

`index.html` must remain directly runnable by double-clicking it through `file://`, and the complete game must stay in this single `index.html`.

This round retunes three constants and removes the fire heatmap minimap.

### Tuning (modify)

- Downwind spread rises from `0.5` to **`0.6`** cells/s — downwind heat injection from 30 to **36** heat/s, so a downwind neighbor flames 1.67 s after its neighbor and a free front covers 18 cells in 30 s. The chemical multiplier stays 1.5, so CHEM downwind becomes 0.9 cells/s (54 heat/s). Crosswind 0.3, upwind 0.15, basement 0.3, and the vertical 24 heat/s are untouched.
- Hose cooling drops from `20` to **`17`** heat/s — wetting stays 25/s, so a fresh flaming cell still soaks to 150 water in 6 s, but draining a re-heated smolder cell from heat 59 to below 0 now takes about 3.5 s instead of 2.95 s.
- Victim coma bars drop from `120` to **`100`** s.

Every mode — drills and roster entries alike — uses these new constants: one fire, one truth.

### Remove the Minimap (remove)

REMOVE the corner fire heatmap minimap entirely, with zero residue: no grid square overlay, no floor-switch keys, no toggle, no hidden rendering path, in any mode. Reading the fire is eyes and thermal view only — the thermal view `V` stays exactly as it is.

### Regression

Everything not named above stays exactly as built: door cooling 5/s with the 100 cap (a 95 door still needs 10 s to reach 45), tank 100 with drain 4/s, wetting 25/s, the soak threshold 150, the 45 s burnout and beam burn-through, the 8 s ember schedule with its +6 u landing rule, the smoke coefficients, the hydrant network, the four roster entries, and the fixed layouts. Identical inputs still replay frame-identically at the fixed 1/60 s step.

Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file. Never use `Math.random()` or any other source of randomness anywhere in the game.
