# Terra Golem — C2 Model Input

## Task

Continue developing the current `index.html`. Do not rebuild a different game. Unless changed below, preserve the existing 48×48 stepped terrain grid with Q/E sculpting and its wind-up gestures, the deterministic tick-based water simulation with its downhill transfer rule and tie-break priority, ponding and spill-over, edge waterfalls, the visual/data water agreement, the golem model and heavy walk, the third-person camera, the three bloomable plots with their 10-second rule and FIELDS BLOOM banner, the Ready screen, HUD, R reset, and `window.__arena_state`.

Keep the existing local classic Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

`index.html` must remain directly runnable by double-clicking it through `file://`, and the complete game must stay in this single `index.html`, with no network requests.

This round the island's water gains muscle: waterwheels stand over the channels, and how much water flows decides how hard they work.

## Flow rate

- Define each tile's flow rate as the number of water units that actually transferred out of that tile during the last completed simulation tick (0, 1, or 2 under the existing 2-units-per-tick cap).
- When a tile's outgoing water splits across ticks between two downhill directions, its flow rate still counts total units moved; each receiving branch then carries only the units it actually received — splitting a stream halves what each branch gets. No water is created or destroyed except at the spring (gain) and the island rim (loss).

## Waterwheels

- Place two waterwheels at fixed tiles, one on a ledge east of the spring's natural stream, one on a ledge south of it, each 6–10 tiles from the spring tile. Each wheel stands over its own tile on a stone axle frame, with a hub and at least 6 distinct paddles — a recognizable wheel, never a plain cylinder. The exact framing, colors, and geometry are up to you.
- A wheel reads the flow rate of its own tile every tick and shows one of three visible speed states: flow 0 → stopped; flow at least 1 sustained for 3 seconds → speed 1, slow turn; flow at least 2 sustained for 3 seconds → speed 2, fast turn; if flow later drops, the wheel falls back to the matching state after 3 seconds at the lower flow. Paddles visibly shed droplets while turning, and turning speed must visibly differ between speed 1 and speed 2.
- Water passes through a wheel tile unchanged — the wheel measures flow, it does not block or consume it.

## Mills

- Next to each wheel stands a small stone mill hut with a window lamp. The lamp has three states matching its wheel: dark at stopped, dim warm glow at speed 1, bright glow plus a slowly rotating grindstone visible through the doorway at speed 2. Lamp state must change within 1 second of the wheel changing speed.

## Task — Twin Wheels

- The round goal: bring both wheels to speed 2 at the same time and hold that for 10 continuous seconds. Because a split stream halves each branch's flow, the player must sculpt channels so each wheel still receives enough — for example by narrowing detours, merging flows, or routing the full stream past one wheel and then the other.
- When achieved, show a "TWIN WHEELS TURN" banner with elapsed time. The First Bloom task from last round remains active and unchanged; both banners can be earned in either order.

## HUD additions

Add to the HUD: each wheel's current speed state (0/1/2) and the flow rate of the cursor tile.

## State export

Extend `window.__arena_state` with `wheels` (per wheel: grid position, current flow reading, speed state) and `flow` (list of `[x, z, rate]` for every tile with rate ≥ 1).

The world, timings, and simulation must remain identical on every load. Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file. Never use `Math.random()` or any other source of randomness anywhere in the game.
