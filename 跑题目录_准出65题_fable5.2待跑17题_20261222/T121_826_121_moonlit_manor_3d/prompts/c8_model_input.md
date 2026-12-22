# MOONLIT MANOR — C8 Model Input

## Task

Continue developing the existing ./index.html game. Do not rebuild a different game. Unless changed below, preserve the following existing systems: the title card/Enter/`R`/`T` ×12, WASD/Shift/Ctrl movement and the follow camera, the manor shell and two-class furniture, both guard timetables at 2.0 m/s with pause sweeps, the vision model (60° cone, 12 m; 6 m crouched-in-shadow) with fill/drain and contact catch, the three-class occlusion, footstep noise (radii 8/3/1.5) and rings, the full state machine with labels, the `Tab` planner, stones (3 per attempt, 8 m landing noise, 8 s look), the shadow zones, the three cameras with the ±60°/6 s clock-locked sweep and 1.5 s detection, the alarm and its persistent flag, the breaker blackout (60 s, clock-synced restore, 2 m flip noise), the eight collectibles with the three-slot backpack and loot bag, CAUGHT and auto-restart, guard figures and flashlight cones, the HUD, the WebAudio set, determinism, and the `window.__arena_state` export.

Keep the existing local classic Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

`index.html` must remain directly runnable by double-clicking it through `file://`, and the complete game must stay in this single `index.html`.

This round adds the wall safe and the timed getaway. CHANGE: the recon marker is retired — a wall safe now stands in its place as the manor objective.

### The Wall Safe

A TALL safe (`1.2 × 0.8`, blocks sight and movement) is installed at `(0, 5)` on F3, where the marker was. `E` within `1.2` m enters **lock mode**: the camera cuts to a close-up of the dial, thief movement locks, and the HUD shows the dial reading, three tumbler pips, and a 15-second budget bar that runs only while in lock mode. `Esc` leaves lock mode with progress and budget paused and kept.

Dial rules, all fixed:

- Turn rate a constant `36°/s`: `D` turns clockwise (reading increases), `A` counterclockwise (reading decreases), wrapping 0–360.
- Tumblers set strictly in order. Tumbler 1 sets at **72° crossed clockwise**; tumbler 2 at **210° crossed counterclockwise**; tumbler 3 at **330° crossed clockwise**.
- Crossing the next unset tumbler's angle in its required direction gives a CLICK and a resistance flash on the dial. Stopping with the dial still within **±7.2°** (that is ±0.2 s of travel at 36°/s) of that angle sets the tumbler — a clunk and its pip lights. Crossings in the wrong direction give no feedback; an out-of-order tumbler never responds before the earlier ones are set.
- Stopping outside the window simply fails to set — keep dialing around and cross again; only the budget punishes.
- If the 15 s budget empties, the lock reseals: all tumblers reset, the dial returns to 0, and a 3-second RESEALING cooldown must pass before `E` re-enters lock mode.
- Worked check: the pure travel is 72 + 222 + 120 = 414° ÷ 36°/s = 11.5 s, so a flawless run fits the budget with 3.5 s to spare.

### The Getaway

The opened safe holds the MOONSTONE, which takes **one backpack slot** — with three collectibles aboard the pickup shows BACKPACK FULL until something is stashed. Taking the moonstone starts a **90-second GETAWAY** countdown on the HUD. Reach the east garden gate at `(13, 0)` before zero → a MANOR CLEARED card shows the completion time, items banked, and the alarm status — with a GHOST tag if the bell never rang during the attempt. If the countdown hits zero, the manor attempt fails and restarts.

Extend `window.__arena_state` with lock state `{engaged, dialAngle, tumblers, budget}` and the getaway countdown.

Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file. Never use `Math.random()` or any other source of randomness anywhere in the game.
