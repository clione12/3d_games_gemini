# Jade Blade — C2 Model Input

## Task

Continue developing the current **Jade Blade** `index.html`. Do not rebuild a different game. Unless changed below, preserve the existing moonlit courtyard scene, the segmented swordsman with swaying sash and robe, movement and sprint, the mid-air leap and bamboo kick-off, the aerial dive slash, the three-hit light chain with target snap and hit-stop, sabre grunts with telegraphed swings and encircling approach, the three fixed waves, HP and HUD, Ready/Victory/Defeat/R reset, determinism, and the `window.__arena_state` export.

Keep the existing local classic Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

`index.html` must remain directly runnable by double-clicking it through `file://`, and the complete game must stay in this single `index.html`.

This round widens the swordsman's arsenal — a charged sweep, a dash thrust, and cancel rules — and sends two new bandit types into the courtyard.

### Charged Horizontal Sweep

Hold `K` to charge a sweep, then release to swing the blade in a full `360`-degree circle around the swordsman. While charging, the swordsman holds a readable wind-up pose with the blade drawn back, movement slows to half speed, and a visible charge indicator fills through two levels: level 1 after `0.5` seconds and level 2 after `1.2` seconds. Releasing before level 1 produces a quick weak sweep with radius `2` dealing `10` damage. A level-1 release sweeps radius `3` for `18` damage and staggers grunts. A level-2 release sweeps radius `4` for `28` damage and knocks every grunt it touches off their feet, flung visibly away from the swordsman. The sweep must hit enemies on all sides in one swing. Sweep hits use the same hit-stop feel as the light chain.

### Dash Thrust

Press `L` to dash forward about `6` units in the current movement direction with the blade leading, passing through the enemy group. Every enemy along the dash path takes `15` damage and is knocked aside. The dash lasts about `0.25` seconds and negates melee contact damage only; arrows in flight still hit the player during a dash. After the dash, the swordsman recovers for `0.3` seconds before another dash can start. The dash must visibly carry the swordsman through and past enemies, ending on the far side of the group.

### Combo Cancel Rules

Give the moveset explicit cancel rules:

- Each light-chain hit has a short recovery after its swing. During that recovery, pressing `L` cancels the recovery immediately into the dash thrust; the light chain's `0.6`-second chain window is consumed and the chain restarts afterward.
- During light-chain recovery, holding `K` cancels the recovery into the sweep charge.
- The reverse is not true: the sweep charge and the dash cannot be cancelled by `J`; their animations must complete.
- Landing a dash thrust on at least one enemy lets the next `J` within `0.6` seconds start the light chain directly at the second hit.

The result to aim for: `J J L` flows without a pause between the second slash and the dash, while `L` during a sweep charge does nothing until the sweep resolves.

### New Bandit: Spearman

Add spearman bandits: a distinct silhouette with a long spear held two-handed, taller idle stance, and its own colors. A spearman has `40` HP and attacks with a thrust that reaches about `4` units — clearly longer than a sabre swing — after a `0.7`-second telegraph in which the spear is pulled back. The thrust deals `14` damage along a narrow line. Spearmen prefer to stand slightly outside sabre range and poke into the circle. A spearman's thrust is interrupted if the spearman is staggered or knocked down during the telegraph.

### New Bandit: Archer

Add archer bandits: a distinct silhouette with a bow, `25` HP. Archers stay `10` to `14` units away from the player, repositioning along the courtyard edge rather than approaching, and loose an arrow every `2.5` seconds after a visible draw. Arrows are visible projectiles traveling in a straight line at `18` units per second — a speed the player can sidestep — dealing `8` damage on hit. If the player closes within `4` units, the archer breaks off and runs to reopen the distance before shooting again. Arrows must collide with scenery — bamboo clusters and veranda pillars block them.

### Wave Recomposition

Replace the wave contents with fixed mixed formations: wave 1 — `3` sabre grunts and `1` spearman; wave 2 — `4` sabre grunts, `1` spearman, and `1` archer; wave 3 — `4` sabre grunts, `2` spearmen, and `2` archers. Spawn gates and timing stay fixed and deterministic. All new enemy types show overhead health bars and die with the existing flung-and-fade presentation.

### HUD, State Export, and Reset

Add the charge indicator to the HUD or above the character. Extend `window.__arena_state` enemies entries so `type` distinguishes `sabre`, `spear`, and `archer`, and add `{ charging, chargeLevel, dashing }` for the player. The Ready screen's control list must include the sweep and the dash. `R` must also clear charge and dash state. Every reload and reset must reproduce identical waves and AI behavior. Never use `Math.random()` or any other source of randomness anywhere in the game.

Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file.
