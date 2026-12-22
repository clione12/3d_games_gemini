# OVERWATCH VECTOR — C7 Model Input

## Task

Continue developing the existing ./index.html game. Do not rebuild a different game. Unless changed below, preserve the following existing systems: the title card/Enter/`R`/`T`, the scope, commands, intercepts, layers, waves, jamming ghosts, the HVT escort ring, the HUD, WebAudio, determinism, and the `window.__arena_state` export.

Keep the existing local classic Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

`index.html` must remain directly runnable by double-clicking it through `file://`, and the complete game must stay in this single `index.html`.

This round adds the tanker.

### The Tanker

The tanker is a recognizable wide-body with a trailing refuelling boom — fuselage, swept wings with underslung engines, and the boom extending aft and slightly down — never a plain box and never a flat image standing in for a model. While a fighter is plugged in, the boom visibly connects the two airframes and both fly the orbit in formation.

A tanker orbits a fixed point `(50, 50)` on layer 2. A new `TANKER` command sends a selected fighter to it, but only while that fighter's fuel reads below `40`. On arrival within `5` units the fighter plugs in: `+25` fuel per `10` s of station time; at `90` fuel it automatically departs and resumes availability. **The boom serves one fighter at a time**: a second fighter ordered to the tanker while the boom is occupied holds a waiting orbit `5`–`8` units off and plugs in the moment the boom frees, in the order the orders were given. The queue is visible on the scope. Worked anchor: a fighter arriving at `40` fuel needs `20` s of station time to reach `90`, so two fighters back to back occupy the tanker for about `40` s plus transit — with six fighters and a `420`-second campaign the tanker is a contended resource, and deciding who goes and when is the whole problem. While plugged in, the fighter refuses ENGAGE — refueling is an occupation, and choosing who may refill is part of the war. Anchor: a full 420-second campaign burns 168 fuel per fighter — at least one tanker visit per fighter is arithmetic, not preference.

Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file. Never use `Math.random()` or any other source of randomness anywhere in the game.
