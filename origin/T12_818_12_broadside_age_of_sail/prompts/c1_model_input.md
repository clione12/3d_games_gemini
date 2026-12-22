# Broadside — C1 Model Input

## Task

Create a polished age-of-sail naval combat game called **Broadside** using Three.js.

Use the shared classic local Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

Keep the complete game in a single `index.html`, directly runnable by double-clicking through `file://`.

### Sea, Ships, and Camera

Use a cohesive, painterly, golden-hour age-of-sail art direction throughout. Set the battle on open sea: animated water with rolling waves and sun glints, a hazy horizon, a warm sky with low sun and drifting clouds, circling seabirds, and exactly `3` rocky islets at fixed positions with grass tops and foam rings at the waterline. The exact layout, colors, and decorative geometry are up to you. Ships visibly roll and pitch in sync with the waves, and every ship leaves a spreading white wake.

The player commands a square-rigged frigate that reads as a real sailing ship, not a box with poles: a shaped hull about `30` world units long with a raised stern cabin and windows, a bowsprit, three masts carrying yards and sails, visible rigging lines from masts to deck and hull, a national ensign at the stern, and `6` gunports with visible cannon muzzles along each side. Sails are curved surfaces that visibly billow when drawing and flap loosely when luffing; the ensign and any pennants stream **downwind** — the flags are honest wind indicators. One enemy frigate with a clearly different hull color and its own flag sails the same sea. All ships, sails, and decorations must be real 3D objects keeping three-dimensional structure from any viewing angle — never flat images standing in for models.

An elevated chase camera behind and above your ship follows heading changes smoothly, easing through turns without snapping, never clipping through sails, masts, or waves. `V` toggles a top-down tactical view of both ships, islets, and wind; toggling back returns smoothly.

### Wind and Sailing

Sailing must be modeled honestly:

- A global wind blows from a fixed initial direction, shown by a HUD compass arrow and streaming air streaks.
- Ship speed depends on the angle between heading and wind: fastest on a broad reach (wind from the rear quarter), slower straight downwind, slower still with wind abeam, and **unable to make way in the no-go zone** — within about `40°` of directly into the wind the ship stalls, loses steerage, and drifts, sails visibly luffing.
- `W` / `S` raise / shorten sail in three visible steps (full, half, bare poles) scaling speed accordingly; `A` / `D` turn the ship with a wide, speed-dependent turning circle — fast ships turn wide, slow ships tighter but sluggishly, stalled ships barely answer the helm.
- Tacking through the no-go zone must be possible but costly: the ship needs enough entry speed to carry through, otherwise it sticks head-to-wind and must fall off to reaccelerate.

You choose the exact sailing speeds and turn rates, with the goal that a full engagement lasts 2–4 minutes and is genuinely winnable using the wind tactics this game teaches.

### Broadside Gunnery

Guns fire in fixed broadside arcs to port and starboard only — never ahead or astern:

- `Q` fires the port broadside, `E` the starboard. Each broadside fires all `6` guns on that side with a visible ripple of muzzle smoke and flame, then that side reloads for `8` seconds with a visible per-side reload bar.
- Cannonballs are real projectiles with gravity and travel time: arcing over the sea, splashing on miss, striking with impact effects on hit. Range is limited; firing beyond range only splashes short of the target.
- A hit is judged by actual projectile contact with the target's hull or masts, not by distance formulas.
- You aim by steering the enemy into a broadside arc — show a subtle arc indicator on the water on each side when guns are ready.

Both ships have `100` hull; each ball that hits removes `5` (a full `6`-ball broadside costs `30`). At `0` hull the ship sinks, settling visibly bow- or stern-first, and the battle ends.

### Enemy AI

The enemy frigate sails by the same wind rules — the same speed curve, no-go zone, and turning behavior. It maneuvers to bring its broadsides to bear, fires when you are in arc and range, avoids the no-go zone and islets, and tacks or wears to cross the wind. Absent player interference, its course and decisions are identical on every load; when interfered with, it recovers by fixed, deterministic rules.

### Battle Flow, HUD, and Reset

Open in a fully frozen Ready state with the English title, controls, and **"Press Enter to Start"**. The English HUD shows heading, wind compass, speed in knots, sail setting, both hulls, and both reload bars.

Enter starts the battle. When either ship sinks, show Battle Over with `Victory` or `Defeat` and freeze. After Battle Over, `R` restores fixed starting positions, full hull, the initial wind, and Ready; every reload and reset reproduces them identically.

Every frame, mirror the game state into a plain read-only object `window.__arena_state` with at least `phase`, `wind_direction`, `player_heading`, `player_speed_knots`, `sail_setting`, `player_hull`, `enemy_hull`, and `reload_port` / `reload_starboard`, kept in sync with the visible game, never a control surface.

Keep all in-game text in English.

## Output

Implement the complete game in `./index.html` in the current working directory. Never use `Math.random()` or any other source of randomness anywhere in the game.
