# PEARLBACK TIDES — C4 Model Input

## Task

Continue developing the existing ./index.html game. Do not rebuild a different game. Unless changed below, preserve the following existing systems: the title card/Enter/`R`/`T`/`P`, the moving tide surface and reef gates, the current bands and eddy with their HUD arrow, the three movement states and surface-intersection breach, breath and stamina, cameras, HUD, WebAudio, determinism, and the `window.__arena_state` export.

Keep the existing local classic Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

`index.html` must remain directly runnable by double-clicking it through `file://`, and the complete game must stay in this single `index.html`.

This round adds the buoy rings and formal breach scoring.

### The Six Rings

Fixed vertical hoop rings of radius `1.5`, moored at fixed x/z but floating vertically with the tide. For ring i, its center is `C_i(t)=(x_i, waterY(t)+h_i, z_i)` and its horizontal unit normal is fixed as listed:

- R1 `(−40, −120)`, `h=0.8`, normal `normalize(−1,0,−1)` · R2 `(−55, −135)`, `h=1.2`, same normal · R3 `(−70, −150)`, `h=1.8`, same normal
- R4 `(−85, −135)`, `h=1.2`, normal `normalize(−1,0,+1)` · R5 `(−100, −120)`, `h=0.8`, same normal · R6 `(−60, −160)`, `h=1.5`, normal `normalize(+1,0,−1)`

For each fixed step, test the swept mount-center segment against the ring's **vertical plane** `dot(X−C_i,n_i)=0`. If the signed values at the two ends straddle zero, linearly interpolate the intersection Q; the ring is passed only when `|Q−C_i|≤1.5` inside that plane and the mount is in breach/air state. The equality boundary counts. Each ring ID adds to the lifetime ring set only on its first valid pass; later valid passes flash silver but do not increase lifetime score. Since every ballistic launch begins exactly at the water surface, R1 (0.8) needs `v_y≥4.0` and R3 (1.8) needs `v_y≥6.0`. Surface swimming never counts.

Extend `P` with a non-scoring RING LAB. Selecting R1–R6 places the mount 8 units opposite that ring's normal, at depth `−0.8` relative to the current water surface, pitch `+60°`, speed 7, and points it along the normal. Lab passes write a separate `labRingPass` field and never touch the lifetime set.

### Entries

Re-entry at ≥70° from horizontal is a clean entry (small splash, a bonus line in state); flat slaps make the big splash. The HUD shows the six unique lifetime ring IDs, not an unbounded counter.

Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file. Never use `Math.random()` or any other source of randomness anywhere in the game.
