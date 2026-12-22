# Tightrope Gala — C7 Model Input

## Task

Continue developing the current **Tightrope Gala** `index.html`. Do not rebuild a different game. Unless changed below, preserve the existing big top scenery, the full wire act (walker, upright pole, physics constants, crosswind zone, birds, hop, three-judge panel), the full trapeze act (rig, tightened pump window, release, catch bar, grab and release rules, near and far mats, three flights), the sphere act with its exact physics model, speed ramp, hype meter, and hype-bonus judging, the act select screen with all three entries, all sounds, the camera rules, Ready/Enter/`R`, determinism, and the `window.__arena_state` export.

Keep the existing local classic Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

`index.html` must remain directly runnable by double-clicking it through `file://`, and the complete game must stay in this single `index.html`.

This round adds clown traffic on the wire, a catchable aerial ribbon in the trapeze flight, and a two-act program mode.

### The Unicycle Clowns

During the **wire act only**, circus clowns on unicycles now ride the tightrope in the opposite direction, against the walker. Each clown is a recognizable unicyclist — head with a silly hat, torso, arms out for balance, one wheel — never a plain box. A hardcoded timetable launches them from the FAR end of the wire (the 30-meter end) riding toward the start at exactly `2.5` m/s: one clown enters at act clock `5` seconds, one at `11` seconds, and one at `17` seconds. Clowns are purely scheduled scenery: they never collide with the walker and never block the path.

Two effects are tied to them. First, `1.5` seconds before each scheduled entry, a **CLOWN INCOMING** banner appears in the HUD naming the entry time. Second, when a clown first comes within `2.0` meters of the walker along the wire, its passing whoosh applies a single fixed air-gust pulse to the walker's lean: `+18` degrees per second squared for exactly `0.5` seconds, once per clown, never repeating for the same clown. The timetable, direction, and pulse are fixed so the gusts can be predicted and pre-counted.

### The Aerial Ribbon

During the **trapeze act only**, a long silk **ribbon** now hangs in the flight path: its grip point hangs fixed at `2.0` meters horizontally from the swing pivot axis (toward the catch platform) at `3.8` meters above landing height, the ribbon itself streaming visibly downward. During any flight, pressing `K` when the flyer is within `1.0` meter of the grip point catches the ribbon: the flyer's horizontal velocity is instantly multiplied by `0.7` (vertical velocity unchanged), the ribbon lets go at once, and each flight can catch it at most once. Pressing `K` anywhere else does nothing. Grabbing the bar with `J` works exactly as before, independently of the ribbon.

### The Two-Act Program

The act select screen gains a fourth entry: `4 — PROGRAM (HIGH WIRE + FLYING TRAPEZE)`. Selecting it performs the two acts in order: the wire act, then a fixed `3`-second transition banner reading **NEXT ACT** during which controls are frozen, then the trapeze act. After the trapeze panel, a PROGRAM TOTAL panel shows both acts' judge totals and their sum. On the total panel, Enter returns to the act select screen and `R` restores the exact initial Ready state with everything cleared. The single-act entries `1`, `2`, `3` keep working exactly as before with their own panels.

### State

`window.__arena_state` additionally reports: each clown's entry time, position, and whether its gust has fired; the ribbon catch state per flight; and the program mode flag and running total. The object stays read-only and must never change gameplay.

All behavior remains hardcoded and identical on every reload; the clown timetable and the ribbon never vary.

Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file. Never use `Math.random()` or any other source of randomness anywhere in the game.
