# OVERWATCH VECTOR — C5 Model Input

## Task

Continue developing the existing ./index.html game. Do not rebuild a different game. Unless changed below, preserve the following existing systems: the title card/Enter/`R`/`T`, the scope, commands, deterministic intercepts, layer discipline, the wave schedule and both ledgers, the HUD, WebAudio, determinism, and the `window.__arena_state` export.

Keep the existing local classic Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

`index.html` must remain directly runnable by double-clicking it through `file://`, and the complete game must stay in this single `index.html`.

This round adds electronic warfare.

### Ghost Images

From wave five on, each wave opens with a `60`-second jamming window: the wave's blips render as **paired ghosts** — true image and false image `3` units apart, the false one offset at a fixed `+90°` from the true one's heading. An ENGAGE on a ghost sends the missile chasing nothing (wasted ammunition); the true image stands at the fixed offset, so the offset can be learned and reversed. When the window ends, the ghosts merge back to single blips. A radar-edge shimmer marks the active window. A practice task kills one drone inside a window.

Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file. Never use `Math.random()` or any other source of randomness anywhere in the game.
