# PEARLBACK TIDES — C6 Model Input

## Task

Continue developing the existing ./index.html game. Do not rebuild a different game. Unless changed below, preserve the following existing systems: the title card/Enter/`R`/`T`/`P` and all non-scoring labs, tide and gates, currents, vertical-plane unique-ID rings, the closed calf escort with net prisms and phased orca, three movement states, breath and stamina, cameras, HUD, WebAudio, determinism, and the `window.__arena_state` export.

Keep the existing local classic Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

`index.html` must remain directly runnable by double-clicking it through `file://`, and the complete game must stay in this single `index.html`.

This round adds lift-bag salvage from the wreck cove.

### The Crates

Three sunken crates at fixed spots: `(−150, 160)` at depth `−5`, `(−158, 168)` at `−4`, `(−142, 172)` at `−6`.

### The Lift Bag

`E` within 2 units of a crate attaches a lift bag; `F` cycles inflation 0/1/2/3, visibly swelling. Levels 1/2/3 give buoyancy `1.8/2.1/2.4` units/s²; cargo weight is `−1.6`, so net lift is `0.2/0.5/0.8`. Actual ascent speed is hard-capped at 2.5. Separately maintain a **stress timer**: while the uncapped next-step speed would be at least 2.5, accumulate time; otherwise reset it to 0. At 0.5 continuous seconds flag cargo damage once. Level 2 from −5 reaches `sqrt(2×0.5×5)=2.24`, so it is safe. Level 3 from −6 reaches the cap after 3.906 units of rise and then needs about `2.094/2.5=0.84s` to surface, so it deterministically damages; level 3 from −5 remains at the cap only about 0.44s and is safe.

### Towing and Delivery

At the surface the crate auto-binds to its float and enters tow: the mount's speed multiplies by `0.6`. Tow it to within 5 units of the home pontoon and press `E` to deliver — a crane swing animation lifts it aboard. Base crates have unique IDs C1/C2/C3; lifetime delivery score counts each ID at most once. A rerun may spawn task-local copies for behavior, but repeat delivery of an ID does not increase the lifetime unique set. Salvage IDs, per-run deliveries, stress time, and cargo-damage flags persist in state. The breath meter keeps draining during deep work exactly as built.

Extend `P` with CARGO LAB: SAFE L2 spawns C1 at depth −5 with level 2 attached; DAMAGE L3 spawns C3 at depth −6 with level 3 attached; TOW spawns a surfaced task copy 10 units from home. Lab copies never enter the lifetime crate set or score.

Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file. Never use `Math.random()` or any other source of randomness anywhere in the game.
