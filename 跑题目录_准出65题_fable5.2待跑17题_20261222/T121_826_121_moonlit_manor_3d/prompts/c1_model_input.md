# MOONLIT MANOR — C1 Model Input

## Task

Create a polished 3D stealth-infiltration game called **MOONLIT MANOR** using Three.js: a classic gentleman-thief night heist. One moonlit estate, two patrolling guards with flashlight vision cones, and a thief who must case the manor up to the third-floor study. Being spotted fails the attempt and restarts the manor. No gore and no combat — pure sneaking.

Use the shared classic local Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

Keep the complete game in a single `index.html` in the current directory — the result must run by double-clicking it through `file://`.

Open on an English title card showing the game name and controls. Simulation is paused there; `Enter` begins the infiltration in the west courtyard. `R` at any time performs a full reset to that title card: manor clock to zero, both guards back at their opening positions, the thief back at the start point, the objective restored.

### The Grounds and the Manor

Coordinates: x east, z north; 1 unit = 1 meter; floors F1 `y=0`, F2 `y=4`, F3 `y=8`. A stone perimeter wall (height 2.5) encloses the grounds at `x=±14`, `z=±10`. The manor occupies the interior `x∈[−10,10] × z∈[−8,8]` (wall thickness 0.4) over three floors. Open doorways: servant door in the west face at `x=−10`, `z∈[3.2,4.8]`; garden door in the east face at `x=+10`, `z∈[−4.8,−3.2]`. Interior walls: on F1 at `x=−2` and at `x=+4`, each spanning `z∈[−8,−1]` and `z∈[1,8]` (door gaps `z∈[−1,1]`); on F2 at `x=0` (gap `z∈[−1,1]`); on F3 at `z=0` spanning `x∈[−10,−2]` and `x∈[2,10]` (gap `x∈[−2,2]`). Stairs F1→F2: ramp over `x∈[6.5,9.5], z∈[2,8]`, rising from `y=0` at `z=2` to `y=4` at `z=8`, with a matching opening in the F2 floor. Stairs F2→F3: ramp over `x∈[−9.5,−6.5], z∈[−8,−2]`, rising from `y=4` at `z=−2` to `y=8` at `z=−8`, opening in the F3 floor.

Furniture — every piece is both a visible model and a collision box, in two classes: **TALL** (1.2 m or higher: blocks sight AND movement) and **LOW** (blocks movement only, you can be seen over it):

- Courtyard: fountain LOW (radius 0.6) at `(−12,−1)`; two hedges TALL `1.6×1.0` at `(−12.5, 4.5)` and `(−12.5, −4.5)`.
- F1 west hall: longcase clock TALL `(−9.3, 6)`; sofa LOW `2.4×1.0` `(−7, −2)`; armchair LOW `(−5, 2)`; side cabinet TALL `1.8×0.6` `(−3, 6.5)`.
- F1 middle room: dining table LOW `3.0×1.4` `(1, 2)`; two chairs LOW `(0.5, 3.2)` and `(1.5, 0.8)`.
- F1 east room: crate stack TALL `(5, −6)`; workbench LOW `(5, 5)`.
- F2 library (west half): bookshelves TALL at `(−8, 7.4)`, `(−4, 7.4)`, `(−9.4, 2)`; reading desk LOW `(−5, −3)`.
- F2 landing (east half): settee LOW `(3, −6)`; tall clock TALL `(9.3, −5)`.
- F3 south storage: crate stack TALL `(−4, −4)`; trunk LOW `(3, −3)`. F3 north study: empty except the objective marker.

Set the scene in a cohesive, cool moonlit palette — silver moonlight, warm lamp pools, dark wood and dusty velvet, a classic old-manor silhouette with a coach lamp at the door. The exact decoration beyond the listed props is up to you.

### The Thief

- `WASD` move: walk `3.0` m/s; hold `Shift` to run `5.0` m/s. Third-person follow camera about 3.5 m behind and 2.2 m above, smoothed, pulling in near walls — it must never clip through walls or furniture, never flip or shake on stairs.
- Player collision radius `0.35`; slide along walls and furniture; the stair ramps are walkable.
- Hold `T` for a ×12 time scale: every system (manor clock, guards, timers) scales together.
- Objective: a moonbeam marker in the F3 study at `(0, 5)`. Reach within `1.2` m → a RECON COMPLETE banner shows the elapsed time; the manor stays explorable afterward.

### The Guards (fixed timetables)

Two guards patrol on fixed loops, patrol speed `2.0` m/s, timed against the manor clock (seconds since the attempt began). While walking they face the travel direction; at each pause they sweep their heading `±60°` at `30°/s` (bouncing). They never leave their own floor. Both loops close every `60` s:

**OAKES — F1 loop:** arrive `A(−7,5)` at t=0, pause 8 s → `B(−7,0)` at 10.5 → `C(1,0)` at 14.5, pause 6 s → `D(1,−5)` at 23.0, pause 8 s → `E(1,0)` at 33.5 → `F(−7,0)` at 37.5, pause 8 s → `A(−7,5)` at 48.0, pause 12 s → loop closes at 60. (Legs: 5/8/5/5/8/5 m.)

**PIKE — F2 loop:** arrive `A(−7,5)` at t=0, pause 6 s → `B(−7,0)` at 8.5, pause 4 s → `C(5,0)` at 18.5, pause 6 s → `D(5,5)` at 27.0, pause 8 s → `E(5,0)` at 37.5 → `F(−7,0)` at 43.5, pause 6 s → `A(−7,5)` at 52.0, pause 8 s → closes at 60. (Legs: 5/12/5/5/12/5 m.)

Model each guard as a recognizable figure — cap, uniform jacket, boots, a flashlight in one hand — with a visible walk cycle (swinging arms and legs) and an idle scanning pose during pauses. Never plain boxes, never flat images standing in for models.

### Sight and Getting Caught

- Each guard has a vision cone: FOV `60°`, range `12` m. While the thief stands inside the cone with unobstructed line of sight, a detection meter fills over `0.8` s; outside the cone it drains at `0.5`/s. A full meter → CAUGHT card → the manor restarts automatically (clock, guards, player all reset).
- Body contact closer than `0.9` m to a guard is caught regardless of facing.
- Occlusion: walls and floor slabs block sight; TALL furniture blocks sight; LOW furniture does not. The stairwell openings leave sight open between adjacent floors.
- The flashlight renders as a translucent cone matching the true cone exactly — FOV `60°`, length `12` m, attached to the guard's true heading (the lamp model may sway with the gait; the cone direction does not).

### HUD, Audio, Determinism, State

HUD: manor clock (`T+` seconds), posture (WALK/RUN), a per-guard detection "eye" meter, and the objective line. All audio synthesized with the WebAudio API — no external files: footsteps at walk and run cadences, a low heartbeat whenever any guard's meter exceeds `0.5`, the manor bell tolling every `30` s of the clock, and a caught sting. Moonlight: soft cloud shadows drift across the grounds on a fixed `40` s cycle — a purely atmospheric, deterministic function of the clock. Fixed `1/60` s step; no randomness anywhere; identical inputs replay frame-identically at any time scale. Every frame write the key state into read-only `window.__arena_state`: phase, manorClock, timeScale, player `{x, z, floor, posture, speed}`, guards `[{id, floor, x, z, heading, state, meter}]`, caught, reconDone.

Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file. Never use `Math.random()` or any other source of randomness anywhere in the game.
