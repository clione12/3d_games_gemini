# PEARLBACK TIDES — C5 Model Input

## Task

Continue developing the existing ./index.html game. Do not rebuild a different game. Unless changed below, preserve the following existing systems: the title card/Enter/`R`/`T`/`P`, tide and gates, current bands, the vertical-plane rings with unique lifetime IDs and RING LAB, surface-intersection breach, three movement states, breath and stamina, cameras, HUD, WebAudio, determinism, and the `window.__arena_state` export.

Keep the existing local classic Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

`index.html` must remain directly runnable by double-clicking it through `file://`, and the complete game must stay in this single `index.html`.

This round adds the whale calf — an escort with its own state machine and two hazards.

### The Calf

A young grey whale calf ("Little Grey") — recognizable body and tail motion, never a box — idles at the fixed point `(0,20)` at the current water surface. `J` within 8 units toggles FOLLOW/WAIT. In FOLLOW it targets the point 6 units behind the rider: cruise speed `6.5`; when separation from that target exceeds 8, deterministic catch-up speed is `12.0` until separation returns to 6.5 or less. If actual calf-to-rider distance exceeds 30 for 5 continuous seconds, the calf scatters and an active escort leg fails. In WAIT it holds x/z but still manages breath.

The calf has its own breath meter 100: underwater `−3`/s; at the visible surface `+20`/s. Below 25 it enters AUTO-SURFACE, stops horizontal following, pitches straight up, and ascends at 3 units/s to `waterY(t)`; it holds there until breath reaches 60, then rejoins with catch-up speed. These rules also operate from WAIT.

### The Nets

Two fixed gill-net collision prisms exactly match visible hanging mesh: Net A `x∈[−120,−80], z∈[40,80]`; Net B `x∈[60,110], z∈[180,220]`; both span `y∈[waterY(t)−6, waterY(t)]`. **Rider rule**: record the horizontal entry direction on first contact, clamp the tangled mount inside the visible prism, multiply speed by 0.3, and ignore forward thrust. Escape time accumulates only while speed is below 2 and input points opposite the recorded entry direction; after 3 continuous seconds, release the mount 0.5 units outside the entry face. **Calf rule**: first prism entry causes 5 s PANIC and trust −1; it cannot lose another point until it has fully left that net.

### The Orca

"Grey Scythe", an orca, patrols counter-clockwise around `(120,190)` at 4 units/s. At Enter/R, phase 0 is the east point `(160,190)` for the C5 radius 40; angle is `θ(t)=4t/40`, with t measured from the most recent Enter/R. If the calf comes within 15 units, it panics and flees home — the current escort leg fails with a banner. This panic does not reduce trust; only a first net entry does.

### Trust

Trust starts at 3. At zero the calf refuses FOLLOW for 60 s (a visible countdown), then recovers to exactly 1; further safe play does not regenerate it. `trustLost` is the cumulative number of actual decrements and is the score penalty field. Trust losses, tangles, breaths, scatter timers, orca phase, and panics all log into state.

Extend `P` with non-scoring CALF LAB starts: BREATH places rider/calf at `(0,20)` depth −4 with calf breath 28; NET places both 3 units west of Net A moving east; ORCA places the calf 16 units outside Grey Scythe at its phase-0 point. Lab events never alter lifetime trustLost, tangles, voyage progress, or score.

Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file. Never use `Math.random()` or any other source of randomness anywhere in the game.
