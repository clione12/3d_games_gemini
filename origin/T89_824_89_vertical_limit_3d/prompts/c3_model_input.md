# Vertical Limit — C3 Model Input

## Task

Continue developing the current **Vertical Limit** `index.html`. Do not rebuild a different game. Unless changed below, preserve the existing dawn crag scenery, the hardcoded "The Ramp" hold table with its STRONG/NORMAL/WEAK strength classes, resting on strong holds at `+4`/s, weak holds crumbling `3` s after first touch and re-forming `20` s later, the base and summit ledges, the climber figure and its animations, the `F`/`J` hand toggles with `0.8` m reach, the pendulum swing physics, `S` step-off and `Space` mantle, the stamina drains (`0.8`/s two-handed, `1.6`/s one-handed), TOP OUT settlement and `R` reset, the climbing camera rules, Ready, HUD, determinism, and the `window.__arena_state` export.

Keep the existing local classic Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

`index.html` must remain directly runnable by double-clicking it through `file://`, and the complete game must stay in this single `index.html`.

This round bolts two **checkpoint platforms** into the middle of The Ramp so falls no longer cost the whole wall, and puts a supply of **chalk bags** on the climber's harness for short bursts of easier gripping.

### Checkpoint Platforms

Add exactly two hardcoded checkpoint platforms to The Ramp, both flat standable ledges bolted to the wall face, spanning `x ∈ [-1.2, 1.2]` and protruding `0.8` m from the rock:

- **Checkpoint A** at surface height `y = 6.0`.
- **Checkpoint B** at surface height `y = 10.6`.

They behave like the base ledge for standing: no stamina drain while standing, hands free, holds can be grabbed from them, and the climber can mantle onto them with `Space` from a hang (the mantle rule — a held hold within `1.0` m below the platform surface — already lets hold 8 mantle onto Checkpoint A and holds 15/16 mantle onto Checkpoint B). Render them as bolted steel-and-wood portaledge shelves with a small red pennant flag each, clearly distinct from natural rock.

Replace the fall respawn rule: on a fall, the climber now respawns standing on the **highest platform at or below the body height at the moment of the fall**, considering the base ledge, Checkpoint A, and Checkpoint B. Falling from `y = 8` respawns on Checkpoint A; falling from `y = 3` respawns on the base ledge; falling from `y = 12` respawns on Checkpoint B. On respawn stamina still resets to `100` and the fall counter still increments.

### Chalk Bags

The climber starts every attempt with exactly `3` chalk bags, shown on the HUD as three small bag icons. Pressing `C` uses one bag: for the next `5` seconds all grip stamina drains are halved (two-handed `0.4`/s, one-handed `0.8`/s while active). The strong-hold rest rate of `+4`/s is not affected by chalk. While active, the HUD shows a `CHALK ACTIVE` countdown, the climber's hands visibly puff chalk, and `window.__arena_state` reports the remaining chalk time. When `0` bags remain, pressing `C` does nothing.

Chalk bags are an attempt resource: the count persists through falls within the same attempt and is restored to `3` only by `R` resetting to the initial Ready state.

### HUD and State

The HUD keeps all existing rows and adds the chalk bag icons plus the active-chalk countdown. `window.__arena_state` additionally reports `checkpointRespawn` (which platform id a fall would currently respawn on), `chalkRemaining`, and `chalkTimeLeft`. The object stays read-only and must never change gameplay.

All platform positions, timings, and counts remain hardcoded and identical on every reload.

Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file. Never use `Math.random()` or any other source of randomness anywhere in the game.
