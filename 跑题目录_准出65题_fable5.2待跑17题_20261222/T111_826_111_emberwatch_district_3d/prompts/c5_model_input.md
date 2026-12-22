# EMBERWATCH — C5 Model Input

## Task

Continue developing the existing ./index.html game. Do not rebuild a different game. Unless changed below, preserve the following existing systems: the title card with `Enter`/`R`, the night street with the engine refill, the first-person firefighter with the `C` camera and 3.2/4.8 u/s movement (0.7 carried), the hose ballistics (12 u/s, gravity 10, tank 100, drain 4/s, cooling 20/s, wetting 25/s), the full cell state machine, the ground-floor grid and spread engine (30/18/9 heat/s), the wind roster, the six doors with the temperature formula and the 3 u backdraft, the two victims with the 120 s coma bars, pickup/carry/rescue, the corner minimap, the thermal view `V`, the HUD, the WebAudio set, the 12× `T` scale, the fixed 1/60 s step, and the `window.__arena_state` export.

Keep the existing local classic Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

`index.html` must remain directly runnable by double-clicking it through `file://`, and the complete game must stay in this single `index.html`.

This round adds load-bearing beams that burn through and bring the floor down.

### Beams and Collapse (all numbers fixed)

Two load-bearing beams at fixed ground-floor cells: b1 at (8, 8) in room D and b2 at (13, 3) in room C. Each beam keeps a burn-through timer that advances only while its own cell is FLAMING — it pauses whenever the cell is not flaming and keeps its value. At 45 s of accumulated flaming the beam gives way: the 3×3 floor area centered on the beam collapses. The nine cells become RUBBLE — a terminal state with no fuel (fire cannot spread into or across them) and no passage (impassable debris) — with a dust cloud and a synthesized rumble.

- A victim lying inside the 3×3 zone at the moment of collapse is LOST (tallies as before).
- A player standing inside the zone is buried: 2 s stun, then placed back at the street spawn point. No death.
- Warning signs: the thermal view outlines beam cells with a bracket marker, and from 30 s of burn the beam visibly sags and glows red with a creaking sound — a full 15 s of warning before the 45 s mark.
- Extinguishing the beam's cell before 45 s makes the collapse never happen as long as the cell stays out of FLAMING; if the cell flames again, the timer resumes from its stored value.

Visual-collision consistency: the visible debris mound and hole are exactly the collision volume — no stepping into a collapsed cell, no invisible holes, no cells that look collapsed but still carry weight. Extend `window.__arena_state` with each beam's timer and status.

Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file. Never use `Math.random()` or any other source of randomness anywhere in the game.
