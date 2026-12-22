# Vertical Limit — C11 Model Input

## Task

Continue developing the current **Vertical Limit** `index.html`. Do not rebuild a different game. Unless changed below, preserve everything: the dawn crag and night lighting, all three routes with every hold, class behavior, the `2`-second weak-hold crumble, the `1.92`-second dynamic-hold sweeps, the stamina drains (`0.96`/s two-handed, `1.92`/s one-handed), The Pendulum's overhang band, the crosswind belt, strong-hold resting, the fling rule, all checkpoint platforms and the fall-respawn rule, route selection, difficulty ratings and route scores, TRI-LINK mode with its `+30` stamina link, the headlamp and battery system, step-off and mantle verbs, the TOP OUT and TRI-LINK RESULTS boards and `R` reset, the climbing camera, Ready, HUD, determinism, and the `window.__arena_state` export.

Keep the existing local classic Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

`index.html` must remain directly runnable by double-clicking it through `file://`, and the complete game must stay in this single `index.html`.

This is the final round. It removes chalk bags, then adds the definitive endgame — the **VERTICAL LIMIT** run — where all three routes are climbed back-to-back at night, in full wind, on grip and stamina alone, ending in a full summit ledger with a hardcoded rating.

### Remove — Chalk Bags

Remove the chalk bag system entirely. The `3`-bag supply, the `C` key, the `5`-second halved-drain effect, the HUD bag icons, and the chalk countdown all go away. Stamina drains now run at their full hardcoded rates at all times with no chalk mitigation. Nothing else changes because of this removal: drains themselves are not re-tuned, and every other system keeps working. The climb is now pure grip and stamina management.

### The VERTICAL LIMIT Run

Add a final mode started by pressing `V` at the Ready state (the Ready screen lists it). It climbs all three routes in the fixed order `1 → 2 → 3`, exactly like TRI-LINK, but with three hardcoded stacked conditions:

1. **Modify — Full wind.** Replace the crosswind behavior for this run only: the wind applies at **every height** of the wall (not just the `10.0–14.5` m belt), the gust is **always active** (there is no calm phase — every moment of every 4-second cycle counts as gust), and the force increases to `3.0` m/s². Direction still alternates each 4-second cycle by parity of `floor(t/4)` on the current route's run clock (even → `-x`, odd → `+x`). Outside the VERTICAL LIMIT run, the original belt behavior (calm phases, `2.0` m/s², height band) is unchanged.
2. **Night is forced.** The run takes place at night regardless of the day/night toggle; the headlamp, battery of `60` s per route, and `L` lamp toggle all function as usual. The day/night toggle has no effect on this run.
3. **No chalk.** With chalk removed, the run is climbed on raw stamina. The TRI-LINK `+30` stamina link at each route transition still applies, capped at `100`.

Falls respawn on the current route's highest platform below the fall point; the clock keeps running; holds, crumble timers, dynamic sweeps, and wind all run on the current route's run clock and reset as each route begins.

### The Summit Ledger

When Route 3 tops out in the VERTICAL LIMIT run, freeze into a full-screen **VERTICAL LIMIT SUMMIT LEDGER** showing, as labeled rows:

- One row per route (The Ramp / The Pendulum / The Live Wire): climb time, fall count, and route score.
- A totals row: total climb time (sum of the three), total falls, and total score (sum of the three route scores).
- A `CHALK LEFT` row reading `0` (chalk was removed — this row confirms it).
- A **rating** row assigned by these hardcoded thresholds on total time `TT` and total falls `F`, checked in order:
  - `TT ≤ 250` and `F ≤ 3` → `S · ALPINE STYLE`
  - `TT ≤ 325` and `F ≤ 6` → `A · STRONG PARTY`
  - `TT ≤ 410` → `B · GUIDED ASCENT`
  - otherwise → `C · SURVIVOR`

Pressing `R` on the ledger restores the exact initial Ready state and clears all run statistics.

### HUD and State

The HUD keeps all existing rows except the removed chalk icons; during the VERTICAL LIMIT run it shows `VERTICAL LIMIT` and the current leg. `window.__arena_state` additionally reports `isFinalRun` (boolean), `chalkRemaining` (always `0` now), and the final-run per-route times/falls/scores plus the rating once finished. The object stays read-only and must never change gameplay.

All stacked conditions, the rating thresholds, and the ledger layout remain hardcoded and identical on every reload; the full run must be fully deterministic.

Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file. Never use `Math.random()` or any other source of randomness anywhere in the game.
