# MOONLIT MANOR — C6 Model Input

## Task

Continue developing the existing ./index.html game. Do not rebuild a different game. Unless changed below, preserve the following existing systems: the title card/Enter/`R`/`T` ×12, WASD/Shift/Ctrl movement and the follow camera, the manor shell and two-class furniture, both guard timetables at 2.0 m/s with pause sweeps, the vision model (60° cone, 12 m, 0.8 s fill, 0.5/s drain, contact catch), the three-class occlusion, footstep noise (radii 8/3/1.5) and rings, the full state machine (ALERT 4 s/8 s → SEARCH 20 s → RETURN by clock) with state labels, the `Tab` planner, stones (3 per attempt, 5–14 m, 8 m landing noise), the shadow zones with the crouch-halving rule (guard range 6 m against a crouched thief in shadow), the EXPOSED/SHADOW indicator, CAUGHT and auto-restart, the recon objective, guard figures and flashlight cones, the cloud-shadow cycle, the HUD, the WebAudio set, determinism, and the `window.__arena_state` export.

Keep the existing local classic Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

`index.html` must remain directly runnable by double-clicking it through `file://`, and the complete game must stay in this single `index.html`.

This round adds sweeping security cameras, the alarm, and the breaker blackout.

### Cameras (fixed mounts and sweep)

Three cameras, mounted `2.6` m high on the walls:

| id | mount (floor) | base heading |
|---|---|---|
| CAM-1 | `(-6, -7.7)` F1 | 0° (+z) |
| CAM-2 | `(7, -7.7)` F1 | 0° (+z) |
| CAM-3 | `(9.7, 0)` F2 | 270° (−x) |

Each camera: FOV `45°`, range `8` m, rendered as a faint red fan plus a small camera head. Its heading is a pure function of the manor clock `t`: **heading = base + 60°·sin(2π·t/6)** — a ±60° sweep on a 6 s period, phase-locked to the clock.

Camera detection: a camera meter fills over **1.5 s** of continuous unobstructed view (drains at 0.5/s out of view; walls, slabs, and TALL furniture occlude). At full → **ALARM**: the manor bell tolls repeatedly, every guard enters SEARCH walking to the thief's position at that moment (then the usual 20 s sweep and RETURN), and the manor's alarm flag stays lit for the rest of the attempt (a HUD banner) — it clears only when the manor restarts.

The sweep makes timing matter: crossing the base line is quick (about `0.73 s` inside the cone per pass — safe to cross), while lingering in the edge band at `37.5°` or more off the base heading dwells `2.5 s` or longer and trips the alarm.

The crouch-in-shadow rule applies to cameras too: against a crouched thief inside a shadow zone, camera range halves to `4` m.

### Breakers and the Blackout

Three breaker boxes per the fixed table: **BRK-1** F1 `(1, -7.7)`, **BRK-2** F2 `(-9.7, 0)`, **BRK-3** F3 `(0, -7.7)`. Press `E` within `1.2` m to flip one:

- **60 s blackout**: every camera stops — lamps dark, heads frozen, no detection — and red emergency lamps come on; the HUD shows the countdown.
- While the blackout is active, all breakers are locked (`E` shows NO POWER).
- When power returns, each camera head snaps back to the clock-formula heading — the sweep resumes phase-locked to the manor clock, not to the moment of reconnection.
- Flipping a breaker makes a small noise: radius `2` m, same wall rule — a guard standing close enough will come to investigate you.

### State

Extend `window.__arena_state` with per-camera `{x, z, floor, heading, meter}`, the blackout flag and its remaining seconds, and the manor alarm flag.

Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file. Never use `Math.random()` or any other source of randomness anywhere in the game.
