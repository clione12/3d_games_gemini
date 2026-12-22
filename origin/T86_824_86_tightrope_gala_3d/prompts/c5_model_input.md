# Tightrope Gala — C5 Model Input

## Task

Continue developing the current **Tightrope Gala** `index.html`. Do not rebuild a different game. Unless changed below, preserve the existing big top scenery, the walker and the full wire act (upright pole, physics constants, crosswind zone, birds, hop, three-judge panel), the flyer and the trapeze rig with its pendulum swing, the three-flight structure with resets, the mat/net judging, all sounds, the camera rules, Ready/Enter/`R`, determinism, and the `window.__arena_state` export.

Keep the existing local classic Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

`index.html` must remain directly runnable by double-clicking it through `file://`, and the complete game must stay in this single `index.html`.

This round adds a swinging catch bar for a two-stage flight, tightens the pump timing, and introduces an act select screen.

### The Swinging Catch Bar

A **catch bar** now hangs between the trapeze rig and the catch platform: a horizontal bar on a single cable, its pivot `8` meters above the ring floor at a horizontal distance of `3.5` meters from the swing pivot axis (toward the catch platform), the cable exactly `4` meters long. The bar swings forever with a hardcoded harmonic motion: bar angle `φ = 40 × sin(2π × t / 2.4)` degrees, where `t` is the trapeze act's own clock counted from the moment the act starts. The period is exactly `2.4` seconds and never drifts. The bar is a visible, readable object and never collides with the flyer.

### Grabbing and Releasing the Bar

During any flight, pressing `J` attempts a grab. The grab succeeds only if, at the press, the flyer's horizontal distance from the bar's pivot axis is at most `1.0` meter AND the bar's angle `|φ|` is at most `20` degrees; otherwise the press does nothing and the flight continues. On success the flyer snaps onto the bar end (fixed staging) and rides the bar's motion exactly. While hanging on the bar, pressing `Space` releases: the flyer inherits exactly the bar end's current tangential velocity and continues as a free projectile under the same flight rules.

### The Far Platform

A second, **far platform** now stands beyond the first: its landing mat occupies the horizontal band from `10` to `14` meters from the swing pivot axis, same landing height, visually distinct from the near mat. Landing results are now: band 5–9 m = **NEAR MAT** worth `+3` per judge; band 10–14 m = **FAR MAT** worth `+4` per judge; anywhere else = **NET MISS** worth `+0`. The trapeze panel lists each flight's result with its award.

### Tighter Pumping

CHANGE the pump window: a pump now counts only if the swing angle is within `6` degrees of vertical and moving forward. All other pump rules stay exactly as they are (amplitude `+8`, cap `80`, cooldown `0.5` s).

### The Act Select Screen

Enter from Ready now opens an **act select screen** instead of starting the wire act directly: a frozen screen listing the two acts, `1 — HIGH WIRE` and `2 — FLYING TRAPEZE`; pressing `1` or `2` starts that act on its own. When an act's panel is shown, pressing Enter returns to the act select screen; `R` on any panel or on the select screen restores the exact initial Ready state with everything cleared. The previous automatic wire-then-trapeze chaining is removed.

### HUD and State

The swing phase meter keeps showing angle and amplitude. `window.__arena_state` additionally reports: the selected act, the bar angle and angular velocity each frame, whether a grab attempt succeeded, whether the flyer is riding the bar, and the far/near/net result of each flight. The object stays read-only and must never change gameplay.

All behavior remains hardcoded and identical on every reload; the bar's phase is fixed to the act clock.

Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file. Never use `Math.random()` or any other source of randomness anywhere in the game.
