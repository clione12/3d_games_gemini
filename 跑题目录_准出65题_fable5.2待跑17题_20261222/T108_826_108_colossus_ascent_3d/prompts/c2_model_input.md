# COLOSSUS ASCENT — C2 Model Input

## Task

Continue developing the existing ./index.html game. Do not rebuild a different game. Unless changed below, preserve the following existing systems: the title card/Enter/`R`, the valley, the wanderer with cape animation, the climbing system (grab/climb/stamina/charged stab/sigils), the two-mode camera, the HUD, WebAudio, determinism, and the `window.__arena_state` export.

Keep the existing local classic Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

`index.html` must remain directly runnable by double-clicking it through `file://`, and the complete game must stay in this single `index.html`.

This round brings the colossus to life.

### The Walker

A second colossus appears: a `12`-unit bipedal walker patrolling a fixed elliptical path, one lap per `40` s with a readable stride rhythm. Every grab point, platform, and sigil rides its animated skeleton — your world position follows the mount point frame by frame. The acceptance bar: **attached to a point, ride through ten full strides with zero relative slip** (report the relative offset in state; it must stay under `0.05` u). Climbing speed must stay clean of stride frequency. Two sigils (nape, knee pit), three strikes each; shattering both fells the walker. Running out of stamina while attached throws you `3` u along a parabolic arc for `10` damage. The player now has `50` HP (healed at the shrine).

Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file. Never use `Math.random()` or any other source of randomness anywhere in the game.
