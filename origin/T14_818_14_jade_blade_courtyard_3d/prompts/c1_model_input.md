# Jade Blade — C1 Model Input

## Task

Create a polished third-person 3D wuxia action game called **Jade Blade** using Three.js.

Use the shared classic local Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

Keep the complete game in a single `index.html` in the current directory, directly runnable by double-clicking it through `file://`.

### Courtyard, Atmosphere, and Camera

Set the fight in the open stone courtyard of a manor deep in a bamboo grove on a moonlit night. Include dense bamboo groves ringing the courtyard, glowing red hanging lanterns and low stone lanterns, a wooden veranda with pillars and railings along one side of the courtyard, an arched stone bridge over a small lotus pond, entrance gates on several sides of the courtyard through which enemies arrive, and bamboo leaves drifting down through the air. The exact layout, colors, and geometry are up to you. Contrast cool moonlight with the warm glow of the lanterns, and use a cohesive, moonlit, stylized 3D wuxia art direction throughout. Scenery elements must not interpenetrate each other, and visible seams and collision seams must agree: the player cannot walk through bamboo clusters, veranda pillars, or the pond that look solid, and there are no invisible walls inside open courtyard space. The drifting leaves must follow deterministic paths so every reload looks the same.

Use a third-person camera behind and above the swordsman that follows smoothly, keeps the swordsman and the enemies around them readable, and must not suddenly flip, shake, clip through scenery, or enter the character model.

### The Swordsman

The player character is a wandering swordsman. Build a segmented humanoid with a recognizable head with a topknot and hair tie, a torso, and articulated arms and legs, never a plain box or capsule, and never a flat image standing in for a model. The swordsman holds a visible sword in one hand at all times. A sash and robe hem must visibly sway in response to the character's motion. Give the swordsman clearly distinguishable poses for sword-ready idle, running, slashing, and airborne leaping.

### Movement and Qinggong

- `WASD`: move; `Shift`: sprint at a clearly faster speed.
- `Space`: jump. While airborne, `Space` again performs one mid-air leap. The mid-air leap is restored by any of: landing on the ground, kicking off a bamboo stalk (pressing jump while airborne next to bamboo pushes the swordsman off it in a readable kick-off motion), or striking an enemy with the aerial dive slash.
- `J` while airborne: an aerial dive slash — a fast downward strike ending at the ground; the dive slash deals `14` damage and knocks down grunts within `2.5` units of the impact point.

### Light Chain, Target Snap, and Hit-Stop

`J` on the ground performs a three-hit light chain: a first slash, a second slash, and a stronger spinning third slash, each triggered by pressing `J` within `0.6` seconds of the previous hit; otherwise the chain restarts from the first slash. The three hits deal `8 / 8 / 14` damage, and the third hit knocks grunts down. When an attack starts, the swordsman turns toward the nearest enemy within `3` units inside the front `90`-degree arc, so attacks connect naturally without pixel-perfect aiming. Every connecting hit produces a brief hit-stop: the action freezes for about `0.08` seconds at the moment of impact, giving each blow visible weight. Show damage feedback on the struck enemy (a hit flash or an overhead health bar).

### Bandit Grunts and Encirclement

Enemies are sabre-wielding bandit grunts with `30` HP each. Give every grunt a recognizable head, torso, arms, legs, and sabre rather than a plain box, with a readable approach run and a telegraphed attack: the grunt raises its sabre for `0.5` seconds, then swings, dealing `10` damage to the player on contact within its swing arc. Grunts must approach through different gates and spread out to stand on multiple sides of the player rather than forming a single-file queue or one overlapping cluster; two grunts never occupy the same spot. A killed grunt is flung backward, falls, and fades away with a burst of scattered leaves.

### Waves, HUD, and States

The player has `100` HP. Run `3` fixed waves of `3 / 4 / 5` sabre grunts with fixed spawn gates and timing, a "Wave N" banner at each wave start, and a `2`-second pause between waves. Clearing wave 3 shows a Victory screen; player HP reaching `0` shows a Defeat screen; both freeze the action. Open in a frozen Ready state showing the English title, the controls, and **"Press Enter to Start"**. The English HUD shows player HP, the current wave, and enemies remaining. After Victory or Defeat, `R` fully resets to Ready with all initial state restored. Every reload and reset must reproduce identical waves, spawn gates, and AI behavior. Never use `Math.random()` or any other source of randomness anywhere in the game.

### State Export

Every frame, write the key state into a read-only `window.__arena_state` object for debugging: `{ phase, wave, playerHp, playerPos, enemiesAlive, enemies: [{ type, hp, x, z }] }`. This mirrors the visible game; gameplay must never read from it.

Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file.
