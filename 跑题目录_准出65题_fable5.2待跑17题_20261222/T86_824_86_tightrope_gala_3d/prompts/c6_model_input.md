# Tightrope Gala — C6 Model Input

## Task

Continue developing the current **Tightrope Gala** `index.html`. Do not rebuild a different game. Unless changed below, preserve the existing big top scenery, the full wire act (walker, upright pole, physics constants, crosswind zone, birds, hop, three-judge panel), the full trapeze act (rig, pump with its tightened window, release, catch bar with its exact harmonic motion, grab and release rules, near and far mats with their awards, three flights, panel), the act select screen, all sounds, the camera rules, Ready/Enter/`R`, determinism, and the `window.__arena_state` export.

Keep the existing local classic Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

`index.html` must remain directly runnable by double-clicking it through `file://`, and the complete game must stay in this single `index.html`.

This round adds a third act: the rolling sphere balance, with its own physics model and a crowd hype meter.

### The Act Select Screen Gains the Sphere

Add a third entry to the act select screen: `3 — SPHERE BALANCE`.

### The Sphere Act

The **roller** is a third performer with a recognizable head, torso, outstretched arms, and legs — never a plain box — standing on top of a large solid sphere of radius `0.5` meters. The sphere rolls along its own taut steel wire: `20` meters long, `8` meters above the ring floor, with a safety net beneath, same visual language as the tightrope. The roller's balance is a lean angle `θ` exactly like the walker's, with the same `±30`-degree fall into the net and the same 1.5-second same-spot recovery and fall counter, but the dynamics are a DIFFERENT hardcoded model:

- **Gravity torque**: `+40 × sin(θ) × m(v)` degrees per second squared, where `v` is the sphere's current forward speed in m/s and `m(v) = 1 + 0.4 × (v − 1.0)` is a hardcoded speed–stability multiplier: the faster the sphere rolls, the stronger the topple.
- **Weight-shift control**: the same keys work, but the roller has no pole — holding `A` adds angular acceleration `−30`, holding `D` adds `+30`.
- **Damping**: `−0.5 × ω`.

The sphere starts at `1.0` m/s, accelerates forward at a fixed `0.1` m/s squared, and is capped at `1.6` m/s. Reaching the far platform completes the act with the same bow staging. `W` does nothing in this act (there is no pole) and `Space` does nothing (there is no hop).

### The Crowd Hype Meter

The audience reacts to clean rolling. The 20-meter sphere wire is divided into `4` consecutive segments of `5` meters. At each segment boundary the roller crosses, if no fall occurred inside that segment, the **hype meter** gains `+25`; a segment containing a fall awards nothing. The hype meter runs `0` to `100` and is shown as a labeled bar in the HUD during the sphere act.

Hype feeds the judges. The three judges score the sphere act with the same deduction table as the wire act (start `10`, minus `3` per fall, mean-lean tiers 5/10/15 degrees for −1/−2/−3, floor `1`) and then EACH judge adds a hype bonus: `+1` if the final hype is at least `50`, `+2` if the final hype is exactly `100`, otherwise `+0`. The sphere panel shows falls, mean absolute lean, final hype, the three judge scores, and the ACT SCORE as their sum.

### Sound, Camera, State

Add synthesized WebAudio sounds only: a rolling rumble that rises in pitch with the sphere's speed, and a rising crowd murmur as hype crosses 25/50/75/100. The camera follows the roller the same way it follows the walker.

`window.__arena_state` additionally reports: the sphere act's speed, the multiplier `m(v)`, the roller's lean terms, the hype value, and the per-segment clean flags. The object stays read-only and must never change gameplay.

All behavior remains hardcoded and identical on every reload.

Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file. Never use `Math.random()` or any other source of randomness anywhere in the game.
