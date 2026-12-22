# MOONLIT MANOR — C9 Model Input

## Task

Continue developing the existing ./index.html game. Do not rebuild a different game. Unless changed below, preserve the following existing systems: the title card/Enter/`R`/`T` ×12, WASD/Shift/Ctrl movement and the follow camera, the manor shell and two-class furniture, both guard loops and pause sweeps, the vision model (60° cone; fill 0.8 s, drain 0.5/s; contact catch), the three-class occlusion, footstep noise (radii 8/3/1.5) and rings, the full state machine with labels, stones (3 per attempt, 5–14 m, 8 m landing noise, 8 s look), the shadow zones with the crouch-halving rule, the three cameras (45°, 8 m, ±60°/6 s clock-locked sweep, 1.5 s detection) and the alarm with its persistent flag, the breaker blackout (60 s, clock-synced restore, 2 m flip noise), the eight collectibles, three-slot backpack and loot bag, the wall safe with its dial rules and 15 s budget, the MOONSTONE, the 90 s getaway and MANOR CLEARED card, CAUGHT and auto-restart, the HUD, the WebAudio set, determinism, and the `window.__arena_state` export.

Keep the existing local classic Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

`index.html` must remain directly runnable by double-clicking it through `file://`, and the complete game must stay in this single `index.html`.

This round retunes three constants and removes the patrol minimap.

### Tuning (modify)

- **Patrol speed rises from `2.0` to `2.2` m/s** (+10%). RETURN walks at patrol speed, so it becomes 2.2 as well; ALERT movement stays at 2.6 m/s. Every timetable number shifts: an 8 m leg now takes 3.64 s, the OAKES loop closes at 58.4 s, the PIKE loop at 58.0 s. The planner's timetable card must display the recomputed arrival and pause times for 2.2 m/s and match the simulation.
- **Guard vision range extends from `12` m to `14` m.** The shadow-halving follows: a crouched thief in shadow is safe beyond **7 m** (was 6). The rendered flashlight cone lengthens to match — visible cone and true cone stay identical at 14 m.
- **Lock stop window tightens from ±0.2 s to ±0.15 s** of dial travel — that is from ±7.2° to **±5.4°** at 36°/s. Stops that used to set a tumbler at 6° off now fail; 5° still sets.

### Remove the Patrol Minimap (remove)

REMOVE the patrol minimap entirely, with zero residue: the three stacked floor plans, the route lines, the numbered waypoints, and the live guard dots and facing ticks are all gone. `Tab` shows only the text timetable card (with the recomputed 2.2 m/s numbers). No key, toggle, or view may bring the minimap or any live guard-position map back.

### Regression

Everything else behaves exactly as built through C8: camera sweep and detection (45°, 8 m, 1.5 s), the 60 s blackout with clock-synced restore, stone counts and radii, footstep radii, the 90 s getaway, the safe's order/direction/budget rules, and the collectible table. Identical inputs still replay frame-identically at the fixed 1/60 s step.

Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file. Never use `Math.random()` or any other source of randomness anywhere in the game.
