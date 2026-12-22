# EMBERWATCH — C4 Model Input

## Task

Continue developing the existing ./index.html game. Do not rebuild a different game. Unless changed below, preserve the following existing systems: the title card with `Enter`/`R`, the night street with the engine refill, the first-person firefighter with the `C` camera and 3.2/4.8 u/s movement, the hose ballistics (12 u/s, gravity 10, tank 100, drain 4/s, cooling 20/s, wetting 25/s), the full cell state machine, the 16×12 ground floor with walls, the spread engine (30/18/9 heat/s by the wind-dot rule), the 30 s wind roster, the six doors with the temperature formula (20 + 25 × F − cooling, cooling 5/s capped at 100) and the 3 u backdraft, the corner minimap, the thermal view `V`, the HUD, the WebAudio set, the 12× `T` scale, the fixed 1/60 s step, and the `window.__arena_state` export.

Keep the existing local classic Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

`index.html` must remain directly runnable by double-clicking it through `file://`, and the complete game must stay in this single `index.html`.

This round adds search and rescue: unconscious civilians on a coma clock.

### Victims

Two unconscious civilians at fixed cells: V1 at (8, 7) in room D — behind the D3 door line — and V2 at (3, 10) in room B. Each is a prone figure with a recognizable head, torso, arms, and legs (never a plain box) and a slow chest-rise breathing animation. No blood, no gore anywhere; a victim's status is shown only as a coma bar. Each coma bar starts at 120 s when the incident starts and counts down; a small bar floats over the body and mirrors in the thermal view.

- Press `E` within 1.5 u of a victim to pick them up across your shoulders — one at a time; pressing `E` at a second victim while carrying shows a CARRYING banner. `Q` sets the carried victim down at your feet.
- While carrying, move speed multiplies by 0.7: 2.24 u/s walking, 3.36 running.
- Carry a victim into the street exit glow within 3 u of the fire engine: RESCUED banner, the rescue tally increments, the victim is laid on a stretcher by the engine.
- A victim is LOST when the coma bar reaches 0 or when they lie within 3 u of a backdraft fireball at the moment it detonates: LOST banner, the body turns gray and can no longer be picked up, the lost tally increments.
- In the thermal view victims glow as bright silhouettes with a diamond marker, readable through smoke.

Extend `window.__arena_state` with each victim's position, remaining coma time, carried flag, and the rescued/lost tallies.

Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file. Never use `Math.random()` or any other source of randomness anywhere in the game.
