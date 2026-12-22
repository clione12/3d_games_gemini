# OVERWATCH VECTOR — C9 Model Input

## Task

Continue developing the existing ./index.html game. Do not rebuild a different game. Unless changed below, preserve the following existing systems: the title card/Enter/`R`/`T`/`G`, the scope, commands, deterministic intercepts, layers, waves, jamming ghosts, the HVT ring, the tanker, WebAudio, determinism, and the `window.__arena_state` export.

Keep the existing local classic Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

`index.html` must remain directly runnable by double-clicking it through `file://`, and the complete game must stay in this single `index.html`.

This round retunes three constants and removes the lead-point circle.

### Tuning (modify)

- Drone speed rises from `8` to **`8.8`** units/s — every lead solution shifts (the tutorial anchor now solves `10t = √(77.44t² + 100)` → `t ≈ 2.10` s, lead point `(18.5, 0)`; the old geometry now misses).
- Jamming windows lengthen from `60` to **`75`** seconds.
- Cruise fuel burn rises from `4` to **`4.4`** per `10` s — a 420-second campaign burns `184.8`, tightening the tanker arithmetic.

### Remove the Lead-Point Circle (remove)

REMOVE the correct-lead-point circle entirely, zero residue — after an ENGAGE, nothing marks the solved point; the geometry lives in your head or nowhere. No toggle or key may bring the circle back.

Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file. Never use `Math.random()` or any other source of randomness anywhere in the game.
