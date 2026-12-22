# Longshot Ridge — C8 Model Input

## Task

Continue developing the current **Longshot Ridge** `index.html`. Do not rebuild a different game. Unless changed below, preserve the existing ridge firing position, valley, outpost and canyon scenery, the fixed prone mouse-look aiming, the bolt-action rifle with its `0.6`-second bolt cycle, the simulated projectile ballistics with gravity `9.8` m/s², the `3.0` m/s west wind with its deflection law in day modes, the wind flags, the `4×` scope with mil reticle, mil height readout and elevation turret, the breathing sway and breath hold rules, the suppressor toggle and the NVG goggles, the static drill, the rail-cart drill, MISSION 1 — OPERATION FIRST LIGHT, MISSION 2 — OPERATION IRON CONVOY, MISSION 3 — OPERATION BLACKOUT with its searchlights, generators and hiding rule, all boards, the WebAudio sound set, Pause/Resume, Ready/Enter, `R` reset, the HUD, determinism, and the `window.__arena_state` export.

Keep the existing local classic Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

`index.html` must remain directly runnable by double-clicking it through `file://`, and the complete game must stay in this single `index.html`.

This round adds MISSION 4 — OPERATION TOLL GATE, a daylight discrimination mission where what you refuse to shoot matters as much as what you destroy.

### The Bridge and the Watchtower

A river now runs north–south along the valley floor below the ridge, crossed at `350` meters downrange by a wooden road bridge with railings; the east–west road from Mission 2's canyon continues over this bridge. Just past the bridge's east end stands the objective: a **watchtower** at `(350, 40)` (downrange, east) — a recognizable wooden tower `6.0` meters tall with four legs, a platform gallery, and a ladder (add `6.0` m to the known-heights briefing list). The watchtower requires exactly **2 hits** to destroy: the first hit damages it (splinters, leaning rail), the second brings it down in a hardcoded collapse effect. Destroying the watchtower completes the mission.

### Traffic Timetable

Three movements cross the bridge road on hardcoded timetables:

- **Armed truck**: a military cargo truck in olive drab with two armed escorts visible in the cargo bed enters from the west at `t = 10 s` and drives east at `6.0` m/s.
- **Courier**: a single soldier on foot, carrying a satchel, enters from the west at `t = 20 s` and walks east along the road at `1.5` m/s, crossing the bridge span (lateral `-15` to `+15`) and continuing past the watchtower to the east exit.
- **Civilian truck**: a civilian cargo truck with a pale canvas cover, civilian cab colors, and no armed personnel enters from the west at `t = 55 s` and drives east at `5.0` m/s.

The two trucks must be visually unmistakable: the armed truck is olive drab with uniformed armed figures in its bed; the civilian truck is pale-canvased with no personnel aboard. All three keep moving throughout; none is an objective.

### Discrimination Rules (Hardcoded)

- **Negative target**: any bullet striking the civilian truck destroys it and fails the mission instantly: `MISSION FAILED — CIVILIAN VEHICLE DESTROYED`. The armed truck may be ignored (it is not an objective; shooting it scores nothing and wastes ammunition).
- **Friendly-fire constraint**: the courier is protected for his entire route. Any bullet whose impact point comes within `3.0` meters of the courier fails the mission instantly: `MISSION FAILED — FRIENDLY FIRE`. The game tracks the closest approach of every impact to the courier and reports it on the end board.

The intended solution is restraint: time your two watchtower shots for moments when the courier is far from the tower and the civilian truck is nowhere near your fall of shot.

### Exposure

Daylight exposure rules apply exactly as in Missions 1–2: `+40` per unsuppressed shot, `+10` suppressed, the 5-second hold and 30-second linear decay, alert at `100`. If alerted, a quick-reaction force of 4 guards rushes from a bunker at `(380, 60)` along hardcoded paths at `4.0` m/s; arrival within `10` meters of the firing position fails the mission with POSITION OVERRUN.

### Boards and State

MISSION COMPLETE shows mission time, shots fired, hits, peak exposure, alert status, the courier's closest approach in meters, and `CIVILIAN TRUCK INTACT`. Failure boards name the cause. `R` returns to the exact initial Ready state.

`window.__arena_state` additionally reports: mission 4 phase, each vehicle's position/speed/destroyed state and type, the courier's position and the running closest-approach distance, and the watchtower's remaining hit points. The object stays read-only and must never change gameplay.

All timetables, speeds, positions, and timings are hardcoded; every reload plays identically. Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file. Never use `Math.random()` or any other source of randomness anywhere in the game.
