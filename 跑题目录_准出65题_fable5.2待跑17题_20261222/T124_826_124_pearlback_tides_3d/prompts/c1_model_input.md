# PEARLBACK TIDES — C1 Model Input

## Task

Create a polished 3D aquatic-riding game called **PEARLBACK TIDES** using Three.js: ride a giant pearl-backed dolphin across a tide-washed archipelago — skim the surface, dive deep, breach through the air — and complete the buoy-marked intro loop while managing one breath meter.

Use the shared classic local Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

Keep the complete game in a single `index.html` in the current directory — the result must run by double-clicking it through `file://`.

Open on an English title card showing the game name and controls. Simulation is paused there; `Enter` starts at the home cove; `R` at any time performs a full reset to the title card. Holding `T` fast-forwards the clock ×12 with controls locked.

### The Archipelago

A 600 × 600 unit sea with fixed landmarks: a home-cove pontoon with a small crane at `(0, 0)`, Lighthouse Isle at `(180, −40)`, Maw Rock at `(60, 120)`, a north reef line at `x = −80`, southern warm grounds at `(100, 230)`, a wreck cove near `(−150, 160)`, a buoy-ring field around `(−60, −140)`, and three tutorial buoys at `(0, −60)`, `(40, −100)`, `(−40, −100)`. Depth bands: deep sea floor at `−8`, shallows at `−4`, reef shelves at `−1.2`. The exact island shapes are up to you; a warm South-Pacific art direction — turquoise shallows, deep blue water, white surf on the reef line.

### The Mount

The Pearlback must read as a giant dolphin from every angle — recognizable head, pearl-patterned back, dorsal fin, tail flukes and pectoral fins, never a plain box.

Secondary motion everywhere: the tail flukes beat in a vertical cycle whose rate scales with speed and the pectoral fins tilt as it banks; the dorsal fin cuts a visible seam when it runs at the surface; a bubble trail streams from the blowhole underwater and thins as breath runs low; breaching throws a sheet of spray and the body arcs over its own wake; at rest the whole animal rolls very slightly with the swell. Its tail beats faster with speed, it banks into turns, and breaches throw real splash particles. A rider sits in the back hollow.

Three movement states, all numbers fixed:

- **Surface swim**: forward `8` units/s (`W`), turn `60°/s` (`A`/`D`), `S` to slow/back, `Shift` sprints to `11`.
- **Dive**: pitch with `W`/`S` at `±30°/s` within `±60°`, forward `5` units/s (sprint `7`); the sea floor pushes the mount back up — never through it.
- **Breach**: when underwater speed ≥ `4.5`, pitch ≥ `+35°`, and the mount is within 1 unit below the visible water surface, arm a breach. Continue the underwater motion only until the mount center intersects the visible surface; that exact intersection is the ballistic start at height 0 relative to the surface. Then fly a ballistic arc with gravity `10` and no steering in the air, so height above that launch surface is `y(τ)=v_yτ−5τ²` and apex height is exactly `v_y²/20`. Re-entry returns to dive state. A near-vertical entry (≥70° from horizontal) makes a clean, small splash; a flat slap makes a big one.

**Breath meter** (100): underwater `−4`/s, at the surface `+25`/s, breaching instantly `+40`. At zero the mount forces a controlled ascent, controls lock for 3 s, and breath recovers to 30 — no death, no failure. **Stamina** (100): sprint drains `20`/s, recovers `8`/s; empty = base speeds only.

### The Intro Loop

Three tutorial buoys flash green when passed within 5 units (any order); returning to within 5 units of the home pontoon after all three completes a banner with the elapsed time.

For fast, repeatable checks, `P` while no voyage is active opens a non-scoring **TRAINING STARTS** menu: HOME `(0,0)` at the surface with full meters; DEEP `(0,−60)` at depth `−6`, pitch 0°, speed 5; and BREACH `(0,−60)` at depth `−0.8`, pitch `+45°`, speed 7. `Esc` returns to the current free-roam position. Training starts never award buoys, voyage progress, rings, crates, penalties, or final score and use the same movement/physics paths as normal play.

### Cameras, HUD, Audio, Determinism, State

A smooth third-person chase camera crosses the water line with a transition — underwater tint and fog above visibility, no flips, no clipping through islands. HUD: breath and stamina bars, depth gauge, speed, clock. Synthesize audio with WebAudio — muffled underwater ambience, breach splashes, a dolphin chirp on buoy triggers. Fully deterministic: no randomness, fixed `1/60` s step, identical inputs replay frame-identically. Every frame write the key state into read-only `window.__arena_state`: clock, mount position/velocity/state, breach-arm/surface-intersection data, breath, stamina, buoy progress, training start, and elapsed intro time.

Visible water surface is exactly the breath boundary and visible reefs and floor are exactly the collision surfaces — no invisible walls, no phantom water.

Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file. Never use `Math.random()` or any other source of randomness anywhere in the game.
