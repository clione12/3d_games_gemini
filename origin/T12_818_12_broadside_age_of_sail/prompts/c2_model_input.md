# Broadside — C2 Model Input

## Task

Continue developing the current **Broadside** `index.html`. Do not rebuild a different game. Unless changed below, preserve the existing sea and islets, ship models and wakes, chase and tactical cameras, the wind model with the no-go zone and tacking, sail steps and speed-dependent turning, broadside arcs with reload and real projectiles, hull points and sinking, enemy AI sailing by the same rules, HUD, Ready / Battle Over states, and the R reset.

Keep the existing local classic Three.js runtime and keep `index.html` directly runnable by double-clicking through `file://`, with the complete game in this single file.

This round makes damage mean something: where a shot lands now matters as much as whether it lands.

### Located Damage

Divide each ship's damage model into distinct hit locations, judged by where the projectile actually strikes:

- **Hull (waterline)**: hits low on the hull cause flooding — the ship gradually takes on water, shown by the ship riding visibly lower and a `Flooding` HUD warning. Flooding continuously drains `1` hull point per second until repaired (repairs are added below).
- **Masts and rigging**: hits high can bring down a mast section with falling spars and collapsed sail. Each downed mast permanently reduces maximum speed by one third and slows turning. A ship with all masts down is dead in the water — drifting with the wind only.
- **Guns**: hits along the gunport row can knock out individual guns on that side, visibly reducing the number of muzzle flashes and the damage of that side's future broadsides.

The HUD shows a small ship silhouette with the three location groups and their status. The enemy uses the same located-damage model. Extend `window.__arena_state` with each ship's flooding state, per-mast accumulated rig damage, knocked-out guns per side, and crew count.

### Ammunition Types

Add three shot types, selected with `1` / `2` / `3`, applying to the next broadside from either side:

- **Round shot (`1`)**: the default — the existing `5`-damage balls, best against hull, effective at all ranges.
- **Chain shot (`2`)**: flies visibly slower with a shorter range and a tumbling look. Chain shot deals `3×` damage to masts and rigging when it strikes the upper hull or rig zone — any impact above the ship's deck line — and one-third damage to the hull elsewhere (both relative to a round shot ball's `5`). The correct tool for disabling a runner.
- **Grape shot (`3`)**: a spread of small projectiles with short range — it cannot down masts or flood hulls, but sweeps the enemy's crew (introduced below).

The HUD shows the selected shot type and each side's loaded type; changing type applies to the **next** load, not the shot already loaded — switching type during a reload restarts that side's reload.

### Crew

Both ships carry a crew of `40`. Crew numbers now drive the ship's tempo:

- Reload time scales with crew: at full crew, reloads take the existing `8` seconds; losing crew lengthens reloads proportionally (at half crew, about twice as long).
- Sail changes (raising / shortening) become visibly slower as crew falls.
- Grape shot kills crew on hit — a raking sweep across a crowded deck should visibly reduce the enemy's fighting pace.
- Crew appears on deck as simple figures moving to stations when firing and sail-handling; casualties reduce the figures present.

The HUD shows crew counts for both ships.

### Repairs

`F` opens a repair menu with two choices: `1` plug leaks, `2` jury-rig masts. While the repair menu is open, ammunition switching is disabled — keys `1` / `2` select repairs and `F` closes the menu. The crew stops gun and sail work to repair. Plugging leaks stops flooding after `6` seconds of uninterrupted repair; jury-rigging restores a downed mast to half effectiveness after `10` seconds. While repairing, broadsides cannot fire and sail changes pause — repair is a real tactical trade-off. Taking a new hit of the matching type (waterline / mast) interrupts and restarts that repair. The enemy AI must also repair when badly damaged, with the same costs.

### The AI Fights With Purpose

The enemy now chooses tools: chain shot against your masts when you have the speed advantage, round shot against your hull when broadside-to-broadside, grape when close aboard; it repairs when flooding, and it exploits your repair windows by closing in when your guns fall silent. All decisions deterministic and reproducible.

### Regression

Everything from C1 keeps working: the wind model and no-go zone, tacking with entry speed, sail steps, speed-dependent turning, broadside arcs and real projectiles, range limits, islet avoidance, Ready / Battle Over / R reset, determinism. The HUD grows to include locations, shot types, and crew without losing any existing element.

Keep all in-game interface text in English.

## Output

Continue in `./index.html` in the current working directory, keeping the complete game in this single HTML file, directly runnable via `file://`. Never use `Math.random()` or any other source of randomness anywhere in the game.
