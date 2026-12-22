# Terra Golem — C6 Model Input

## Task

Continue developing the current `index.html`. Do not rebuild a different game. Unless changed below, preserve the existing 48×48 terrain grid, the deterministic water simulation with flow rates, both waterwheels and mills, the bloomable plots with the wilt rule, the five sprites with schedule, walkability, live re-routing, stranding refusal and flood panic, the mana pool, wind-up, recovery and heartstone rules, the 180-second rain cycle with its 6 storm drains, all tasks and banners, the golem, camera, Ready screen, HUD, R reset, and `window.__arena_state`.

Keep the existing local classic Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

`index.html` must remain directly runnable by double-clicking it through `file://`, and the complete game must stay in this single `index.html`, with no network requests.

This round the island's heart burns: a crater at the island's center wakes, and fire meets water to forge new ground.

## The crater

- Reveal a volcanic crater at the island's center: a ring of scorched rock around a glowing vent tile, with drifting embers and a smoke column. The exact crater shape, colors, and geometry are up to you, but the vent is one fixed tile.

## Lava simulation

- Lava is a second per-tile integer depth field, sharing the terrain grid. Lava surface = terrain height + lava depth.
- The vent erupts on a fixed calendar: eruptions start at play time 300 seconds and every 180 seconds after. Each eruption lasts 40 seconds, during which the vent tile gains 1 lava depth unit every 2 seconds (slower than water's every-0.5-second spring).
- Lava moves by the same rules as water — downhill to the lowest strictly-lower neighbor surface, same North > East > South > West tie-break, ponding and spill-over — but only 1 unit per tile per tick, and it ticks every 1 second. Lava glows orange, lights nearby terrain, and scorches tiles it crosses.
- Lava never mixes with water at a distance; the interaction is only on contact, below.

## Obsidian forging

- Whenever a tile holds lava and an orthogonal neighbor holds water (both depth ≥ 1), both tiles convert at the next lava tick: on each of the two tiles, remove all lava and all water, raise the terrain height by 1 (clamped at 8), and mark the tile as obsidian — glossy black stepped stone with faint cracks of cooling glow.
- Obsidian is ordinary terrain afterward: water flows over it by standard rules, sprites walk it by standard step rules, and it can be sculpted (it is not heartstone) — sculpting an obsidian tile keeps its obsidian look.
- A hiss of steam and a white puff must mark every conversion.

## Fire consequences

- A sprite on a tile with lava depth ≥ 1 is lost instantly ("SPRITE LOST" banner, as with drowning). Lava-covered tiles count as impassable for pathfinding while lava depth ≥ 1.
- A plot tile touched by lava (depth ≥ 1) wilts its plot immediately; a waterwheel tile touched by lava destroys that wheel visibly (charred frame, wheel stops forever until R).

## Duty of the gardener

No sprite may ever be stranded with no walkable path to its home. Lava closing a route counts exactly like water or cliffs: the refusal rule and live re-routing must treat lava-covered tiles as impassable.

## The vault

- On the crater's far rim stands a sealed stone vault door across a 3-level-deep scorched gorge. A band of heartstone lines the gorge floor, so sculpting can never bridge it, and the gorge floor is searing bedrock: golem and sprites treat every gorge-floor tile as impassable (stepping onto it is refused like a cliff) unless that tile has been converted to obsidian. The only way across is forged: cool lava with routed water so obsidian conversions build crossable steps. When the golem reaches the vault door tile, it opens and shows a "VAULT OF THE FIRST GARDEN" banner.

## Task — Firebreak

Across one full eruption: no sprite lost, no plot wilted by lava, both wheels surviving, and at least 6 obsidian tiles forged. On success show a "FIREBREAK" banner.

## HUD additions

Add: eruption state with countdown, obsidian tiles forged count, and wheels surviving count.

## State export

Extend `window.__arena_state` with `lava` (list of `[x, z, depth]`), `obsidian` (list of tile coordinates), `eruption` (state, countdown), and `vaultOpened`. Append the gorge heartstone band tiles to the existing `heartstones` export.

The world, timings, and simulation must remain identical on every load. Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file. Never use `Math.random()` or any other source of randomness anywhere in the game.
