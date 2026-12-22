# MOONLIT MANOR — C2 Model Input

## Task

Continue developing the existing ./index.html game. Do not rebuild a different game. Unless changed below, preserve the following existing systems: the title card/Enter/`R` full reset and `T` ×12 time scale, WASD/Shift movement (walk 3.0, run 5.0) and the follow camera, the manor shell, stairs, and two-class furniture, both guard timetables (OAKES/PIKE at 2.0 m/s with pause sweeps), the vision model (60° cone, 12 m, 0.8 s fill, 0.5/s drain, contact catch at 0.9 m), CAUGHT and the manor auto-restart, the recon objective, the guard figures with flashlight cones, the cloud-shadow cycle, the HUD (clock/posture/eye), the WebAudio set, determinism, and the `window.__arena_state` export.

Keep the existing local classic Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

`index.html` must remain directly runnable by double-clicking it through `file://`, and the complete game must stay in this single `index.html`.

This round adds crouching, footstep noise, and the guard investigation state machine.

### Crouch

`Ctrl` toggles crouch: speed `1.4` m/s, camera lowers, posture HUD gains a third state (WALK/RUN/CROUCH). Standing back up restores 3.0/5.0. Running requires standing.

### Footstep Noise

- While moving, a footstep event fires every `0.45` s. Each event emits noise with a radius by posture: **run 8 m / walk 3 m / crouch 1.5 m**. Draw a brief expanding ring on the ground at each step whose visible radius equals the noise radius.
- Sound propagation: interior and exterior walls and floor slabs block sound (straight-line check); furniture never blocks sound. Sound passes through open doorways and stairwell openings.

### The Guard State Machine

A guard whose patrol hears a noise event (guard center within the event radius, wall rule above) leaves PATROL:

- **ALERT**: walks at `2.6` m/s to the point where the step was made, then stands looking for **4 s**;
- **SEARCH**: in place at that point, sweeps his heading `±120°` at `45°/s` for **20 s**;
- **RETURN**: walks at patrol speed (2.0 m/s) by the shortest way to the nearest waypoint of his own route, then re-enters the timetable **at the current manor clock** (he snaps back onto schedule, not to where he left it);
- back to **PATROL**.

A newer noise heard during ALERT, SEARCH, or RETURN restarts ALERT at the new source (latest sound wins). If a source point is unreachable, the guard stops at the nearest reachable point within 10 s and runs his look timer there.

### HUD, State

Add the three-state posture indicator and the footstep rings. Extend `window.__arena_state` with posture, the last few noise events `{x, z, radius, time}`, and per-guard `{state, stateTimer}`.

Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file. Never use `Math.random()` or any other source of randomness anywhere in the game.
