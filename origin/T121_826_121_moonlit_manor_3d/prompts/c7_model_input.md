# MOONLIT MANOR — C7 Model Input

## Task

Continue developing the existing ./index.html game. Do not rebuild a different game. Unless changed below, preserve the following existing systems: the title card/Enter/`R`/`T` ×12, WASD/Shift/Ctrl movement and the follow camera, the manor shell and two-class furniture, both guard timetables at 2.0 m/s with pause sweeps, the vision model (60° cone, 12 m; 6 m against a crouched thief in shadow) with fill/drain and contact catch, the three-class occlusion, footstep noise (radii 8/3/1.5) and rings, the full state machine with labels, the `Tab` planner, stones (3 per attempt, 8 m landing noise, 8 s look), the shadow zones, the three cameras with the ±60°/6 s clock-locked sweep and 1.5 s detection, the alarm and its persistent flag, the breaker blackout (60 s, red lamps, clock-synced restore, 2 m flip noise), CAUGHT and auto-restart, the recon objective, guard figures and flashlight cones, the HUD, the WebAudio set, determinism, and the `window.__arena_state` export.

Keep the existing local classic Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

`index.html` must remain directly runnable by double-clicking it through `file://`, and the complete game must stay in this single `index.html`.

This round adds the loot: eight collectibles per manor and a three-slot backpack.

### Collectibles (fixed positions)

| item | position (floor) |
|---|---|
| sundial plaque | `(-12, 4)` courtyard |
| mantel clock | `(-8, 6.5)` F1 |
| silver candlestick | `(-4, -6)` F1 |
| ming vase | `(1, -6)` F1 |
| brass compass | `(8, 2)` F1 |
| library globe | `(-7, 3)` F2 |
| opera glasses | `(5, -4)` F2 |
| music box | `(-5, -5)` F3 |

Each renders as a small recognizable prop on a shelf, table, or plinth — never a floating colored cube.

### Backpack

- `E` within `1.2` m of a collectible picks it up: the prop disappears from the scene and its name fills a backpack slot on the HUD. Beyond 1.2 m, `E` does nothing.
- The backpack holds **3 items**. With all slots full, `E` on a collectible shows a BACKPACK FULL banner and refuses the pickup.
- The **loot bag** sits at the start point `(-13, 1.5)`. `E` there deposits everything carried: slots empty and the banked counter on the HUD increases.
- Carrying changes nothing about speed, posture, or noise.
- Getting caught restarts the whole attempt: every collectible returns to its listed position and the banked counter resets to zero.

Extend `window.__arena_state` with backpack contents and the banked count.

Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file. Never use `Math.random()` or any other source of randomness anywhere in the game.
