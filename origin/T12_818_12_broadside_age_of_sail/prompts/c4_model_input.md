# Broadside — C4 Model Input

## Task

Continue developing the current **Broadside** `index.html`. Do not rebuild a different game. Unless changed below, preserve the existing sea and islets, wind model, sailing and tacking, broadside gunnery and projectiles, located damage, ammunition types, crew tempo, repairs, the two-ship enemy squadron, boarding and capture, the weather gauge with drifting gunsmoke, battle log, HUD, states, and the R reset.

Keep the existing local classic Three.js runtime and keep `index.html` directly runnable by double-clicking through `file://`, with the complete game in this single file.

This round changes the laws of the battle. Read carefully — some existing rules are modified precisely, and one system is removed.

### Wind Becomes Alive

The fixed wind is upgraded to a **deterministic wind schedule**: the wind direction rotates on a fixed timetable — every `45` seconds it veers `30°` clockwise, with a smooth `5`-second transition rather than a jump. The HUD compass and the airborne wind streaks must track it continuously. Everything already driven by wind must respond: the speed curve, both no-go zones, luffing, drifting smoke, and every AI's maneuvering — an AI holding the weather gauge must give it up or fight to keep it as the wind veers. The schedule is identical on every run.

### Remove Grape Shot — Replace With Double Shot

Grape shot is removed. Pressing `3` must no longer load or fire grape; no grape behavior, spread projectiles, or crew-sweeping shot may remain reachable. Boarding preparation changes accordingly: crew casualties before a boarding action now come only from cannon fire striking the deck area (round shot and chain shot cause modest crew losses when they hit the hull's upper works or bring down masts and spars).

In its place, `3` now loads **double shot**: two balls per gun, devastating hull damage but with visibly shorter range and greater arc drop — a close-range finisher. Double shot cannot damage masts (it flies too low and heavy) and is wasted at long range, falling short with tall splashes.

### Precision Tuning

Three exact adjustments — change these and nothing else about the systems they live in:

1. Port and starboard reload times are no longer equal: the starboard battery reloads in `8` seconds as before, the port battery in `10` — the crew's best gun captains stand to starboard. Both still scale with crew losses, from these new bases.
2. The boarding lock-on window tightens: a fourth condition is added to the existing three — the relative speed of the two hulls must be under `1.5` world units per second — so gliding past at speed can no longer trigger the prompt. The three existing conditions are unchanged.
3. Jury-rigged masts (repairs) now restore two-thirds effectiveness instead of half.

### Islet Grounding

The islets grow teeth: sailing into the shallow ring visible around each islet **grounds** the ship — it stops, takes `10` hull damage, and is stuck until the crew hauls it off (the `F` repair menu gains a third option, `3: refloat`, taking `8` uninterrupted seconds at the base rate; while the wind blows from the islet toward open water, refloat progress runs at double rate and completes in `4` seconds). Grounded ships cannot fire and are helpless targets. AI ships must respect the shallows in their pathing — with the veering wind, a lee shore (wind blowing toward an islet) becomes genuinely dangerous for them and they must keep sea room.

### Regression

Everything else keeps working through the wind schedule: sailing and tacking for all three hulls, located damage, chain and round and the new double shot with reload-restart on switching, crew tempo, repairs and interruptions, boarding and capture with the tightened window, weather gauge and smoke under a moving wind, battle log, HUD completeness, Ready / Battle Over / R reset (R restores the wind schedule to its start), full determinism.

Keep all in-game interface text in English.

## Output

Continue in `./index.html` in the current working directory, keeping the complete game in this single HTML file, directly runnable via `file://`. Never use `Math.random()` or any other source of randomness anywhere in the game.
