# MOONLIT MANOR — C5 Model Input

## Task

Continue developing the existing ./index.html game. Do not rebuild a different game. Unless changed below, preserve the following existing systems: the title card/Enter/`R`/`T` ×12, WASD/Shift/Ctrl movement and the follow camera, the manor shell and two-class furniture, both guard timetables at 2.0 m/s with pause sweeps, the vision model (60° cone, 12 m, 0.8 s fill, 0.5/s drain, contact catch), the three-class occlusion, footstep noise (0.45 s cadence, radii 8/3/1.5) and rings, the full state machine (ALERT 4 s/8 s → SEARCH 20 s → RETURN by clock), the `Tab` planner, stones (3 per attempt, 5–14 m, 8 m/s flight, 8 m landing noise), guard state labels, CAUGHT and auto-restart, the recon objective, guard figures and flashlight cones, the HUD, the WebAudio set, determinism, and the `window.__arena_state` export.

Keep the existing local classic Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

`index.html` must remain directly runnable by double-clicking it through `file://`, and the complete game must stay in this single `index.html`.

This round adds light and shadow: fixed shadow zones where a crouching thief is far harder to see.

### Shadow Zones (fixed rectangles per floor)

- F1: `x∈[−10,−2], z∈[−8,−5]` and `x∈[4,10], z∈[−8,−5]`
- F2: `x∈[−10,−1], z∈[2,8]`
- F3: `x∈[2,10], z∈[0,8]`

Render the zones subtly darker than the moonlit floor so their edges can be read.

### The Rule

While the thief is **crouched AND inside a shadow zone**, every guard's vision range against the thief is halved: **12 m → 6 m**. Standing inside a zone gives no reduction; crouching outside a zone gives no reduction. The HUD gains a light indicator, `EXPOSED / SHADOW`, flipped exactly at the zone boundaries.

The drifting cloud shadows stay purely atmospheric — they change neither the light indicator nor any detection. Only the fixed rectangles above count.

Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file. Never use `Math.random()` or any other source of randomness anywhere in the game.
