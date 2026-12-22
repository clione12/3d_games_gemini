# Vertical Limit — C8 Model Input

## Task

Continue developing the current **Vertical Limit** `index.html`. Do not rebuild a different game. Unless changed below, preserve the existing dawn crag scenery, all three routes with every hold, class behavior, and dynamic-hold sinusoid intact, the stamina drains (`0.96`/s two-handed, `1.92`/s one-handed), The Pendulum's overhang band with its `×1.5` one-hand multiplier, the crosswind belt with its 4-second gust/calm timetable and `2.0` m/s² force, strong-hold resting, weak-hold crumble/re-form timers, the fling rule, all checkpoint platforms and the fall-respawn rule, chalk bags, route selection `1`/`2`/`3`, step-off and mantle verbs, TOP OUT settlement and `R` reset, the climbing camera, Ready, HUD, determinism, and the `window.__arena_state` export.

Keep the existing local classic Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

`index.html` must remain directly runnable by double-clicking it through `file://`, and the complete game must stay in this single `index.html`.

This round grades the three routes with hardcoded difficulty and turns the settlement into a score, then adds a **TRI-LINK** mode that climbs all three back-to-back on one stamina budget.

### Difficulty Ratings and Route Score

Each route carries a hardcoded difficulty multiplier and a hardcoded par time — never randomized:

| Route | Difficulty | Par time |
|---|---|---|
| 1 — The Ramp | `1.0` | `55` s |
| 2 — The Pendulum | `1.6` | `85` s |
| 3 — The Live Wire | `2.2` | `110` s |

When a route is topped, compute its **route score** as

`routeScore = round( difficulty × (parTime / climbTime) × 100 )`

where `climbTime` is the seconds from the moment that route started (Enter) to the top-out, counting all falls and rests — the clock never stops mid-route. Climbing faster than par scores above `difficulty × 100`; slower scores below. Show the route's difficulty, par time, climb time, and route score on the TOP OUT settlement. Also show a letter grade for the route derived from the ratio `climbTime / parTime`: `≤ 1.0` → `GOLD`, `≤ 1.3` → `SILVER`, `≤ 1.7` → `BRONZE`, else `FINISH`.

### TRI-LINK Mode

Add a second way to play from the Ready state: pressing `T` starts **TRI-LINK**, climbing all three routes in the fixed order `1 → 2 → 3` as one continuous attempt.

- On starting, the climber begins Route 1 from its base. When Route 1 tops out, show a `ROUTE 1 TOPPED — NEXT: THE PENDULUM` banner for `2` seconds, then place the climber standing at Route 2's base and begin Route 2. Route 2 top-out does the same into Route 3. Route 3 top-out ends the attempt.
- **Stamina link**: at each transition, stamina gains `+30`, capped at `100`. Stamina therefore carries across routes but is only partially refreshed — Route 3 begins on whatever the first two routes left plus the bonus.
- **Chalk**: the chalk supply resets to `3` bags at the start of each of the three routes.
- Holds, crumble/re-form timers, dynamic-hold sweeps, and wind all run on the **current route's** run clock and reset to initial condition as each route begins. Falls during TRI-LINK respawn on the current route's highest platform below the fall point; the attempt clock keeps running through falls.
- The HUD shows the current leg as `LEG 1/3`, `LEG 2/3`, `LEG 3/3` and the running total time across all legs.

### TRI-LINK Settlement

When Route 3 tops out in TRI-LINK, freeze into a **TRI-LINK RESULTS** board listing, per route as labeled rows: route name, climb time, fall count, and route score; then a total row with the sum of the three route scores and the total elapsed time. `R` on this board restores the exact initial Ready state. The single-route TOP OUT settlement and its `R` behavior are unchanged.

### HUD and State

The HUD keeps all existing rows plus the leg indicator and total TRI-LINK time when in TRI-LINK. `window.__arena_state` additionally reports `mode` ("single" | "trilink"), `leg` (1/2/3), per-route `climbTime`/`falls`/`routeScore` so far, and `triLinkTotalScore`. The object stays read-only and must never change gameplay.

All difficulties, par times, and the `+30` link bonus remain hardcoded and identical on every reload.

Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file. Never use `Math.random()` or any other source of randomness anywhere in the game.
