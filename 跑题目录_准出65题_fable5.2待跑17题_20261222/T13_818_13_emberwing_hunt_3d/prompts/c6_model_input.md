# Emberwing Hunt — C6 Model Input

## Task

Continue developing the current **Emberwing Hunt** `index.html`. Do not rebuild a different game. Unless changed below, preserve the existing volcanic crater, the segmented articulated hunter, both camera modes and lock-on, the rebalanced combo and stamina-gated roll, the three skills with interrupts and recovery-cancel, damage numbers, the yellow/red flash system, block, guard break, parry and riposte, the two enemy camps with group aggro, the Emberwing Whelp boss with its three-attack rotation, wing-break rules, enrage threshold, boss bar, "QUARRY SLAIN", the HUD, Ready/Enter/SLAIN/R, determinism, and the `window.__arena_state` export.

Keep the existing local classic Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

`index.html` must remain directly runnable by double-clicking it through `file://`, and the complete game must stay in this single `index.html`.

This round completes the boss: at half health the whelp transforms the arena, and death stops ending the run — the hunter rises again at the campfire while the world resets.

### Phase Transition at 50%

When the whelp's HP first drops to `250` or below, combat pauses for a scripted transition of about `3` seconds: the whelp is invulnerable, screams skyward, slams the ground, and the arena changes (below). During the transition the hunter can move but deals no damage to the boss. The transition happens exactly once per fight and takes priority over enrage visuals if both are active. After it, the fight resumes with the phase-two abilities added on top of the existing rotation.

### Phase Two: Molten Pools Reshape the Ground

The ground-slam opens `3` molten pools at fixed positions — glowing lava areas with visible raised edges. Pools are permanent for the rest of the fight:

- The hunter standing in a pool takes `8` damage per second, ticking every half second, with the existing damage feedback. Rolling through a pool still applies at most one tick.
- Molten pools are impassable to Ash Crawlers and Bloatspores — any live one, camp or summoned, must visibly path around pools, never through them. Cinder Lancer spears fly over pools normally.
- The whelp never stands in a pool.
- The pools' visible edges and their damage/steering edges must agree exactly.

In phase two the whelp adds one new attack to its rotation, **Magma Spit** — *no flash, area telegraph*: it spits `3` molten globs in a fixed spread at the hunter's area; each glob shows a ground landing circle for `1` second before impact, dealing `18` damage inside a `2`-unit radius on landing. Globs leave brief scorch marks but no new pools.

### Phase Two: Summoning the Nest

When its HP first drops below `180`, the whelp screeches and summons `1` Ash Crawler and `1` Bloatspore that crawl out of the dragon-nest ribcage at fixed spots. Summoned enemies use all their species' existing rules (yellow pounce, parry, remains; warning circle, explosion) and count toward nothing else — "Grounds Cleared" still refers only to the six original camp enemies. The summon happens exactly once per fight, at deterministic positions.

### Execution Finisher

When the whelp's HP drops to `25` or below, it collapses into a struggling downed state instead of dying, with a glowing prompt above it. Pressing `J` within `2` units triggers an **execution cinematic**: the camera moves in close, the hunter drives the sword into the whelp's neck in a scripted animation of about `2.5` seconds during which the hunter is invincible, and the boss dies with the existing "QUARRY SLAIN" flow. If the hunter does not execute within `10` seconds, the whelp dies on its own with the normal collapse and no cinematic. Damage dealt while it is downed is ignored — only the execution or the timeout ends it. With the numbers above, the complete two-phase fight must remain genuinely winnable by a competent player using the parries, rolls, wing breaks, and skills this game teaches.

### Death and Rebirth at the Campfire

Replace the permanent SLAIN freeze with a full death-respawn loop:

- On death, show the **SLAIN** banner for `2` seconds, then fade out and respawn the hunter at the stone campfire with full HP, stamina, and mana, and all skill cooldowns cleared.
- Respawning resets the world's combat state: all six camp enemies are restored alive at their camp positions (summoned enemies are removed), and the boss — if the fight had started — returns to its dormant perched state with full HP, both wings intact, phase one, no molten pools, and no enrage. Remains and scorch marks from before death are cleared.
- A death counter in the HUD counts total deaths this session; it survives respawns and resets only on `R`.
- `R` keeps its full reset-to-Ready behavior, and now also clears the death counter, pools, summons, and any downed or transition state.

### HUD, Export, and Regression

The boss bar gains a visible phase marker at the `250` midpoint. The Ready screen mentions the campfire respawn. Extend `window.__arena_state.boss` with `phase: 1 | 2`, `pools`, `summonDone`, and `downed`; add a top-level `deaths` counter. Everything — transition, pools, spit patterns, summon spots, execution, respawn — remains deterministic. Never use `Math.random()` or any other source of randomness anywhere in the game.

Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file.
