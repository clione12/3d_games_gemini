# Emberwing Hunt — C2 Model Input

## Task

Continue developing the current **Emberwing Hunt** `index.html`. Do not rebuild a different game. Unless changed below, preserve the existing volcanic crater hunting ground, the segmented articulated hunter with cloak and hand-held sword, the free and lock-on camera modes, WASD/Shift movement, the three-hit light combo with heavy finisher, the dodge roll with invincibility frames, the stamina system, the three patrolling Ash Crawlers with pounce-bite and skeletal remains, the HUD, the Ready/Enter/SLAIN/R flow, determinism, and the `window.__arena_state` export.

Keep the existing local classic Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

`index.html` must remain directly runnable by double-clicking it through `file://`, and the complete game must stay in this single `index.html`.

This round arms the hunter with three mana-driven active skills, gives every hit readable feedback, and fills the crater with two new enemy species.

### Mana and Three Active Skills

Add a `100` mana bar under the stamina bar. Mana regenerates at `8` per second at all times. Each skill has its own cooldown, shown as three labeled HUD icons that visibly fill or count down while unavailable. Pressing a skill key on cooldown or with insufficient mana does nothing except a brief "Not ready" flash on that icon.

- `1` — **Flame Cleave**: costs `30` mana, `6`-second cooldown. A sweeping burning slash hits every enemy within a `4`-unit radius in front for `22` damage, with a visible arc of fire; the arc's visible edge and its damage edge must agree exactly — enemies outside the visible arc must not be hit.
- `2` — **Shadow Dash**: costs `25` mana, `8`-second cooldown. The hunter dashes `8` units forward in the current facing (or toward the lock-on target), passing through enemies, dealing `15` damage to each enemy passed through, leaving a brief afterimage trail. The dash grants invincibility frames for its full duration.
- `3` — **Dragonbrand Sigil**: costs `40` mana, `12`-second cooldown. Places a glowing sigil circle of radius `3` on the ground at the hunter's position. It lasts `6` seconds and burns enemies standing inside it for `6` damage per second, ticking once per second. The circle's visible edge and its damage edge must agree exactly.

### Skill Animation, Recovery, and Interrupts

Each skill has a distinct cast animation with wind-up and recovery: during recovery (about `0.4` seconds after the active part) the hunter cannot start another attack or skill. Rolling cancels recovery immediately — the queued recovery is discarded. Taking a hit during a skill's wind-up interrupts the cast: the skill does not fire, its mana is not spent, and its cooldown does not start. Light and heavy attacks keep their existing chain rules and cannot be started during a skill's active phase.

### Damage Numbers and Hit Feedback

Every instance of damage to an enemy spawns a floating damage number at the impact point that drifts up and fades within about `1` second, showing the exact amount. Skill damage numbers are visually distinct from basic-attack numbers (e.g. a different color). The struck enemy flashes briefly and is pushed back slightly in the direction of the blow; sigil ticks flash without pushback. When the hunter takes damage, the screen edge pulses red briefly and the hunter plays a visible flinch. Damage numbers must match the actual amounts (`8/10/14/18/25` for the combo chain, `22`, `15`, `6` per tick for skills).

### Two New Enemy Species

Keep the three Ash Crawlers, and add at fixed deterministic positions:

- `2` **Cinder Lancers**: upright humanoid-shaped ember creatures with recognizable head, torso, and limbs, `60` HP. A lancer keeps `8`–`14` units of distance, and every `3` seconds throws an obsidian spear in a straight line at the hunter's position at the moment of the throw, dealing `15` damage on contact. The spear is a visible projectile that can be sidestepped or roll-dodged; it sticks into the ground where it lands and disappears after `3` seconds. If the hunter closes within `4` units, the lancer performs a slower melee jab for `10` damage instead.
- `2` **Bloatspores**: round, swollen fungal walkers, `25` HP. A bloatspore slowly homes toward the hunter; when within `3` units it stops, inflates, and displays a clearly visible expanding ground warning circle for `1.5` seconds, then explodes, dealing `30` damage to the hunter if inside the circle at detonation — and `30` to any enemy inside it too. Killing it before detonation triggers a smaller instant explosion of radius `1.5` for `15` damage. The warning circle's visible edge and its damage edge must agree exactly.

All enemies use the shared damage, HP-bar, damage-number, flinch, and death rules. Dead lancers and bloatspores leave distinct remains like crawlers. "Grounds Cleared" now requires all seven enemies dead.

### HUD, Export, and Reset

The Ready screen lists the three skills with their keys, costs, and cooldowns. Extend `window.__arena_state` with `mana`, a `skills` object of `{ready, cooldownRemaining}` per skill, and the new enemy types in the `enemies` array. `R` additionally resets mana, cooldowns, sigils, projectiles, and warning circles. Absent player interference, every reload and reset must reproduce the same enemy placement and behavior. Never use `Math.random()` or any other source of randomness anywhere in the game.

Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file.
