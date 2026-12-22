# Terra Golem — C1 Model Input

## Task

Create a polished 3D terrain-sculpting game called **Terra Golem** using Three.js — a moss-covered stone golem sculpts the ground to guide snowmelt water to withered terrace fields.

Use the shared classic local Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

Keep the complete game in a single `index.html` in the current directory, directly runnable by double-clicking it through `file://`, with no network requests.

## World

The island is a plateau drifting in a sea of clouds under warm dawn light. Build these landmarks: a snow-capped peak in the northwest with a meltwater spring at its foot; a mossy stone shrine where the golem stands at start; three withered terrace-field plots on separate ledges; a cluster of giant mushroom-shaped rock pillars; and island-edge waterfalls wherever water pours off the rim. The exact layout, colors, and geometry are up to you. Use a cohesive, mossy, dawn-mist stylized 3D art direction — weathered stone, soft greens, glowing rune seams.

## Terrain grid

- The island surface is an explicit square grid of 48×48 tiles. Every tile has an integer height level from 0 to 8, rendered as clearly readable stepped terraces.
- Sculpting: a glowing cursor frame marks exactly one target tile — the tile about 2.5 tiles ahead of the golem along its facing. Press Q to raise the target tile by one level, E to lower it by one level, clamped to 0–8. Each cast plays a 0.5-second wind-up gesture before the change lands: a lifting motion for raise, a palm-press for lower. The tile visibly bulges up or sinks down with dirt-crumble particles and a low rumble sound.

## Water simulation (fully deterministic)

- Water is stored per tile as an integer depth (0 or more), in the same units as terrain levels. A tile's water surface = terrain height + water depth.
- The simulation ticks every 0.5 seconds. Each tick the spring tile gains 1 depth unit.
- Each tick, every tile with depth ≥ 1 transfers water downhill one unit at a time: each unit goes to the orthogonal neighbor whose water surface is currently the lowest and strictly lower than this tile's (re-evaluate after every unit; break ties by the fixed priority North > East > South > West). A tile stops after transferring 2 units in a tick, or when no neighbor is strictly lower.
- With no lower neighbor, water stays put and basins fill; once a pond's surface tops the lowest rim, water spills onward downhill.
- Tiles are processed in a fixed row-major scan from the northwest corner.
- Water that moves onto an island-rim tile pours over the edge as a visible waterfall and is removed on the next tick.
- Consequences the player must see live: lowering a tile along a stream reroutes the flow into the new channel within seconds; raising a tile across a stream dams it, so the upstream side ponds and rises while the downstream side gradually drains dry.
- Visual/data agreement: rendered water must match the simulation exactly. A tile shows water if and only if its depth ≥ 1, the rendered water surface sits at terrain height + depth, and there is no decorative water anywhere that is not part of the simulation.

## The golem

- A segmented humanoid stone construct with a recognizable head, torso, two arms, and two legs — never a plain box or capsule. Moss patches and faintly glowing rune seams cover the body.
- WASD walks the golem at 5 tiles per second; it strides over any terrain step and through shallow water. Its walk is heavy: audible stone thuds and a weighty gait.
- Secondary motion: the rune seams brighten during a cast wind-up, and small pebbles crumble off its forearms as it walks.

## Camera

A third-person camera smoothly follows behind and above the golem, keeping the facing and target cursor readable. It must never flip, shake, clip through scenery, or enter the golem model.

## Task — First Bloom

Each withered plot is a marked 2×2 group of tiles. A plot blooms the moment every one of its 4 tiles has held water depth ≥ 1 continuously for 10 seconds: it turns green and flowers pop up. A bloomed plot stays bloomed. When all three plots have bloomed, show a "FIELDS BLOOM" banner with the elapsed time.

## Flow, HUD, reset

- A Ready screen shows the title and controls; Enter starts play.
- HUD: plots bloomed (0/3), the golem's grid coordinates, and the cursor tile's height and water depth.
- R resets the whole world to its exact initial state at any time.

## State export

The world, timings, and simulation must be identical on every load. Every frame, write the key state into a read-only debugging object `window.__arena_state`: `time`, `golem` (grid x/z and facing), `fieldsBloomed`, `heights` (the 48×48 height array), `water` (list of `[x, z, depth]` for every wet tile), and `fields` (per-plot bloomed flag and wet-timer progress). This object must never change gameplay.

Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file. Never use `Math.random()` or any other source of randomness anywhere in the game.
