# Tightrope Gala — C1 Model Input

## Task

Create a polished 3D circus balancing game called **Tightrope Gala** using Three.js.

Use the shared classic local Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

Keep the complete game in a single `index.html` in the current directory, directly runnable by double-clicking it through `file://`.

### The Big Top at Night

Set the game inside a grand circus big top at night: a tall striped canvas tent roof overhead, a round performance ring at its center, tiered spectator stands filled with audience silhouettes, strings of colored pennant flags, and bright spotlight beams cutting through the haze. The exact layout, colors, and geometry are up to you. Use a cohesive, warm, velvet-night-and-gold stylized 3D circus art direction. Keep secondary motion alive beyond gameplay: the pennants keep fluttering, the audience silhouettes stir slowly, and spotlight beams hold the scene.

### The Wire and the Performer

A taut steel **tightrope** stretches horizontally across the ring: exactly `20` meters long and exactly `8` meters above the ring floor, anchored between two end platforms. Beneath the wire, a safety net is visibly spanned under the full wire length. Visible seams and collision seams must agree: the walker stands and falls exactly where the wire, the platforms, and the net are seen — a fall never passes through the visible net, and there are no invisible obstacles anywhere.

On the wire stands the **walker**: a performer with a recognizable head, torso, two arms holding a long balance pole, and legs — never a plain box or capsule from any camera angle. The pole must visibly tilt together with the performer's lean, and the performer must read as balancing with small weight shifts.

### Balance Physics

The walker's state is a lean angle `θ` in degrees from vertical and an angular velocity `ω` in degrees per second. Every fixed physics step the lean evolves with hardcoded constants:

- **Gravity torque**: angular acceleration `+55 × sin(θ)` degrees per second squared, always pushing the lean further in whichever direction it already goes (`θ` inside `sin` is in radians).
- **Pole control**: holding `A` adds angular acceleration `−45` degrees per second squared; holding `D` adds `+45`; no key adds `0`.
- **Damping**: angular acceleration `−0.8 × ω` per second.

These three terms are the whole dynamics. If `|θ|` reaches `30` degrees, the walker **falls off the wire**.

### Falling, the Net, and Recovery

A fall drops the walker from the wire into the safety net below — a visible tumble into the net, never through it. The walker rests in the net for exactly `1.5` seconds, then climbs back onto the wire at exactly the same along-wire position with `θ = 0` and `ω = 0`. Every fall increments a fall counter shown in the HUD.

### Walking, Finish, and Bow Score

While on the wire the walker advances at a constant `1.5` m/s toward the far platform; the player cannot stop or change this speed, only balance. Reaching the far platform completes the act: the walker takes a short bow, then the game freezes into a **FINISH** panel showing the fall count, the mean absolute lean angle over the act (in degrees, one decimal place), and the bow score computed as

`bow score = 100 − 5 × falls − 2 × floor(mean absolute lean angle in degrees)`.

Pressing `R` on the FINISH panel restores the exact initial Ready state with all counters cleared.

### Sound

Synthesize all audio with the WebAudio API — no external audio files: a soft drumroll pulse while the walker is on the wire, a descending whistle plus a net thud on every fall, and an applause-like burst at the finish bow.

### Camera, Ready, HUD, Determinism, and State Export

Use a smooth presentation camera that follows alongside the walker, keeping the performer, the pole, and the wire ahead readable at all times; a spotlight beam tracks the walker along the wire. The camera must not suddenly flip, shake, clip through scenery, or enter the performer's model.

Open in a fully frozen Ready state with the English title, the controls, and **"Press Enter to Start"**. Enter starts the act. The English HUD shows a **lean meter** (a needle gauge spanning `−30` to `+30` degrees with red fall zones at both ends), the along-wire position in meters, the fall count, and the act clock.

All timings, constants, and behavior are fixed: every reload of the same build plays identically under the same inputs; never derive timing from wall-clock jitter or from `Date.now()`. Every frame, write the key state into a read-only debugging object `window.__arena_state`: phase, act clock, along-wire position, lean angle, angular velocity, fall count, running mean absolute lean, and the current gravity/control/damping acceleration terms. This object must never change gameplay.

Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file. Never use `Math.random()` or any other source of randomness anywhere in the game.
