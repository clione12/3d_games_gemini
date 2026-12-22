# Terra Golem — C3 Model Input

## Task

Continue developing the current `index.html`. Do not rebuild a different game. Unless changed below, preserve the existing 48×48 stepped terrain grid with Q/E sculpting, the deterministic tick-based water simulation with downhill transfer, tie-break priority, ponding, spill-over and edge waterfalls, the visual/data water agreement, flow rates with the split-halves rule, both waterwheels with their three speed states and mill lamps, the Twin Wheels and First Bloom tasks and banners, the golem, camera, Ready screen, HUD, R reset, and `window.__arena_state`.

Keep the existing local classic Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

`index.html` must remain directly runnable by double-clicking it through `file://`, and the complete game must stay in this single `index.html`, with no network requests.

This round the island wakes its people: five little earth sprites move in, and the ground the golem sculpts is the ground they must walk.

## The sprites

- Five earth sprites live in a hamlet of five tiny stone huts on a fixed ledge in the southeast. Each sprite is a small clay-and-moss creature with a recognizable head, body and stubby limbs, never a plain capsule, about one third of a tile tall, each tinted a distinct earth tone. The exact hut layout, colors, and geometry are up to you.
- Secondary motion: sprites bob as they walk, and carry a visible item on the errand leg of their day (a seed basket to the fields, a water gourd from the well).

## Daily schedule (fixed, deterministic)

- A day lasts 120 seconds, on a repeating clock shown in the HUD. Every sprite follows the same fixed timetable, staggered 6 seconds apart in a fixed order: at second 0 leave home to the nearest field plot, work there 20 seconds (a visible hoeing motion), then walk to the well tile beside the shrine, wait 10 seconds, then walk home and stay until the next day starts.
- Sprites walk at 1.5 tiles per second along grid paths.

## Walkability and pathfinding

- A sprite can step between orthogonally adjacent tiles only if the height difference is at most 1 level. A step of 2 or more levels is a cliff and impassable in both directions. A tile with water depth 2 or more is too deep and impassable; depth 0 or 1 is wadeable.
- Sprites route by shortest walkable path under these rules. Whenever sculpting or water changes alter walkability, any affected sprite visibly re-routes within 1 second — paths must never be baked once. If no path currently exists to a sprite's destination, it waits at the nearest reachable tile toward it and resumes the moment sculpting or water changes open a way.
- The golem must sculpt for its people: the hamlet ledge starts separated from the fields by a 3-level cliff band, so the player has to carve a stair of ≤1-level steps before sprites can reach work.

## Duty of the gardener

No sprite may ever be stranded with no walkable path to its home. This is a standing outcome the player and the game must uphold together: sculpting is refused with a red cursor flash and a warning chime if completing that one cast would leave any sprite with no walkable path back to its home hut.

## Flooding danger

- If a sprite's tile reaches water depth ≥ 2, it scrambles onto an adjacent tile with a walkable step and shallower water, showing a panic animation (arms up, fast shake). If for 10 continuous seconds it has no such tile to climb to, it is swept away: show a "SPRITE LOST" banner naming it, and it disappears until R.

## Task — Full Attendance

Achieve one complete day in which all five sprites finish the full home → field → well → home loop with no sprite lost. Show a "FULL ATTENDANCE" banner when done.

## HUD additions

Add: day clock, sprites safe count (n/5), and a per-sprite status icon (home / walking / working / waiting / panicking).

## State export

Extend `window.__arena_state` with `sprites` (per sprite: name, grid position, current activity, whether a home path currently exists) and `dayTime`.

The world, timings, and simulation must remain identical on every load. Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file. Never use `Math.random()` or any other source of randomness anywhere in the game.
