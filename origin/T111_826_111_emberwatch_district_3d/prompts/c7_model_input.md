# EMBERWATCH — C7 Model Input

## Task

Continue developing the existing ./index.html game. Do not rebuild a different game. Unless changed below, preserve the following existing systems: the title card with `Enter`/`R`, the night street with the engine refill, the first-person firefighter with the `C` camera and 3.2/4.8 u/s movement (0.7 carried), the hose ballistics (12 u/s, gravity 10, tank 100, drain 4/s, cooling 20/s, wetting 25/s), the full cell state machine, the three-floor grid and spread engine (30/18/9 heat/s horizontally, 24 heat/s vertically), the wind roster, the six doors with the temperature formula and the 3 u backdraft, the victims with 120 s coma bars and pickup/carry/rescue at the engine glow, the six beams with 45 s burn-through and 3×3 collapses, the room smoke formula, the corner minimap with `[`/`]` floor switching, the thermal view `V`, the HUD with per-floor counts, the WebAudio set, the 12× `T` scale, the fixed 1/60 s step, and the `window.__arena_state` export.

Keep the existing local classic Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

`index.html` must remain directly runnable by double-clicking it through `file://`, and the complete game must stay in this single `index.html`.

This round opens the hydrant network and the water economy of a long shift.

### Hydrants (all numbers fixed)

Three hydrants at fixed world positions: H1 at (3, −4) and H2 at (14, −4) on the street, H3 at (−3, 6) in the west alley. Each is a recognizable hydrant — barrel, caps, and bonnet — never a plain box.

- Press `E` within 2 u of a hydrant to start a 3-second connection shown as a progress ring; stepping outside the 2 u radius pauses it, stepping back resumes.
- Connected: a hose line renders from the hydrant to your nozzle, spraying stops draining the tank, and the tank refills at 25/s up to 100 — the stream can run indefinitely.
- Hose reach is 25 u: moving farther than 25 u from the connected hydrant auto-detaches with a HOSE LIMIT banner and tank economy resumes (drain 4/s).
- `E` on the connected hydrant disconnects manually. The fire engine's 2 u-radius 25/s refill and the street exit glow stay exactly as they are.

Add a hydrant click and a water-charging whoosh to the synthesized audio. Extend `window.__arena_state` with the connection state (which hydrant, progress, distance).

Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file. Never use `Math.random()` or any other source of randomness anywhere in the game.
