# Terra Golem — C4 Model Input

## Task

Continue developing the current `index.html`. Do not rebuild a different game. Unless changed below, preserve the existing 48×48 stepped terrain grid, the deterministic water simulation with flow rates and the split-halves rule, both waterwheels and mill lamps, the three bloomable plots, the five sprites with their 120-second day, walkability rules, live re-routing, the stranding refusal, the flooding panic rule, all existing tasks and banners, the golem, camera, Ready screen, HUD, R reset, and `window.__arena_state`.

Keep the existing local classic Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

`index.html` must remain directly runnable by double-clicking it through `file://`, and the complete game must stay in this single `index.html`, with no network requests.

This round the golem's magic is metered: sculpting now draws on a mana pool, and the island's bones push back.

## Mana pool

- Add a mana pool of 100 points, shown as a rune-styled bar in the HUD. Every sculpt cast (raise or lower) costs exactly 20 mana, deducted the moment the wind-up completes and the tile changes.
- Mana regenerates at 5 points per second whenever the golem is not mid-wind-up, capped at 100.
- The old unmetered sculpting is gone entirely: with less than 20 mana, pressing Q or E produces no wind-up and no terrain change — instead the mana bar flashes red, the golem's runes flicker dark, and a dull "fizzle" sound plays. There must be no input, buffer, or state through which a cast resolves without paying 20 mana.

## Cast pacing

- CHANGE the sculpt wind-up from 0.5 seconds to 1.2 seconds. The lifting/palm-press gesture must stretch to fill the new duration.
- Rapid chained sculpting is removed: after each completed cast the golem enters a 0.8-second recovery stance during which Q and E are ignored (no queuing, no buffering). Holding a key must not fire again until recovery ends and the key is pressed again. Movement during recovery is still allowed.

## Heartstone tiles

- Mark a fixed set of 14 heartstone tiles: 6 forming the shrine's foundation ring, and two bands of 4 each crossing the two main slopes between the peak and the fields. Heartstone tiles are visibly distinct — darker stone shot through with faint gold veins.
- Heartstone cannot be sculpted: Q or E on a heartstone tile is refused with no wind-up and no mana cost — the tile flashes gold, a deep "thud" sound plays, and a "HEARTSTONE" label pops briefly over it. Heartstone tiles behave normally in every other way: water flows over them by the standard rules and sprites walk them by the standard rules.
- Because the two bands sit across the main slopes, existing channel routes through them must be re-planned around the immovable tiles.

## Duty of the gardener

No sprite may ever be stranded with no walkable path to its home. The existing refusal rule stands, and its check must also account for casts refused by mana or heartstone: a refused cast changes nothing, so it must never trigger a stranding warning by itself.

## Task — Measured Hands

Bloom any one currently un-bloomed plot (if all three plots are already bloomed, press R and re-achieve First Bloom from scratch) under the new mana rules, without the mana bar ever reaching 0. Track the run's minimum mana in the HUD; on success show a "MEASURED HANDS" banner with that minimum.

## HUD additions

Add: the mana bar with a numeric value, a recovery indicator that appears during the 0.8-second recovery, and the run's minimum mana.

## State export

Extend `window.__arena_state` with `mana`, `recoveryRemaining`, `minMana`, and `heartstones` (list of the 14 tile coordinates).

The world, timings, and simulation must remain identical on every load. Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file. Never use `Math.random()` or any other source of randomness anywhere in the game.
