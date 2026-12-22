# OVERWATCH VECTOR — C2 Model Input

## Task

Continue developing the existing ./index.html game. Do not rebuild a different game. Unless changed below, preserve the following existing systems: the title card/Enter/`R`/`T`, the radar scope and side window, the command set (VECTOR/ALT/HOLD/ENGAGE), the drone target, the HUD strips, WebAudio, determinism, and the `window.__arena_state` export.

Keep the existing local classic Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

`index.html` must remain directly runnable by double-clicking it through `file://`, and the complete game must stay in this single `index.html`.

This round adds intercept geometry with deterministic hits.

### Lead or Miss

At the moment of firing, the game solves the true lead point and measures your fighter's heading error against it: within `5°` the missile **always** hits (a chase and a kill flash); beyond `5°` it **always** misses (ammunition spent, a MISS banner). No probability anywhere.

After an ENGAGE, a correct-lead-point circle marks the solved intercept point on the scope, and a tutorial card shows the worked anchor: target at `(0, 0)` flying `+x` at `8` u/s, your fighter at `(0, 10)` doing `10` u/s — solve `10t = √(64t² + 100)` → `t = 5/3`, lead point `(13.3, 0)`. A practice task offers three drones in three geometries — head-on, beam, and tail-chase — to kill once each.

Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file. Never use `Math.random()` or any other source of randomness anywhere in the game.
