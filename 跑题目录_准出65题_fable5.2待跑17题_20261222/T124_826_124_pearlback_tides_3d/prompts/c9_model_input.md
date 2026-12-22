# PEARLBACK TIDES — C9 Model Input

## Task

Continue developing the existing ./index.html game. Do not rebuild a different game. Unless changed below, preserve the following existing systems: the title card/Enter/`R`/`T`/`P` labs, the moving tide surface and reef gates, all current bands and foam cues, the phased day/night/storm/lighthouse schedule and deterministic night-crossing start, the three unique voyages and reset table, vertical-plane unique-ID rings, the closed calf/net/orca state machine, unique salvage with 0.5s stress damage, breath and stamina, cameras, HUD, WebAudio, determinism, and the `window.__arena_state` export.

Keep the existing local classic Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

`index.html` must remain directly runnable by double-clicking it through `file://`, and the complete game must stay in this single `index.html`.

This round retunes three constants and removes the current arrow.

### Tuning (modify)

- The tide amplitude drops from `1.5` to **`1.2`**: `tide(t) = 1.2 × sin(2π × t / 120)`. The gate threshold stays `+0.5`, so the open window narrows from ≈47.0 s to `sin θ ≥ 0.4167` → `θ ∈ [24.6°, 155.4°]` → **≈43.6 s** per cycle; the countdown recomputes from the new formula.
- Breath drains faster underwater: `−5`/s (was −4); surface recovery and breach bonuses unchanged.
- The orca's patrol ring tightens from radius `40` to **`34`** around `(120,190)` — phase 0 becomes the east point `(154,190)` and the counter-clockwise phase formula becomes `θ(t)=4t/34`; the migration corridor narrows by 12 units in total.

### Remove the Current Arrow (remove)

REMOVE the HUD current arrow entirely, zero residue: inside any band nothing draws the flow vector anymore — reading the water means watching foam streaks, drifting particles, and your own track drift (keep and slightly sharpen those visual cues). No toggle or key may bring the arrow back.

### Regression

Everything else stays exactly as built: gate threshold +0.5, current vectors and foam, vertical ring planes/unique IDs/labs and surface-launch apex math, net prisms and complete calf rules, unique salvage ledgers and 0.5s stress timer, voyage start/reset tables and fixed V2 waypoints, lighthouse/lightning phases, and the night crossing. Identical inputs still replay frame-identically at the fixed `1/60` s step.

Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file. Never use `Math.random()` or any other source of randomness anywhere in the game.
