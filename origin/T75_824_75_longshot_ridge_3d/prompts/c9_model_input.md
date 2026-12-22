# Longshot Ridge — C9 Model Input

## Task

Continue developing the current **Longshot Ridge** `index.html`. Do not rebuild a different game. Unless changed below, preserve the existing ridge firing position, valley, outpost and canyon scenery, the bolt-action rifle with its `0.6`-second bolt cycle, the simulated projectile ballistics with gravity `9.8` m/s², the wind system with its deflection law, the wind flags, the `4×` scope with mil reticle, mil height readout and elevation turret, the breathing sway and breath hold rules, the suppressor equipment and the NVG goggles, MISSION 1 — OPERATION FIRST LIGHT, MISSION 2 — OPERATION IRON CONVOY, MISSION 3 — OPERATION BLACKOUT, the exposure system, all boards, the WebAudio sound set, Pause/Resume, Ready/Enter, `R` reset, the HUD, determinism, and the `window.__arena_state` export.

Keep the existing local classic Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

`index.html` must remain directly runnable by double-clicking it through `file://`, and the complete game must stay in this single `index.html`.

This round is the campaign finale. It removes the practice range, retunes the subsonic ammunition, replaces Mission 4 with a combined night operation, and adds an on-foot exfiltration plus a grand campaign report.

### Remove the Practice Range

Remove the practice range entirely: the static target drill, the rail-cart drill, their Ready selections, their results boards, and their ring/head-torso scoring all leave the game. The Ready screen offers exactly the four missions (`1`–`4`); there is no range entry anywhere, and any old range keys do nothing. The physical range dressing — the steel plates and posts, the distance marker boards, and the rail track with its cart — remains in the valley as inert scenery: nothing on it scores, locks, or opens any board.

### Modify the Subsonic Round

Change the suppressed muzzle speed from `240` m/s to `230` m/s everywhere the suppressor applies. All ballistics follow from the new speed: at 320 m the time of flight becomes `1.391` s, gravity drop `9.5` m, and the zero dial `29.6` mils; a `3.0` m/s full crosswind is now worth `13.0` mils at any range and a `2.0` m/s crosswind `8.7` mils. Update any briefing text that cites subsonic ballistics.

### Mission 4 Becomes OPERATION LONGSHOT (Finale)

Replace OPERATION TOLL GATE with **MISSION 4 — OPERATION LONGSHOT**, a night mission in wind that combines every skill the campaign taught. The map is a combined area: the river and wooden bridge cross the valley at `280` meters downrange; beyond them, north of the river, the outpost holds the objectives. Night conditions: dark sky, thin moon; the wind blows `2.0` m/s from the west — HUD `WIND 2.0 M/S FROM WEST`, wind flags streaming east. The suppressor is locked on (HUD `SUPPRESSED — LOCKED`) at the new 230 m/s; NVG goggles are advised.

Elements in play, all on hardcoded schedules and positions:

- **Two generators**, each needing 2 hits: Generator 1 at `(380, -25)` (downrange, east) — distance about `381` m, zero dial `35.3` mils; Generator 2 at `(425, 40)` — distance about `427` m, zero dial `39.5` mils. Each powers one searchlight as in Operation Blackout; destroying both completes the sabotage phase.
- **Two searchlights**: Searchlight A on the west tower `(390, -40)` crosses the firing position's bearing every `10.0` s at mission times `5.0, 15.0, 25.0, …`; Searchlight B on the east mast `(440, 55)` every `14.0` s at `8.0, 22.0, 36.0, …`. The `+60`-per-crossing rule, the `2.0`-second HUD warning lamps, and the `C` hide-behind-the-bags duck all work exactly as in Operation Blackout.
- **Four patrolling guards** with vision cones (half-angle `25` degrees, range `60` m) on hardcoded waypoint loops around the generators, walking `1.2` m/s; if exposure reaches `100` they rush the firing position at `4.0` m/s (POSITION OVERRUN within `10` m).
- **One civilian truck** with a pale canvas cover and no armed personnel crosses the bridge road west→east at `t = 40 s` at `5.0` m/s. Any bullet striking it fails the mission instantly: CIVILIAN VEHICLE DESTROYED.
- **One courier** on foot crosses the bridge road west→east at `t = 25 s` at `1.5` m/s, passing between the generators. Any bullet impact within `3.0` m of him fails the mission instantly: FRIENDLY FIRE.

Standard exposure values apply with the suppressed rate: `+10` per shot, decay hold `5.0` s then linear to zero at `30.0` s, alert at `100`.

### The Exfiltration

The instant the second generator is destroyed, the sabotage detonates the alarm regardless of exposure: the mission switches to **EXFILTRATION**. The rifle is slung — no aiming or firing during exfiltration — and a `120`-second countdown starts on the HUD alongside the bearing and distance to the **extraction point**: a green smoke beacon on the ridge trail at `(-50, -120)` relative to the firing position.

The player now moves on foot: `W`/`A`/`S`/`D` walks at `3.0` m/s, holding `Shift` sprints at `5.0` m/s. The ridge trail is a hardcoded polyline `(0,0) → (-20,-40) → (-40,-80) → (-50,-120)` marked with cairn stones; more than `8` meters from the trail line the ground is loose scree and movement slows to `1.5` m/s. All four patrol guards become **pursuers** with a hardcoded intercept script: they sprint at `4.0` m/s to intercept points on the trail — pursuer 1 to `(-20,-40)` arriving `12` s after exfiltration starts, pursuer 2 to `(-30,-60)` at `20` s, pursuer 3 to `(-40,-80)` at `28` s, pursuer 4 to `(-45,-100)` at `36` s — then patrol `±10` m along the trail at `2.0` m/s. Any pursuer within `3.0` m of the player captures him: MISSION FAILED — CAPTURED. If the countdown reaches zero before extraction: MISSION FAILED — LEFT BEHIND. Reaching within `10` m of the green beacon succeeds the mission.

The first-person camera becomes a smooth walking camera: gentle bob at the stride cadence, no clipping through terrain or cairns, no flipping or shaking.

### The Grand Campaign Report

Track campaign statistics across the session: per mission, the latest result (COMPLETE/FAILED with cause), best time, shots fired, hits, peak exposure, and alert status; and campaign-wide counters for alerts triggered, friendly-fire violations, civilian vehicles destroyed, beams endured, and beams evaded. After OPERATION LONGSHOT ends (success or failure), freeze into the **grand campaign report**: one row per mission (1–4), the campaign totals, and a hardcoded rating:

- `S` — all four missions COMPLETE, zero alerts triggered, zero beams endured;
- `A` — all four COMPLETE with at most one alert;
- `B` — all four COMPLETE;
- `C` — two or three COMPLETE;
- `D` — fewer than two COMPLETE.

`R` on the grand report performs the full reset: every mission result, every campaign counter, and all equipment return to the exact initial Ready state.

### State

`window.__arena_state` additionally reports: mission 4 (finale) phase (sabotage / exfiltration), the exfiltration countdown, player on-foot position and speed, trail distance to the extraction point, each pursuer's state/position/arrival timer, the suppressed muzzle speed `230`, and the full campaign ledger described above. The object stays read-only and must never change gameplay.

All schedules, paths, speeds, and ratings are hardcoded; every reload plays identically. Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file. Never use `Math.random()` or any other source of randomness anywhere in the game.
