# Tightrope Gala — C3 Model Input

## Task

Continue developing the current **Tightrope Gala** `index.html`. Do not rebuild a different game. Unless changed below, preserve the existing big top scenery, the walker with its readable body and balance pole, the upright pole mode with its exact halving rule, the balance physics constants, the `±30`-degree fall with net catch and same-spot recovery, the constant `1.5` m/s advance, the three perched birds at 6/11/16 m with their exact pulse magnitudes, durations, and directions, the hop with its airborne freeze and cooldown, the lean meter and HUD, all sounds, the camera and tracking spotlight, Ready/Enter/`R`, determinism, and the `window.__arena_state` export.

Keep the existing local classic Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

`index.html` must remain directly runnable by double-clicking it through `file://`, and the complete game must stay in this single `index.html`.

This round lengthens the wire, adds a periodic crosswind zone, and replaces the bow score with a three-judge panel.

### The Longer Wire

CHANGE the wire length from `20` meters to exactly `30` meters. Everything positioned along the wire keeps its along-wire coordinate: the birds remain at `6`, `11`, and `16` meters, and the far platform simply moves to the new 30-meter end. All other wire act behavior is unchanged.

### The Crosswind Zone

The middle `6` meters of the wire — from `12` to `18` meters along it — now carry a **periodic crosswind**. While the walker's position is inside this zone, the wind adds a lean angular acceleration of exactly `25 × sin(2π × t / 4)` degrees per second squared, where `t` is the act clock in seconds counted from the moment Enter started the act. The period is exactly `4` seconds, the phase is fixed to the act clock (the torque is `0` and rising at `t = 0`), and the amplitude never varies. Outside the zone the wind applies nothing. Mount a small wind sock on a pole beside the zone that visibly streams in the current wind sign and strength, so the zone and its rhythm can be read at a glance and counted in beats.

### The Three Judges

A **judges' table** now sits ringside: three judge figures seated behind a long table facing the wire, each a recognizable seated person (head, torso, arms) — never plain boxes. They score the wire act.

When the walker finishes the wire, each judge awards a score from a hardcoded deduction table starting at `10`:

- minus `3` per net fall during the act;
- minus `1` if the mean absolute lean angle over the act is at least `5` degrees, minus `2` if at least `10` degrees, minus `3` if at least `15` degrees (only the single matching tier applies);
- the score never drops below `1`.

The FINISH panel becomes a **judges panel** showing, as labeled rows: the fall count, the mean absolute lean angle (one decimal place), each judge's score as JUDGE 1 / JUDGE 2 / JUDGE 3, and the ACT SCORE as the sum of the three judges. This judges panel REPLACES the old 100-point bow score entirely; the bow score formula must not be shown anywhere anymore. `R` still restores the exact initial Ready state with everything cleared.

### HUD and State

The HUD additionally shows the current act's fall count and mean absolute lean running value. `window.__arena_state` additionally reports the wind torque currently applied, the along-wire bounds of the wind zone, and the three judge scores once computed. The object stays read-only and must never change gameplay.

All behavior remains hardcoded and identical on every reload.

Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file. Never use `Math.random()` or any other source of randomness anywhere in the game.
