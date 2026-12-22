# Terra Golem — C5 Model Input

## Task

Continue developing the current `index.html`. Do not rebuild a different game. Unless changed below, preserve the existing 48×48 terrain grid, the deterministic water simulation with flow rates, both waterwheels and mills, the bloomable plots, the five sprites with schedule, walkability, live re-routing, stranding refusal and flood panic, the mana pool with 20-per-cast cost, 5-per-second regen, 1.2-second wind-up and 0.8-second recovery, the 14 heartstone tiles and their refusal, all tasks and banners, the golem, camera, Ready screen, HUD, R reset, and `window.__arena_state`.

Keep the existing local classic Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

`index.html` must remain directly runnable by double-clicking it through `file://`, and the complete game must stay in this single `index.html`, with no network requests.

This round the sky turns: the wet season arrives on a fixed calendar, and the island must be engineered to survive it.

## Rain calendar

- Rain runs on a fixed repeating 180-second cycle shown in the HUD: 120 seconds clear, then 60 seconds of storm. A countdown to the next state change is always visible.
- During a storm: the sky darkens, straight rain streaks fall, and the water simulation gains storm inflow — every tick, in addition to the spring's 1 unit, 1 depth unit is added to each of 6 fixed storm-drain tiles: 3 along the peak's east shoulder and 3 along its south shoulder (fixed coordinates, visibly marked by darker cloud columns above them). When the storm ends, inflow reverts to the spring alone and floodwater drains by the normal rules.
- The first storm of a session must arrive exactly at 120 seconds of play, every run.

## Flood consequences

- Bloomed plots can drown: if any tile of a bloomed plot holds water depth ≥ 2 continuously for 10 seconds, that plot visibly wilts back to withered and its bloom must be re-earned by the standard 10-second watering rule.
- The sprite flood rules from before apply unchanged during storms — panic climbing, and loss after 10 seconds with nowhere to climb.
- The hamlet ledge is deliberately in the south storm path: without player-built defenses, storm water reaches the huts. Dikes are just terrain — chains of raised tiles — and a good spillway is just a carved channel that leads storm water to the island rim, where the existing edge waterfalls carry it off.

## Storm forecast marks

- During clear weather, the 6 storm-drain tiles keep a faint dark shimmer so the player can plan dikes and spillways in advance.

## Duty of the gardener

No sprite may ever be stranded with no walkable path to its home. The refusal rule stands; note that storm water can itself close paths (depth ≥ 2 is impassable), so the player must leave high routes home.

## Task — Dry Season's Work

Survive two consecutive full storms such that, across both storms and the clear time between them: no sprite is lost, no bloomed plot wilts, and at least one waterwheel holds speed 2 for 10 continuous seconds during each storm (storm water is extra flow — put it to work). On success show a "WEATHERED THE WET" banner.

## HUD additions

Add: the weather state (CLEAR / STORM) with countdown, storms survived counter, and a wilt warning icon that appears on any bloomed plot tile currently at depth ≥ 2.

## State export

Extend `window.__arena_state` with `weather` (state, cycleTime, stormsSurvived), `stormDrains` (the 6 tile coordinates), and per-plot `wiltTimer` progress.

The world, timings, and simulation must remain identical on every load. Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file. Never use `Math.random()` or any other source of randomness anywhere in the game.
