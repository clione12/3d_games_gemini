# Broadside — C3 Model Input

## Task

Continue developing the current **Broadside** `index.html`. Do not rebuild a different game. Unless changed below, preserve the existing sea, wind model with no-go zone and tacking, sail steps, speed-dependent turning, broadside arcs and projectiles, located damage (waterline flooding, masts, guns), ammunition types with reload interaction, crew-driven tempo, repairs with trade-offs, purposeful enemy AI, HUD, states, and the R reset.

Keep the existing local classic Three.js runtime and keep `index.html` directly runnable by double-clicking through `file://`, with the complete game in this single file.

This round expands the battle into a running engagement: a second enemy, boarding, and the weather gauge.

### Two-Ship Enemy Squadron

Replace the single enemy with a squadron of two: the existing enemy frigate and a smaller, faster **sloop**. The sloop must read as its own class of ship, not a shrunken frigate: a low sleek hull, a single raked mast with a large fore-and-aft sail, a short bowsprit, and a small crew visible on deck; its sail must billow and luff by the same visual rules as the frigate's. The sloop has `60` hull, `20` crew, and light guns (weaker broadsides, `6`-second reloads), but it points closer to the wind — its no-go zone is only about `30°` — and it accelerates faster. The two enemies must fight as a pair: the frigate seeks broadside duels while the sloop uses its pointing advantage to work upwind of you and harass from angles the frigate cannot reach. Sinking both wins the battle.

Both enemies use the full located-damage, crew, ammunition, and repair systems. The HUD tracks hull and crew for all three ships.

### Boarding

Boarding becomes possible only when all three hold: heading difference under `20` degrees, hull-to-hull gap under `6` world units, and both ships below `30%` of their top speed:

- A `Board` prompt appears when the conditions hold for either you or an enemy. `B` throws grappling hooks: both ships lock together, sails luff, and a deck fight begins.
- The deck fight resolves over about `10` seconds with crew figures visibly crossing and fighting: the side with more crew at lock-on wins the fight, taking casualties in proportion to how close the odds were. If boarding strengths are exactly equal at lock-on, the defender wins. Grape shot fired before boarding is therefore the natural preparation.
- Winning a boarding action against a ship **captures** it instead of sinking it: the enemy flag comes down, the ship strikes its colors and drifts, and it counts as defeated. Capturing the frigate or sloop this way ends that ship's part in the battle.
- Enemies may also board **you** if you let a stronger crew come alongside: losing the deck fight on your own ship is instant Defeat.
- While locked, neither ship can sail or fire broadsides; if the fight is somehow interrupted (the prompt conditions were broken during lock-on), ships separate and resume sailing.

### The Weather Gauge

Holding the upwind position must now confer its historical advantages, arising from systems that already exist rather than as a bolted-on bonus:

- The upwind ship dictates engagement range: sailing downwind toward the enemy is fast (existing speed curve), while the downwind ship struggles to close against the wind (existing no-go zone). Verify these emerge correctly from the wind model with three ships in play.
- Additionally, gunsmoke now drifts with the wind: broadsides leave lingering smoke clouds that blow downwind and briefly obscure the downwind ship's line of sight — inside smoke, an AI ship holds fire because it cannot see, and the player's aim arc indicator dims to show degraded visibility.

### Battle Presentation

- Damage states must read at a glance: flooding ships ride lower, dismasted ships trail wreckage, captured ships fly no flag.
- A minimal battle log in a corner of the HUD records timestamped events (`Enemy frigate: mainmast down`, `Sloop boarded and captured`, ...), latest four visible.

### Regression

Everything from C1–C2 keeps working with three ships: wind sailing and tacking for all hulls with their respective no-go zones, located damage, ammunition switching with reload restart, crew tempo, repairs with interruption, AI purpose (now coordinated as a pair), Ready / Battle Over / R reset restoring all three ships, full determinism.

Keep all in-game interface text in English.

## Output

Continue in `./index.html` in the current working directory, keeping the complete game in this single HTML file, directly runnable via `file://`. Never use `Math.random()` or any other source of randomness anywhere in the game.
