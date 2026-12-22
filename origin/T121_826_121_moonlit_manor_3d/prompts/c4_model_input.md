# MOONLIT MANOR — C4 Model Input

## Task

Continue developing the existing ./index.html game. Do not rebuild a different game. Unless changed below, preserve the following existing systems: the title card/Enter/`R`/`T` ×12, WASD/Shift/Ctrl movement and the follow camera, the manor shell and two-class furniture, both guard timetables at 2.0 m/s with pause sweeps, the vision model (60° cone, 12 m, 0.8 s fill, 0.5/s drain, contact catch), the three-class occlusion (walls/slabs block sound too, TALL furniture does not block sound), footstep noise (0.45 s cadence, radii 8/3/1.5) and rings, the full state machine (ALERT 4 s → SEARCH 20 s → RETURN by clock), the `Tab` planner with timetable card and patrol minimap, CAUGHT and auto-restart, the recon objective, guard figures and flashlight cones, the cloud-shadow cycle, the HUD, the WebAudio set, determinism, and the `window.__arena_state` export.

Keep the existing local classic Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

`index.html` must remain directly runnable by double-clicking it through `file://`, and the complete game must stay in this single `index.html`.

This round adds thrown stones — the classic distraction — and guard state labels.

### Throwing Stones

- Hold `Q` to charge: a landing marker slides forward along the thief's facing from `5` m to `14` m linearly over `1.2` s and clamps at 14. Release to throw: the stone flies a ballistic arc at a constant `8` m/s horizontal speed, so flight time equals distance ÷ 8, and lands exactly on the marker.
- **3 stones per manor attempt**; the supply refills when the manor restarts. With zero stones `Q` does nothing and the HUD shows EMPTY.
- The throw itself is silent. Only the landing makes noise: radius **8 m**, same wall rule as footsteps (walls and slabs block, furniture does not).
- A stone landing triggers **ALERT with an 8-second look** at the landing point (footsteps give 4 s), then the usual SEARCH 20 s and RETURN. Newest sound still wins.

### State Labels

Above each guard, a small icon-plus-text label shows his current state, one of `PATROL / ALERT / SEARCH / RETURN`, switching the moment the state machine does.

### State

Extend `window.__arena_state` with stone count, the charged landing distance while aiming, and the active stone flight if one is airborne.

Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file. Never use `Math.random()` or any other source of randomness anywhere in the game.
