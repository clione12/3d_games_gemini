# Tightrope Gala — C8 Model Input

## Task

Continue developing the current **Tightrope Gala** `index.html`. Do not rebuild a different game. Unless changed below, preserve the existing big top scenery, the full wire act (walker, upright pole, physics constants, crosswind zone, birds, hop, three-judge panel with the deduction table), the full trapeze act (rig, tightened pump window, release, catch bar, grab and release rules, near and far mats, three flights), the sphere act with its physics model, hype meter, and hype-bonus judging, the clown timetable with the CLOWN INCOMING banner and gust pulses, the aerial ribbon, all sounds, the camera rules, Ready/Enter/`R`, determinism, and the `window.__arena_state` export.

Keep the existing local classic Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

`index.html` must remain directly runnable by double-clicking it through `file://`, and the complete game must stay in this single `index.html`.

This round restructures the whole show into one linear three-act program and introduces style points.

### Remove the Select Screen

REMOVE the act select screen entirely, including the PROGRAM entry. No act can be chosen or played on its own anymore. From the Ready screen, Enter now starts the **full program** directly: **HIGH WIRE**, then **FLYING TRAPEZE**, then **SPHERE BALANCE**, always in this order. Between consecutive acts there is a fixed `3`-second transition banner reading **NEXT ACT** with controls frozen. The HUD shows the current act as `ACT 1/3`, `ACT 2/3`, `ACT 3/3`.

Each act still ends with its own judges panel; pressing Enter on an act panel continues to the next act (via the transition), and after the sphere act's panel a **PROGRAM TOTAL** panel shows all three acts' judge totals and the total score as the plain sum of the three acts' judge scores. On the total panel, Enter restarts the whole program from ACT 1/3 with everything reset, and `R` restores the exact initial Ready state. `R` on any act panel also restores the initial Ready state.

### Style Points

The judges now also award **style**. In the wire act only: if the walker performs at least `3` hops during the act AND finishes the act with zero net falls, EACH judge adds `+2` style points to that act's score. Hops are the existing `Space` hops; the HUD shows the running hop count during the wire act. A hop count of 3 with even one fall awards no style, and fewer than 3 hops awards none. The wire panel shows a STYLE row, and the style points are included in the act's judge totals used by the PROGRAM TOTAL.

### Faster Sphere

CHANGE the sphere act's speed cap from `1.6` m/s to `2.0` m/s. The starting speed (`1.0` m/s), the acceleration (`0.1` m/s squared), the speed–stability multiplier `m(v) = 1 + 0.4 × (v − 1.0)`, and everything else about the sphere act stay exactly as they are.

### State

`window.__arena_state` additionally reports: the program act number, the wire act's hop count, the style award per judge, and the running program total. The object stays read-only and must never change gameplay.

All behavior remains hardcoded and identical on every reload.

Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file. Never use `Math.random()` or any other source of randomness anywhere in the game.
