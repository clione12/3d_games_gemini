# OVERWATCH VECTOR — C3 Model Input

## Task

Continue developing the existing ./index.html game. Do not rebuild a different game. Unless changed below, preserve the following existing systems: the title card/Enter/`R`/`T`, the scope and commands, the deterministic lead-or-miss intercepts with the lead-point circle and tutorial anchor, the HUD, WebAudio, determinism, and the `window.__arena_state` export.

Keep the existing local classic Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

`index.html` must remain directly runnable by double-clicking it through `file://`, and the complete game must stay in this single `index.html`.

This round adds altitude discipline for a full flight of six.

### Layers

The flight grows to six fighters (callsigns 1–6) spread across three layers on fixed starting spots. Two aircraft within `3` units horizontally **on the same layer** raise a `PROX` violation banner and a counter; a layer difference clears it. Missiles can only fire when the shooter and the target share a layer — a layer off means no shot, forcing synced climbs before engagement. A practice task gathers all six at one point and then fans them out with zero violations.

Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file. Never use `Math.random()` or any other source of randomness anywhere in the game.
