# Tightrope Gala — C4 Model Input

## Task

Continue developing the current **Tightrope Gala** `index.html`. Do not rebuild a different game. Unless changed below, preserve the existing big top scenery, the walker, the upright pole mode, the balance physics, the crosswind zone with its exact sine law, the three birds and their pulses, the hop, the wire act's three-judge panel with its exact deduction table, all sounds, the camera rules, Ready/Enter/`R`, determinism, and the `window.__arena_state` export.

Keep the existing local classic Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

`index.html` must remain directly runnable by double-clicking it through `file://`, and the complete game must stay in this single `index.html`.

This round adds a second playable act: the flying trapeze.

### Show Flow

Enter from Ready still starts the wire act. When the wire act's judges panel is shown, pressing Enter now starts the **trapeze act**; its own panel appears when the act is done, and `R` on any panel restores the exact initial Ready state with everything cleared.

### The Trapeze Rig

At one side of the ring hangs a trapeze: a swing bar on two ropes of fixed length `6` meters, hanging from a pivot `10` meters above the ring floor. The **flyer** is a second performer with a recognizable head, torso, two arms, and legs — never a plain box — who hangs from the swing bar. Opposite the rig, a **catch platform** stands with a clearly visible landing mat on top; the mat occupies the horizontal band from `5` to `9` meters measured from the swing pivot axis, and its top surface is the landing height. Everywhere outside the mat at landing height hangs safety netting, visually distinct from the mat.

At the act start the flyer hangs on the swing already swinging with an amplitude of exactly `36` degrees. The swing is an ideal fixed-length pendulum with no damping: it conserves energy exactly, and its amplitude stays constant until the player pumps.

### Pumping, Releasing, Flying

Pressing `J` pumps the swing. A pump counts only if, at the press, the swing angle is within `10` degrees of vertical and moving forward (toward the catch platform): it then raises the amplitude by exactly `8` degrees, applied at the bottom crossing. A pump at any other phase does nothing. The amplitude is capped at `80` degrees. Presses within `0.5` seconds of the last pump are ignored.

Pressing `Space` releases the bar. Release is only accepted once the amplitude is at least `60` degrees; below that, `Space` does nothing. On release the flyer inherits exactly the swing end's tangential velocity: for release angle `θ` from vertical and current amplitude `A`, the speed is `sqrt(2 × 9.8 × 6 × (cos θ − cos A))` directed along the arc of travel, and the flyer becomes a free projectile under gravity `9.8` m/s squared with no air resistance and no air control: no key changes the trajectory in flight.

The flyer is a **flyer**, not a landing stick: the act tracks where the body arrives. If the flyer lands on the mat band (5 to 9 meters), the flight counts as a **MAT CATCH**; anywhere else lands in the netting and counts as a **NET MISS**.

### Three Flights and Judging

The trapeze act consists of exactly `3` flights. After each flight, a fixed `2`-second reset returns the flyer to the swing hanging at `36` degrees amplitude, ready to pump again. The three judges score each flight: `+3` per judge for a MAT CATCH, `+0` for a NET MISS. After the third flight the act freezes into a panel showing each flight's result, the per-flight judge awards, each judge's total (JUDGE 1/2/3), and the ACT SCORE as their sum. `R` restores the initial Ready state.

A **swing phase meter** in the HUD shows the current swing angle with a marked bottom position and the current amplitude, so pump timing can be read at a glance.

### Sound, Camera, State

Add synthesized WebAudio sounds only: a whoosh on release, a crowd gasp on a NET MISS, and an applause burst on a MAT CATCH. The camera keeps the rig, the flight path, and the catch platform readable throughout; same no-flip/no-shake/no-clip rules.

`window.__arena_state` additionally reports: the act being played, the swing angle, angular velocity, and amplitude, the release acceptance state, the flyer's flight position and velocity each frame, and the flight number and result. The object stays read-only and must never change gameplay.

All behavior remains hardcoded and identical on every reload.

Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file. Never use `Math.random()` or any other source of randomness anywhere in the game.
