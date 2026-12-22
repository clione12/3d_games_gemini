# Jade Blade — C5 Model Input

## Task

Continue developing the current **Jade Blade** `index.html`. Do not rebuild a different game. Unless changed below, preserve the existing moonlit courtyard scene, the swordsman model and poses, movement and sprint, the mid-air leap restored only by landing or bamboo kick-off, the aerial dive slash, the retuned three-hit light chain, the charged sweep, the dash thrust, the combo cancel rules, block, parry with slow-motion riposte, guard break, inner energy with streak-tiered regeneration, the kill streak with decay and damage penalty, the pack AI with ring positions and attack tokens, sabre grunts, spearmen, archers, the five-wave gauntlet with its exact compositions, HP and HUD, Ready/Victory/Defeat/R reset, determinism, and the `window.__arena_state` export.

Keep the existing local classic Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

`index.html` must remain directly runnable by double-clicking it through `file://`, and the complete game must stay in this single `index.html`.

This round arms the swordsman with an ultimate art, introduces an elite bandit who punishes predictable swordplay, and makes the courtyard itself a weapon.

### Ultimate Art: Sword Storm

Add an ultimate gauge from `0` to `100`, shown as its own distinct bar. Every attack that connects with an enemy adds charge: `4` per light-chain hit, `8` per sweep target hit, `6` per dash target hit, `6` per dive slash target hit, `10` per riposte. The gain is multiplied by the kill-streak tier: `×1` below streak `3`, `×1.5` at streak `3` or higher, `×2` at streak `6` or higher. The gauge does not decay and persists between waves.

At `100`, the bar visibly glows and pressing `U` unleashes **Sword Storm**: time slows to about `0.3×` for a `1.2`-second flourish while rings of glowing sword-qi blades sweep outward from the swordsman to a radius of `9` units, striking every enemy in range for `40` damage and knocking survivors down. The blades must be visible traveling projectiles or arcs, not an instant invisible effect. The gauge then returns to `0`. Pressing `U` below full charge does nothing. `R` resets the gauge to `0`.

### Elite Bandit: Brocade Blade

Add an elite enemy type, the **Brocade Blade**: a taller, richly dressed swordsman with an ornate blade and a clearly elite silhouette, `120` HP, appearing at fixed points in the schedule — one joins wave 3 and one joins wave 5, in addition to the existing compositions.

The Brocade Blade's defining skill: he reads the light chain. Whenever the player's third light-chain hit would strike him, he parries it instead — a visible deflect flash, no damage taken, and an instant counter slash for `15` damage that the player must block, parry, or move away from. The first and second light-chain hits strike him normally. His parry only answers the chain's third hit; charged sweeps of any level, dash thrusts, dive slashes, ripostes, and Sword Storm all hit him normally — so the player must break rhythm and vary their offense rather than mashing the chain. He fights inside the melee ring using the existing attack-token system, with his own two-slash melee combo: telegraph `0.5` seconds, two slashes of `12` damage each.

### Destructible Bamboo

Make the bamboo stalks nearest the courtyard interactable: a charged sweep of level 1 or higher that reaches a bamboo stalk cuts it — the stalk visibly topples in the direction away from the swing and falls to the ground. Any enemy struck by the falling stalk takes `20` damage and is knocked down. The fallen stalk remains on the ground as scenery for the rest of the run. Once cut, a stalk no longer supports the bamboo kick-off, and its collision matches its new fallen shape — visible seams and collision seams must agree. Cut at least the ring of stalks bordering the courtyard edge; distant backdrop groves may stay static.

### Breakable Lanterns

Make the hanging red lanterns breakable by any player attack or by Sword Storm: a struck lantern shatters and drops a patch of flame about `2` units across that burns on the ground for `4` seconds. Any enemy standing in the flame takes `5` damage per second; the player takes the same — fire does not choose sides. The flame patch gives off visible light while it burns. Broken lanterns stay broken for the rest of the run, and their light contribution disappears with them. Lantern positions are fixed, so which fights can exploit them is a matter of arena knowledge, not luck.

### HUD, State Export, and Reset

The HUD adds the ultimate gauge with a full-charge glow and shows the elite's name and health bar above him. The Ready screen's control list adds `U` for Sword Storm. Extend `window.__arena_state` with `{ ult }` in the player section, include elites in the enemies array with `type: "elite"`, and add counts `{ bambooCut, lanternsBroken }`. `R` restores all bamboo, all lanterns, the ultimate gauge, and elite spawns to their initial state. Every reload and reset must reproduce identical waves, elite timing, and AI behavior. Never use `Math.random()` or any other source of randomness anywhere in the game.

Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file.
