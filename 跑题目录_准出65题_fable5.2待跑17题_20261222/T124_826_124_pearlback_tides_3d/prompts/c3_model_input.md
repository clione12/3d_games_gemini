# PEARLBACK TIDES — C3 Model Input

## Task

Continue developing the existing ./index.html game. Do not rebuild a different game. Unless changed below, preserve the following existing systems: the title card/Enter/`R`/`T`/`P`, the tide clock/moving water surface and reef gates with grounding rules, the three movement states and surface-intersection breach, breath and stamina, the intro loop, cameras, HUD, WebAudio, determinism, and the `window.__arena_state` export.

Keep the existing local classic Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

`index.html` must remain directly runnable by double-clicking it through `file://`, and the complete game must stay in this single `index.html`.

This round adds the current fields — four fixed flow bands and one eddy.

### The Flows (vector addition on top of swim speed, surface and underwater alike)

- **North Channel band**: `x ∈ [−100, −60]`, `z ∈ [−50, 150]` — current `(0, +2.5)` (pushing south).
- **East Shore band**: `x ∈ [120, 180]`, `z ∈ [−100, 100]` — current `(−2.0, 0)` (pushing west).
- **Southern Warm band**: `z ∈ [180, 260]`, all x — current `(0, +1.5)`.
- **Maw Rock eddy**: within radius 15 of `(60, 120)`, a counter-clockwise tangential current of `2.0 × (1 − r/15)`, zero outside 15.

Worked anchors that must hold: swimming the North Channel at dive speed 5 with the current covers ground at 7.5 units/s (a 20-unit crossing in ≈2.7 s) and against it at 2.5 units/s (8.0 s); crossing it sideways visibly drifts the track south.

### Reading the Water

A HUD arrow shows the current vector while inside any band. On the surface, foam streaks and drifting particles visibly flow along the current direction everywhere a current exists. Underwater the drift acts on the mount identically — one field, two mediums.

Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file. Never use `Math.random()` or any other source of randomness anywhere in the game.
