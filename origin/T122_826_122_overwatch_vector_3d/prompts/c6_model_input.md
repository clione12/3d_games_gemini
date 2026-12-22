# OVERWATCH VECTOR — C6 Model Input

## Task

Continue developing the existing ./index.html game. Do not rebuild a different game. Unless changed below, preserve the following existing systems: the title card/Enter/`R`/`T`, the scope, commands, intercepts, layers, waves and ledgers, jamming ghosts, the HUD, WebAudio, determinism, and the `window.__arena_state` export.

Keep the existing local classic Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

`index.html` must remain directly runnable by double-clicking it through `file://`, and the complete game must stay in this single `index.html`.

This round adds the high-value transport and its escort ring.

### The Ring

The transport is a recognizable four-engine heavy — a deep fuselage, a high wing carrying four engine nacelles, and a tall tailfin — never a plain box and never a flat image standing in for a model; its propellers or fans spin, and its navigation lights pulse on a fixed cycle. Its escort ring renders as a translucent disc on its own layer, sized exactly to the `20`-unit doctrine radius so the visible ring is the rule.

A friendly transport (HVT) enters from the west at `t = 150` and crosses the box straight and level on layer 2 at `3` units/s. It carries `3` hull points. A ring of `20` units around it renders with a live count of friendly fighters inside. The doctrine is fixed: with fewer than `2` fighters inside the ring, any enemy lingering `20` units from the HVT for `5` seconds strikes it once (−1 HP); with `2` or more inside, the escort presence deters the attack entirely. HVT at 0 HP is a mission-fail line. Seeing the transport safely out the east side logs a survival credit.

Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file. Never use `Math.random()` or any other source of randomness anywhere in the game.
