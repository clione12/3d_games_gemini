# MOONLIT MANOR — C3 Model Input

## Task

Continue developing the existing ./index.html game. Do not rebuild a different game. Unless changed below, preserve the following existing systems: the title card/Enter/`R`/`T` ×12, WASD/Shift/Ctrl movement (walk 3.0, run 5.0, crouch 1.4) and the follow camera, the manor shell, stairs, and two-class furniture, both guard timetables (OAKES/PIKE at 2.0 m/s with pause sweeps), the vision model (60° cone, 12 m, 0.8 s fill, 0.5/s drain, contact catch), the three-class occlusion (walls/slabs block sight and sound, TALL furniture blocks sight only, LOW blocks neither), footstep noise (0.45 s cadence, radii 8/3/1.5) and its rings, the full guard state machine (ALERT 4 s at 2.6 m/s → SEARCH 20 s ±120° at 45°/s → RETURN by clock), CAUGHT and auto-restart, the recon objective, guard figures and flashlight cones, the cloud-shadow cycle, the HUD, the WebAudio set, determinism, and the `window.__arena_state` export.

Keep the existing local classic Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

`index.html` must remain directly runnable by double-clicking it through `file://`, and the complete game must stay in this single `index.html`.

This round adds the heist planner: the memorizable timetable card and the patrol minimap.

### The Planner Overlay

`Tab` toggles a planner overlay (the game keeps running; the overlay never pauses it). It has two parts:

- **Timetable card**: the exact written loops of both guards, one line per waypoint with arrival time and pause length, exactly the numbers built into the simulation:
  - OAKES (F1): A(−7,5) t=0 pause 8 → B(−7,0) 10.5 → C(1,0) 14.5 pause 6 → D(1,−5) 23.0 pause 8 → E(1,0) 33.5 → F(−7,0) 37.5 pause 8 → A 48.0 pause 12 → closes at 60.
  - PIKE (F2): A(−7,5) t=0 pause 6 → B(−7,0) 8.5 pause 4 → C(5,0) 18.5 pause 6 → D(5,5) 27.0 pause 8 → E(5,0) 37.5 → F(−7,0) 43.5 pause 6 → A 52.0 pause 8 → closes at 60.
- **Patrol minimap**: three small stacked top-down floor plans (F1, F2, F3) of the manor shell, each drawing that floor's guard route as a line with numbered waypoints, plus a live dot and facing tick for each guard.

### Reading Aids

The manor clock on the HUD remains the master reference; the planner numbers must match it to the tenth of a second. During pauses the ±60° head sweep means an arrival time alone is not a safety guarantee — the facing tick on the minimap shows it.

Extend `window.__arena_state` with each guard's current waypoint index and loop-phase time.

Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file. Never use `Math.random()` or any other source of randomness anywhere in the game.
