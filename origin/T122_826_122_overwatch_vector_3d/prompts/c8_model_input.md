# OVERWATCH VECTOR — C8 Model Input

## Task

Continue developing the existing ./index.html game. Do not rebuild a different game. Unless changed below, preserve the following existing systems: the title card/Enter/`R`/`T`, the scope, commands, deterministic intercepts, layer discipline, the wave ledgers, jamming ghosts, the HVT ring, the tanker, the HUD, WebAudio, determinism, and the `window.__arena_state` export.

Keep the existing local classic Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

`index.html` must remain directly runnable by double-clicking it through `file://`, and the complete game must stay in this single `index.html`.

This round adds the full campaign and the feints.

### The Campaign

`G` starts the full war: ten fixed waves, **fourteen** drones in all, scheduled from `t = 30` to `t = 300` — W1 t30 SW ×1 L2 · W2 t60 NE ×1 L3 · W3 t90 SE ×1 L1 · W4 t120 NW ×2 L2 · W5 t150 SW ×2 L3 (jamming) · W6 t180 NE ×1 L2 **FEINT** · W7 t210 SE ×2 L3 · W8 t240 NW ×1 L1 · W9 t270 SW ×1 L2 **FEINT** · W10 t300 NE ×2 L3.

A **FEINT** wave turns away `20` s after entry and leaves the box — it never reaches the center line and never counts as a leak. Shooting at it wastes missiles and positions; reading it and withholding is the correct play, reproducible every time. The campaign settles when the tenth wave resolves: kills, leaks, HVT state.

Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file. Never use `Math.random()` or any other source of randomness anywhere in the game.
