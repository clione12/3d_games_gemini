# Longshot Ridge — C5 Model Input

## Task

Continue developing the current **Longshot Ridge** `index.html`. Do not rebuild a different game. Unless changed below, preserve the existing ridge firing position, valley and outpost scenery, the fixed prone mouse-look aiming, the bolt-action rifle with its `0.6`-second bolt cycle, the simulated projectile ballistics at `300` m/s with gravity `9.8` m/s², the `3.0` m/s west wind with its deflection law, the wind flags, the `4×` scope with its mil reticle and mil height readout, the elevation turret with its 0.5-mil clicks, the breathing sway and breath hold rules, the static drill, the rail-cart drill, MISSION 1 — OPERATION FIRST LIGHT with its crates, patrols, vision cones, exposure system and rush logic, all boards, the WebAudio sound set, Pause/Resume, Ready/Enter, `R` reset, the HUD, determinism, and the `window.__arena_state` export.

Keep the existing local classic Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

`index.html` must remain directly runnable by double-clicking it through `file://`, and the complete game must stay in this single `index.html`.

This round adds the second infiltration mission: a convoy ambush in the canyon, where target priority and timing decide everything.

### Mission Select and Operation Iron Convoy

Extend the Ready mission select: `4` now chooses **MISSION 2 — OPERATION IRON CONVOY**. The firing position is the same ridge; the action moves to a canyon road that crosses the valley east–west at `450` meters downrange, cut between two rock walls, entering from the west and exiting east. Dress the canyon with rock faces, scree, and sparse pines; the exact dressing is up to you.

A convoy of **three military cargo trucks** drives east along the road on a hardcoded timetable: truck 1 (the lead) enters the west mouth at mission time `t = 20 s`, truck 2 at `t = 28 s`, truck 3 at `t = 36 s`, all at exactly `5.0` m/s, spaced 40 meters apart. Each truck is a recognizable six-wheeled cargo truck — cab, hood, canvas-covered cargo bed, wheels that rotate at the correct rate for their speed — never a plain box. A single bullet striking any part of a truck destroys it in a hardcoded explosion effect (the wreck remains as smoking debris off the road). The mission objective: **destroy all three trucks**.

### Lead-First Rule

The ambush doctrine is hardcoded:

- If the **lead truck** (the frontmost surviving truck of the convoy) is hit first, the convoy **halts**: trucks 2 and 3 brake to a stop within `1` second at their current positions and remain stationary targets.
- If truck 2 or truck 3 is hit before the lead truck is destroyed, the convoy **breaks away**: all surviving trucks instantly accelerate to `12.0` m/s and race for the east mouth. A hardcoded `30`-second intercept countdown starts on the HUD. If the lead truck is not destroyed before the countdown expires, the mission **fails**: CONVOY ESCAPED. Destroying the lead truck in time cancels the countdown and halts the surviving trucks, and the mission continues.
- Any truck that reaches the east mouth at `380` meters east of the range axis while intact also ends the mission in CONVOY ESCAPED failure.

### Escort Guards

Trucks 2 and 3 each carry **two escort guards** (four total, riding in the cargo beds). While the convoy moves they stay mounted. The moment the convoy halts, all four escorts dismount and run at `3.0` m/s to hardcoded cover positions — four boulders beside the road at `(440, 20)`, `(445, -18)`, `(455, 25)`, `(460, -25)` (downrange, east) — take cover, and begin **return fire**: every `4.0` seconds each guard fires a volley toward the ridge; volleys kick hardcoded dirt puffs around the firing position and each volley adds `+2` exposure (spotters radio your muzzle flashes). Escort fire follows these fixed timings exactly; escorts never damage the player directly.

The exposure system applies to this mission exactly as in Mission 1, including the alert threshold: if exposure reaches `100`, the four escorts switch to **rush**, sprinting at `4.0` m/s straight for the firing position; if any escort reaches within `10` meters of the firing position, the mission fails: POSITION OVERRUN. Escorts rush from wherever they are when the alert triggers.

### Boards and State

On destroying all three trucks, freeze into the MISSION COMPLETE board: mission time, shots fired, hits, accuracy, peak exposure, alert status (UNDETECTED / ALERTED), and whether the convoy ever broke away (CLEAN AMBUSH / BREAKAWAY RECOVERED). On failure, the MISSION FAILED board names the cause (CONVOY ESCAPED or POSITION OVERRUN) with shots fired, trucks destroyed, and peak exposure. `R` from any board returns to the exact initial Ready state. Pause/Resume works as before.

`window.__arena_state` additionally reports: the mission 2 phase, each truck's position, speed, and destroyed flag, the convoy state (approaching / moving / halted / breaking away), the intercept countdown remaining, and each escort's state (mounted / dismounting / in cover / volleying / rushing) and volley timer. The object stays read-only and must never change gameplay.

All timetables, speeds, positions, and timings are hardcoded; every reload plays identically. Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file. Never use `Math.random()` or any other source of randomness anywhere in the game.
