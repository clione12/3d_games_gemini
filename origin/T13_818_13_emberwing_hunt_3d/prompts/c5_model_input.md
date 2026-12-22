# Emberwing Hunt — C5 Model Input

## Task

Continue developing the current **Emberwing Hunt** `index.html`. Do not rebuild a different game. Unless changed below, preserve the existing volcanic crater, the segmented articulated hunter, both camera modes and lock-on, the rebalanced combo and stamina-gated roll, the three skills with interrupts and recovery-cancel, damage numbers, the yellow/red flash system, block, guard break, parry and riposte, the two enemy camps with group aggro, the HUD, Ready/Enter/SLAIN/R, determinism, and the `window.__arena_state` export.

Keep the existing local classic Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

`index.html` must remain directly runnable by double-clicking it through `file://`, and the complete game must stay in this single `index.html`.

This round the quarry arrives: the **Emberwing Whelp**, a young molten-winged dragon boss with three readable attacks, breakable wings, and an enrage threshold.

### The Emberwing Whelp

Add the boss at a fixed spot in the crater center, initially perched and dormant. It wakes when the hunter comes within `15` units, with a rearing roar. The whelp is built from articulated parts like the hunter: a head on a flexible neck, a body, a tail with segments that swing, two legs, and two large membranous wings that fold and spread — recognizable as a dragon from every angle, never a box or a flat image. It is clearly larger than the hunter, with `500` HP in a wide top-of-screen boss bar with its name, separate from regular enemy HP bars.

The boss uses the existing damage-number, flinch-flash, and telegraph-color systems. It cannot be pushed back and cannot be riposted while merely parry-staggered (its stagger comes only from wing-break, below).

### Three Attacks on a Deterministic Rotation

The whelp cycles its attacks in a fixed, repeating rotation (your choice of order, identical every load), one attack roughly every `3` seconds:

1. **Talon Pounce** — *yellow flash*: the whelp crouches with a `1`-second yellow telegraph, then lunges at the hunter's position, dealing `20` damage on contact. A successful parry cancels the damage and staggers the whelp's head low for `2` seconds, during which melee hits to the head area deal `1.5×` damage. All fractional damage is rounded down (`16.5` becomes `16`) — damage numbers and HP-bar loss must agree.
2. **Ember Breath** — *no flash, area telegraph*: the whelp rears its head and sweeps a visible cone of fire across the ground ahead for `2` seconds, dealing `10` damage per half second to the hunter standing inside it. It cannot be parried or blocked — the counter is moving out or rolling through with invincibility frames. The burning area's visible edge and its damage edge must agree exactly. Area-telegraph attacks (ground markings instead of a flash) are a third class, exempt from the C3 flash rule; every other attack keeps its flash.
3. **Skyfall Dive** — *red flash*: the whelp beats its wings, rises steeply, hangs `1.5` seconds with a red glow, then dives at the hunter's position at the moment the dive starts, dealing `35` damage in a `3`-unit impact radius with a visible shockwave ring. Blocking or parrying it triggers the red-attack guard-break rules. It then stays grounded `2` seconds in vulnerable recovery.

### Wing Break — Part Damage Changes the Boss

Each wing is an individually damageable part with `80` part-HP, taking damage only from hits that land on that wing (Searing Javelin and melee attacks during the dive's grounded recovery are natural windows). A wing at `0` part-HP visibly crumples and burns out, with a large "WING BREAK" label.

- Breaking **one** wing slows Skyfall Dive: the hang lengthens to `2.5` seconds and the impact damage drops to `25`.
- Breaking **both** wings removes Skyfall Dive from the rotation entirely — the rotation continues with the remaining attacks, and the whelp is staggered `3` seconds at the moment the second wing breaks (the boss's only riposte window: `J` near the head triggers the riposte for `50`).
- Wing damage also counts toward the main `500` HP pool. Broken wings stay visibly broken for the rest of the fight and after `R`+replay break again only when re-damaged.

### Enrage at Low Health

When the whelp's HP first drops below `150`, it enrages permanently: its body ignites with a distinct ember glow, the attack interval shortens from `3` to `2` seconds, and Talon Pounce's damage rises from `20` to `26` (the yellow telegraph shortens to `0.7` seconds). Enrage triggers exactly once at the threshold, holds while wing-broken, and must be visible at a glance.

### Coexistence, Victory, and Reset

The two camps keep their existing behavior; the boss and the camps never damage each other except through the Bloatspore explosion, which damages all enemies inside it. Killing the whelp plays a collapse animation, shows a **"QUARRY SLAIN"** banner with the fight's elapsed time, and freezes combat; "Grounds Cleared" still refers to the six camp enemies only. `SLAIN` on hunter death behaves as before. `R` fully resets the boss: dormant, full HP, both wings intact, rotation restarted, enrage off. Extend `window.__arena_state` with `boss: {hp, phaseAttack, wingHp: [l, r], divesEnabled, enraged, state}`. Everything remains deterministic. Never use `Math.random()` or any other source of randomness anywhere in the game.

Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file.
