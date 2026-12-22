# Tightrope Gala — C2 Model Input

## Task

Continue developing the current **Tightrope Gala** `index.html`. Do not rebuild a different game. Unless changed below, preserve the existing big top scenery with its pennants, audience silhouettes, and spotlights, the walker with its readable body and balance pole, the 20-meter wire at 8 meters height, the exact balance physics (gravity `55 × sin(θ)`, control `±45`, damping `−0.8 × ω`), the `±30`-degree fall with net catch and 1.5-second same-spot recovery, the constant `1.5` m/s advance, the FINISH panel with its bow score formula, the lean meter and HUD, the drumroll/whistle/applause sounds, the camera and tracking spotlight, Ready/Enter/`R`, determinism, and the `window.__arena_state` export.

Keep the existing local classic Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

`index.html` must remain directly runnable by double-clicking it through `file://`, and the complete game must stay in this single `index.html`.

This round deepens the wire act: the pole can be planted upright for slow heavy balance, three prop birds perch on the wire and disturb the walker when passed, and a small hop can skip a perch.

### Upright Pole

Holding `W` plants the balance pole **upright**, doubling its rotational inertia. While `W` is held, every angular acceleration term — gravity torque, pole control, and damping — is multiplied by exactly `0.5`. The walker becomes harder to disturb but the pole turns half as fast in both directions. Releasing `W` returns to the normal horizontal-pole constants instantly. The upright posture must be visually readable (pole near-vertical) and distinct from the normal stance.

### The Three Perched Birds

Three prop birds perch on the wire at fixed along-wire positions `6`, `11`, and `16` meters. Each bird is a small recognizable bird shape (body, head, tail) perched on the wire, never a flat sprite. When the walker's along-wire position comes within `0.3` meters of a perched bird while the walker is on the wire, that bird startles: it applies a fixed disturbance torque pulse to the lean of exactly `20` degrees per second squared for exactly `0.6` seconds, then flutters away and never disturbs again during this act run. The three pulse directions are hardcoded: the bird at 6 m pushes negative, the bird at 11 m pushes positive, the bird at 16 m pushes negative. A bird that has already triggered stays gone for the rest of the act run. Birds never trigger while the walker is airborne.

### The Hop

Pressing `Space` makes the walker perform a small hop: exactly `0.4` seconds airborne, during which the forward speed stays `1.5` m/s and the lean dynamics are frozen — gravity torque, pole control, and damping all pause, `θ` and `ω` hold exactly their takeoff values, and bird trigger checks are skipped. Landing resumes the dynamics unchanged. After landing, the hop needs a `1.0`-second cooldown before another hop can start; pressing `Space` during the cooldown or while airborne does nothing.

### State

`window.__arena_state` additionally reports: whether `W` is held, the hop airborne state and cooldown, each bird's position and whether it has triggered, and the active disturbance pulse (remaining time and sign) if any. The object stays read-only and must never change gameplay.

All behavior remains hardcoded and identical on every reload: the same inputs replay the identical act, and the birds, pulses, and hop timings never vary.

Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file. Never use `Math.random()` or any other source of randomness anywhere in the game.
