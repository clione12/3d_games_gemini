# Longshot Ridge — C3 Model Input

## Task

Continue developing the current **Longshot Ridge** `index.html`. Do not rebuild a different game. Unless changed below, preserve the existing ridge firing position and valley scenery, the fixed prone mouse-look aiming, the bolt-action rifle with its `0.6`-second bolt cycle, the simulated projectile ballistics at `300` m/s with gravity `9.8` m/s², the `4×` scope with its mil reticle, the breathing sway and 4.0-second breath hold with recovery rule, the static drill with nine targets at 200/400/600 meters and 10/8/5/2 ring scoring, the rail-cart drill with its three speeds and head/torso scoring, both results boards, the WebAudio sound set, Pause/Resume, Ready/Enter, `R` reset, the HUD, determinism, and the `window.__arena_state` export.

Keep the existing local classic Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

`index.html` must remain directly runnable by double-clicking it through `file://`, and the complete game must stay in this single `index.html`.

This round adds the first infiltration mission: a daylight strike against a valley outpost, with an exposure system that punishes careless trigger discipline.

### Mission Select and Operation First Light

Extend the Ready screen into a mission select: `1` chooses the static range drill, `2` chooses the rail-cart drill, `3` chooses **MISSION 1 — OPERATION FIRST LIGHT**, and `Enter` starts the selected mode. The Ready screen lists all three with their controls.

Operation First Light takes place in full daylight under a clear sky. Across the valley, east of the range axis, an enemy outpost occupies a cluster of low structures: two barracks huts, a radio mast, sandbag walls, and fuel drums — dressing details are up to you, but the outpost must read as a small military compound, never a cluster of identical boxes. From the same fixed firing position, the player must destroy **three supply crates** at hardcoded positions:

- Crate A: `300` meters downrange, `60` meters east of the range axis, beside the west hut.
- Crate B: `380` meters downrange, on the outpost's central yard, `10` meters west of the radio mast.
- Crate C: `450` meters downrange, `80` meters east of the axis, under a camouflage net at the east edge.

Each crate is a recognizable military supply crate `1.2` meters tall with lid, ribs, and stencil markings. A single bullet striking a crate destroys it: the crate bursts into a short hardcoded debris-and-smoke effect, is removed from play, and the objective counter updates. Destroying all three crates completes the mission.

### Patrols and Vision Cones

Three guards patrol the outpost on hardcoded waypoint loops, walking at `1.2` m/s and turning to face their direction of travel; each guard is a recognizable figure with head, torso, arms, legs, and a slung rifle, with a distinguishable walk pose. Their loops (hardcoded waypoints, in meters relative to the firing position, east positive):

- Guard 1: loops around the west hut at points `(290, 50)`, `(310, 50)`, `(310, 70)`, `(290, 70)` (downrange, east).
- Guard 2: patrols the central yard between `(370, -5)`, `(390, -5)`, `(390, 15)`, `(370, 15)`.
- Guard 3: walks the east perimeter between `(440, 70)`, `(460, 70)`, `(460, 90)`, `(440, 90)`.

Each guard carries a visible **vision cone**: a translucent wedge in front of the guard, half-angle `25` degrees, range `60` meters, fixed to the guard's facing direction and sweeping as the guard turns at waypoints. The cones are part of the world's readability; the player's firing position is far outside cone range, so detection in this mission comes from sound, not sight.

### The Exposure System

Every shot fired in the mission adds `+40` to a shared **exposure** meter (0–100+), shown on the HUD as a labeled bar. The exposure meter follows hardcoded timing rules:

- The exposure value holds for `5.0` seconds after the last shot, then decays linearly, reaching exactly `0` at `30.0` seconds after the last shot. Any new shot immediately adds `+40` to the current value and restarts the hold/decay clock.
- The moment exposure reaches `100` or more, the outpost is **alerted**: an alarm klaxon sounds, the HUD shows ALERT, and all three guards switch from patrol to **rush**: each guard runs at `4.0` m/s along a hardcoded rush path — first to a trailhead point at the base of the ridge (guard 1: `(150, 40)`, guard 2: `(150, 5)`, guard 3: `(150, 60)`), then up the ridge trail straight to the firing position.
- If any guard reaches within `10` meters of the firing position, the mission **fails** with a POSITION OVERRUN failure board. Once alerted, guards keep rushing until the mission ends; the alert cannot be cancelled.

The intended rhythm: shoot, then wait for the exposure meter to bleed down before shooting again — three fast shots (exposure 120) raise the alarm and turn the mission into a race.

### Mission Boards and State

On success, freeze into a **MISSION COMPLETE** board: mission time, shots fired, hits, accuracy, peak exposure, and the exposure-alert status (UNDETECTED or ALERTED). On POSITION OVERRUN, freeze into a **MISSION FAILED** board showing shots fired, crates destroyed, and peak exposure. From either board, `R` returns to the exact initial Ready state. Pause/Resume works during the mission exactly as in the drills.

The mission adds to `window.__arena_state`: mission id and mode, mission time, exposure value, seconds since last shot, alert active flag, per-guard mode (patrol/rush), position, and waypoint index, per-crate intact flag, shots fired, hits, and peak exposure. The object stays read-only and must never change gameplay.

All patrol loops, rush paths, timings, and exposure values are hardcoded; every reload plays identically. Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file. Never use `Math.random()` or any other source of randomness anywhere in the game.
