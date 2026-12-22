# Broadside — C5 Model Input

## Task

Continue developing the current **Broadside** `index.html`. Do not rebuild a different game. Unless changed below, preserve the existing sea and shallows, the deterministic veering wind schedule, sailing and tacking, asymmetric-reload gunnery, located damage, chain / round / double shot, crew tempo, repairs including refloating, the enemy squadron, boarding with the tightened window, weather gauge and smoke, grounding, battle log, HUD, states, and the R reset.

Keep the existing local classic Three.js runtime and keep `index.html` directly runnable by double-clicking through `file://`, with the complete game in this single file.

This final round turns the battle into a fleet action with command, fire, and a fighting retreat — everything must integrate with the living wind and every system already built.

### Your Own Consort

You gain a consort: a friendly sloop (same class as the enemy sloop — `60` hull, `20` crew, `30°` no-go zone) sails with you under AI control, obeying orders. `T` cycles her standing order, shown in the HUD:

- **Follow**: keep station off your quarter, matching your sail setting.
- **Engage**: attack the nearest enemy with her own judgment, using the same wind, ammunition, and damage rules as everyone else.
- **Harass**: work upwind of the enemy frigate specifically, forcing it to split attention.

Your consort can be damaged, boarded, captured, or sunk by the enemies under exactly the same rules that govern every other ship. If she is captured, the enemy sails her against you — crew and all remaining systems included.

### Fire

Cannon hits can now start fires, judged from real events, not chance: a broadside striking a ship within `5` seconds after that ship fired its own guns (its powder handling is exposed) ignites a deck fire. Fire is a located-damage state with teeth:

- A burning ship takes continuous crew losses and small hull damage, and its reloads pause entirely while the fire burns.
- Fire spreads with time: unextinguished for `12` seconds, it grows (larger flames, faster losses); at `24` seconds it reaches the magazine and the ship **explodes** — instant destruction with debris, distinct from sinking.
- Extinguishing is a new repair option — the `F` repair menu gains a fourth option, `4: fight fire` — taking `6` uninterrupted seconds; the crew figures must visibly form a bucket line. While fighting fire, all other repair progress pauses.
- Smoke from a burning ship joins the drifting-smoke system, blowing downwind and obscuring sight like gunsmoke.

AI ships must fight fires with the same priorities, and must exploit the powder-handling window — preferring to fire at an enemy that has just fired.

### Striking the Colors and the Fighting Retreat

Ships no longer always fight to the death:

- Any AI ship reduced below `25%` hull **and** below `50%` crew strikes its colors: the flag comes down, it ceases fire, and it counts as defeated — the same presentation as a captured ship. Boarding a struck ship is no longer necessary.
- The enemy frigate, before striking, attempts a fighting retreat if badly damaged while the wind favors escape: it turns downwind (its fastest point of sail), sets full sail, and runs, firing its stern-facing arcs — none — so it must yaw periodically to fire a broadside and then resume running. Catching a runner requires the chain-shot / mast-damage tools built in earlier rounds. If the runner reaches the sea boundary of the play area, it escapes: the battle ends in partial victory with the escape noted.

### Victory, Statistics, and the Whole Battle

Battle Over now distinguishes outcomes: `Victory` (all enemies sunk, captured, struck, or exploded), `Partial Victory` (an enemy escaped), `Defeat` (your frigate lost or boarded). The final screen shows a statistics panel counted live during play: broadsides fired per ship, hits by shot type, masts downed, fires started and extinguished, boarding actions won, and the outcome of every ship (sunk / captured / struck / exploded / escaped). Statistics must survive the whole battle accurately, including your consort's actions.

### Battle Balance

The fleet action must remain balanced and readable: the veering wind periodically redistributes advantage; no single tool (double shot, fire, boarding, harassment) wins alone; a full battle should see the weather gauge change hands and both fleets forced into repairs. You choose the exact sailing speeds and turn rates, with the goal that a full engagement lasts 2–4 minutes and is genuinely winnable using the wind tactics this game teaches.

### Regression

Every previous rule remains in force and observable with four ships and fire in play: the wind schedule driving all no-go zones and smoke, asymmetric reloads scaling with crew, located damage and its HUD, shot-type rules including double shot's limits, repair trade-offs and interruptions, boarding geometry and speed threshold, grounding and refloating with lee-shore danger, the battle log, determinism across reloads, Ready / Battle Over / R reset restoring all four ships and the wind schedule.

Keep all in-game interface text in English.

## Output

Continue in `./index.html` in the current working directory, keeping the complete game in this single HTML file, directly runnable via `file://`. Never use `Math.random()` or any other source of randomness anywhere in the game.
