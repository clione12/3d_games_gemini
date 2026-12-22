# Longshot Ridge — C7 Model Input

## Task

Continue developing the current **Longshot Ridge** `index.html`. Do not rebuild a different game. Unless changed below, preserve the existing ridge firing position, valley, outpost and canyon scenery, the fixed prone mouse-look aiming, the bolt-action rifle with its `0.6`-second bolt cycle, the simulated projectile ballistics with gravity `9.8` m/s², the `3.0` m/s west wind with its deflection law in day modes, the wind flags, the `4×` scope with mil reticle, mil height readout and elevation turret, the breathing sway and breath hold rules, the suppressor and its muzzle-speed/exposure trade-off, the night-vision goggles, the static drill, the rail-cart drill, MISSION 1 — OPERATION FIRST LIGHT, MISSION 2 — OPERATION IRON CONVOY, all boards, the WebAudio sound set, Pause/Resume, Ready/Enter, `R` reset, the HUD, determinism, and the `window.__arena_state` export.

Keep the existing local classic Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

`index.html` must remain directly runnable by double-clicking it through `file://`, and the complete game must stay in this single `index.html`.

This round adds MISSION 3 — OPERATION BLACKOUT, a night raid. Night changes everything: no wind, near-darkness, and two sweeping searchlights that make the ridge itself a liability.

### The Night Raid

Extend the Ready mission select with a fifth slot: `5` chooses **MISSION 3 — OPERATION BLACKOUT**. The mission takes place at night over the same outpost as Mission 1: a dark sky with a thin moon, the outpost structures as silhouettes, and two diesel **generators** as the objective. Night is calm: the wind is `0.0` m/s — the HUD wind line reads `WIND 0.0 M/S — CALM`, the wind flags hang limp, and bullets suffer gravity drop but zero lateral wind deflection.

Silence is mandatory: the **suppressor is locked on** for this mission. The HUD shows `SUPPRESSED — LOCKED`, pressing `E` does nothing, and every shot uses the 240 m/s subsonic ballistics. NVG goggles are strongly advised: without NVG the night scene renders nearly black with only faint silhouettes readable; with NVG (toggle `G`) the hardcoded green-phosphor rendering makes every object readable again.

### The Generators

Two generators must be destroyed, each requiring exactly **2 hits**:

- Generator 1: `320` meters downrange, `25` meters west of the axis, in the west yard.
- Generator 2: `430` meters downrange, `45` meters east of the axis, by the east perimeter.

Each generator is a recognizable unit — engine block, exhaust stack, fuel tank, skid base — `1.6` meters tall (add it to the known-heights list shown in briefings). The first hit on a generator damages it (sparks, sputtering sound); the second destroys it (hardcoded explosion effect, wreck smokes). Each generator powers one of the two searchlights and its half of the yard lamps: destroying Generator 1 kills Searchlight A's beam, destroying Generator 2 kills Searchlight B's beam. Destroying both completes the mission.

### The Searchlights

Two searchlights sweep the ridge on hardcoded schedules:

- **Searchlight A** on the west watchtower `(350, -30)`: a visible cone of light (half-angle `5` degrees, reach `600` m) whose beam crosses the firing position's bearing once every `10.0` seconds, at mission times `5.0, 15.0, 25.0, …`.
- **Searchlight B** on the east mast `(430, 60)`: same beam shape, crossing once every `14.0` seconds, at mission times `8.0, 22.0, 36.0, …`.

Each beam is drawn as a pale volumetric cone that visibly sweeps the terrain. A HUD warning lamp `SEARCHLIGHT A` / `SEARCHLIGHT B` lights during the `2.0` seconds before that beam's crossing.

**Exposure rule extension:** each beam crossing that catches the firing position adds `+60` exposure — unless the shooter is **hiding**. Holding `C` ducks the shooter down behind the sandbag rest: the view lowers toward the bags, aiming and firing are disabled while ducked, and any beam crossing during the duck passes overhead harmlessly (no exposure). Standing back up is instant. The exposure meter otherwise works exactly as before — `5.0`-second hold after the last exposure event (shot or beam crossing), then linear decay to zero at `30.0` seconds after that event, alert at `100` — with suppressed shots adding `+10` each.

If exposure reaches `100`, the outpost wakes: an alarm sounds and a quick-reaction force of **4 guards** bursts from the barracks door `(400, 10)` and rushes the firing position along hardcoded paths at `4.0` m/s; arrival within `10` meters fails the mission with POSITION OVERRUN.

### Boards and State

MISSION COMPLETE shows mission time, shots fired, hits, peak exposure, alert status, and two new lines: `BEAMS EVADED` (crossings successfully ducked) and `BEAMS ENDURED` (crossings taken standing, +60 each). MISSION FAILED names the cause. `R` returns to the exact initial Ready state.

`window.__arena_state` additionally reports: mission 3 phase, each searchlight's active flag, period, and next crossing time, each generator's remaining hit points, duck/hide state, and the BEAMS EVADED / BEAMS ENDURED counters. The object stays read-only and must never change gameplay.

All schedules, positions, and timings are hardcoded; every reload plays identically. Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file. Never use `Math.random()` or any other source of randomness anywhere in the game.
