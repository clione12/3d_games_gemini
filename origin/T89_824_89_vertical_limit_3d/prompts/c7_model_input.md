# Vertical Limit — C7 Model Input

## Task

Continue developing the current **Vertical Limit** `index.html`. Do not rebuild a different game. Unless changed below, preserve the existing dawn crag scenery, all three routes with every hold, class behavior, and dynamic-hold sinusoid intact, the modified stamina drains (`0.96`/s two-handed, `1.92`/s one-handed), The Pendulum's overhang band with its `×1.5` one-hand multiplier, strong-hold resting, weak-hold crumble/re-form timers, the fling rule, all checkpoint platforms and the fall-respawn rule, chalk bags, route selection `1`/`2`/`3`, step-off and mantle verbs, TOP OUT settlement and `R` reset, the climbing camera, Ready, HUD, determinism, and the `window.__arena_state` export.

Keep the existing local classic Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

`index.html` must remain directly runnable by double-clicking it through `file://`, and the complete game must stay in this single `index.html`.

This round adds a **crosswind belt** high on the wall: a band of side wind that gusts and calms on a fixed timetable, shoving hung climbers sideways. Winds can be counted, learned, and used.

### The Wind Belt

A horizontal belt of moving air spans the full width of the wall between `y = 10.0` and `y = 14.5`, cutting across all three routes. Mark the belt visually: two bolt anchors flying cloth windsocks at the belt's lower and upper edges, streaking air lines while gusting, and chalk dust drifting sideways inside the belt.

The wind obeys a hardcoded timetable driven by the current route's run clock `t` (seconds since that route started):

- **Cycle**: `4` seconds — the first `2` seconds of every cycle are a **gust**, the last `2` seconds are **calm** (gust when `t mod 4 < 2`).
- **Direction**: cycle `k = floor(t / 4)`; even `k` blows toward `-x` (HUD shows `WIND ◀`), odd `k` blows toward `+x` (HUD shows `WIND ▶`). Direction flips exactly on the 4-second boundary.
- **Force**: during a gust, a horizontal acceleration of `2.0` m/s² pushes the climber's body while the body center is inside the belt and the climber is **hanging** (one-handed, two-handed, or mid-fling). While standing on a platform, the climber braces and the wind has no effect.

Physical effect on the hang: the wind enters the swing as a forcing term — for a one-hand hang `θ''` gains `-(a_wind / 0.7) · cosθ` with `a_wind` signed by direction; a two-hand hang's midpoint is dragged downwind and sways. During a gust the body visibly leans and swings farther; during calm it settles back. Because the timetable is fixed, a climber can count the beats, cross the belt on a calm, or ride a gust to extend a swing.

### HUD and State

The HUD keeps all existing rows and adds a wind readout: current direction arrow and `GUST`/`CALM` state, shown at all times (the wall forecast is part of reading the route). `window.__arena_state` additionally reports `windActive` (boolean), `windDirX` (`-1` or `+1` while gusting, `0` while calm), `windNextChangeIn` (seconds), `inWindBelt` (boolean), and `windForce`. The object stays read-only and must never change gameplay.

All belt bounds, the timetable, and the force remain hardcoded and identical on every reload.

Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file. Never use `Math.random()` or any other source of randomness anywhere in the game.
