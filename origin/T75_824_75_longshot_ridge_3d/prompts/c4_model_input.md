# Longshot Ridge — C4 Model Input

## Task

Continue developing the current **Longshot Ridge** `index.html`. Do not rebuild a different game. Unless changed below, preserve the existing ridge firing position, valley and outpost scenery, the fixed prone mouse-look aiming, the bolt-action rifle with its `0.6`-second bolt cycle, the simulated projectile ballistics at `300` m/s with gravity `9.8` m/s², the `4×` scope with its mil reticle, the breathing sway and breath hold rules, the static drill, the rail-cart drill, MISSION 1 — OPERATION FIRST LIGHT with its three crates, three patrol loops, vision cones, exposure system and rush/failure logic, all results and mission boards, the WebAudio sound set, Pause/Resume, Ready/Enter, `R` reset, the HUD, determinism, and the `window.__arena_state` export.

Keep the existing local classic Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

`index.html` must remain directly runnable by double-clicking it through `file://`, and the complete game must stay in this single `index.html`.

This round introduces real exterior ballistics: a crosswind that pushes bullets sideways, mil-based ranging through the scope, and an elevation turret so the shooter can dial solutions instead of guessing.

### The Wind

A steady valley wind now blows from the west at exactly `3.0` m/s toward the east in every mode (both drills and the mission). Add a wind line to the HUD reading `WIND 3.0 M/S FROM WEST`. The wind pushes each bullet laterally while it flies, with a hardcoded deflection law: **lateral deflection in meters = crosswind speed (m/s) × time of flight (seconds)**, applied toward the east for this west wind, where time of flight is distance ÷ muzzle speed. So at 200 m a bullet drifts `3.0 × 0.667 ≈ 2.0` m east, at 400 m `4.0` m east, and at 600 m `6.0` m east. Note this equals a constant angular correction: 3.0 m/s of full crosswind is worth exactly `10.0` mils at any range.

Add **wind flags** that make the wind readable in the world: a flag pole beside each range distance line (200/400/600 m) and two in the outpost. Each flag is a small cloth pennant on a pole that streams horizontally toward the east and ripples in a fixed looping animation — the streaming direction shows wind direction and the fully-extended cloth shows the strength. Flags must read as cloth on poles, never flat images.

### Mil Ranging Through the Scope

Ranging is now a player skill. While scoped, when the crosshair rests on a known target object (range target, guard, or supply crate), the scope HUD shows a **mil height readout**: the angular height of that object in mils, computed from its hardcoded real height and its true distance, shown to one decimal (e.g., a `1.7` m target at 400 m reads `4.3`). The readout never shows distance — the player computes range with the standard mil formula: **range (m) = real height (m) × 1000 ÷ mils**. The Ready screen and each mission briefing list the known real heights: steel range target `1.7` m, soldier `1.7` m, supply crate `1.2` m.

### The Elevation Turret

Add an **elevation turret** to the rifle: `Page Up` / `Page Down` (also `[` / `]`) dial elevation in exact `0.5`-mil clicks between `0` and `40` mils; `Home` resets to `0`. Dialing physically raises the barrel: the rifle model visibly elevates relative to the view while the crosshair stays centered, so a bullet now impacts above the crosshair's line by exactly the dialed angle — at range `d` meters, the impact shifts up by `dialed mils × d ÷ 1000` meters before drop is applied. The HUD shows `ELEV XX.X MIL`. With the correct dial for a target's distance, aiming dead center puts the bullet on center: at 400 m the drop of 8.7 m is `21.8` mils and the nearest click `22.0` zeroes it (residual 0.08 m); at 600 m the drop of 19.6 m is `32.7` mils, nearest click `32.5` (residual 0.10 m). Wind is NOT dialed — the shooter holds off using the reticle's horizontal marks.

Extend the reticle to support this: horizontal wind marks now span `±12` mils (1-mil spacing, labeled every 5), vertical stadia marks span `5` mils below the crosshair (0.5-mil spacing) for fine correction around the dialed solution.

### Integration and State

Both drills and the mission use the same wind, ranging readout, and turret. The static drill's 10/8/5/2 rings, the rail drill's lead requirement, and the mission's exposure rules all stay unchanged — but hitting anything at range now requires dialing elevation for distance, holding off 10 mils into the wind, and (in the mission) ranging the crates first. Update `window.__arena_state` to additionally report: wind vector, dialed elevation in mils, the mil height readout value and which object it measures, and for the last shot the time of flight and the lateral wind deflection in meters. The object stays read-only and must never change gameplay.

All wind, sizing, and turret values are hardcoded; every reload behaves identically. Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file. Never use `Math.random()` or any other source of randomness anywhere in the game.
