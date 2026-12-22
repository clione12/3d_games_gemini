# PEARLBACK TIDES — C2 Model Input

## Task

Continue developing the existing ./index.html game. Do not rebuild a different game. Unless changed below, preserve the following existing systems: the title card/Enter/`R`/`T`/`P` TRAINING STARTS, the archipelago, the Pearlback's three movement states including surface-intersection breach launch, breath and stamina meters, the intro loop, cameras, HUD, WebAudio, determinism, and the `window.__arena_state` export.

Keep the existing local classic Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

`index.html` must remain directly runnable by double-clicking it through `file://`, and the complete game must stay in this single `index.html`.

This round adds the tide clock and the reef gates.

### The Tide

The visible water surface and every rule that references it follow `waterY(t)=tide(t)=1.5 × sin(2π × t / 120)` — a 120-second cycle, amplitude 1.5. Breach arming, ballistic launch, surface breath recovery, and re-entry all use this same moving surface. The HUD gains a tide panel: the curve, the current value, and a countdown to the next gate-opening window.

### The Reef Gates

The north reef line (`x = −80`, a continuous visible reef wall) has three fixed gaps at `z = −20`, `z = 60`, and `z = 140`. A gap is passable only while `tide ≥ +0.5` (the gap's clearance is then deep enough for the mount). Trying to force a gap below that level scrapes the shelf: the mount is pushed back, slows for 3 s, and a **grounding counter** ticks up. The window arithmetic is fixed: `tide ≥ 0.5` means `sin θ ≥ 1/3`, so `θ ∈ [19.47°, 160.53°]` — an open window of ≈ `47.0` s per 120 s cycle; the HUD countdown must agree with the measured crossings.

### The Lagoon Shallows

The lagoon inside the reef sits on a `−1.2` shelf: when `tide < −1.0` it is nearly dry — crossing it drops the mount to `×0.4` speed and counts a grounding; at high tide it crosses at normal speed. `T` fast-forward advances the tide with everything else. Groundings persist in state.

Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file. Never use `Math.random()` or any other source of randomness anywhere in the game.
