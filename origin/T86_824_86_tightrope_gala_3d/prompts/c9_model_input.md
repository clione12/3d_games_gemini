# Tightrope Gala — C9 Model Input

## Task

Continue developing the current **Tightrope Gala** `index.html`. Do not rebuild a different game. Unless changed below, preserve the existing big top scenery, the full wire act (walker, upright pole, physics constants, crosswind zone, birds, hop, judges panel with the deduction table and the style rule), the full trapeze act (rig, tightened pump window, release, catch bar, grab and release rules, near and far mats, three flights, ribbon), the sphere act with its physics model and hype meter, the linear three-act program with its 3-second transitions and act panels, all sounds, the camera rules, Ready/Enter/`R`, determinism, and the `window.__arena_state` export.

Keep the existing local classic Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

`index.html` must remain directly runnable by double-clicking it through `file://`, and the complete game must stay in this single `index.html`.

This round turns the program into a grand finale: a curtain call, a final review formula with a palm rating, denser clown traffic, and a retuned sphere act.

### The Curtain Call

After the sphere act's panel, pressing Enter now plays a fixed **curtain call** staging of about `6` seconds: all three performers — the walker with the balance pole, the flyer, and the roller beside the sphere — line up in the center ring; the spotlight beams sweep in the fixed order left performer, then center, then right; the audience silhouettes rise to their feet; pennants drop once from the roof. The staging is identical on every playthrough and accepts no input. When it ends, the game freezes into the **FINAL REVIEW** panel.

### Final Review and the Palm Rating

The FINAL REVIEW panel replaces the old plain-sum PROGRAM TOTAL and shows, all computed over the whole show: each judge's technical score per act (JUDGE 1/2/3 columns with rows for HIGH WIRE, FLYING TRAPEZE, SPHERE BALANCE), the style award, the crowd hype bonus, the formula components, and the final total

`TOTAL = Σ over judges j of (TECH_j + STYLE_j) + floor(final hype / 20)`,

where `TECH_j` is judge `j`'s technical total across the three acts and `STYLE_j` is the wire act's style award (`+2` when earned, else `0`). The sphere judges no longer add the old hype tier (`+1`/`+2`) — the hype now enters ONLY through the formula's final hype bonus. The panel then shows the show's rating: **GOLDEN PALM** at total `105` or more, **SILVER PALM** at `85` or more, **BRONZE PALM** at `65` or more, otherwise **CURTAIN**. On the FINAL REVIEW panel, Enter restarts the whole show from ACT 1/3 with everything reset, and `R` restores the exact initial Ready state.

### Double Clown Traffic

CHANGE the clown timetable to two interleaved streams during the wire act: stream A clowns enter from the far end at act clock `4` and `12` seconds, stream B clowns enter from the far end at `8` and `16` seconds, all riding toward the start at `2.5` m/s under the same no-collision rules. Each stream A clown's gust pulse is `+18` degrees per second squared for `0.5` seconds; each stream B clown's gust pulse is `−18` degrees per second squared for `0.5` seconds; the within-2.0-meters trigger and once-per-clown rule stay. REMOVE the CLOWN INCOMING banner; instead the HUD shows a compact clown schedule row listing the four entry times and streams. The old single-stream timetable is gone.

### Retuned Sphere Act

CHANGE the sphere act: the sphere wire is now `14` meters long (still 4 equal segments for hype), the sphere starts at `1.6` m/s, accelerates at `0.2` m/s squared, and is capped at `2.4` m/s. The lean model, the multiplier `m(v) = 1 + 0.4 × (v − 1.0)`, the weight-shift control, the fall rules, and the hype rules stay exactly as they are.

### State

`window.__arena_state` additionally reports: the curtain call phase, both clown streams' entries and gust signs, the final formula's components, and the rating. The object stays read-only and must never change gameplay.

All behavior remains hardcoded and identical on every reload; the curtain call, the timetable, and the formula never vary.

Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file. Never use `Math.random()` or any other source of randomness anywhere in the game.
