# Jade Blade — C3 Model Input

## Task

Continue developing the current **Jade Blade** `index.html`. Do not rebuild a different game. Unless changed below, preserve the existing moonlit courtyard scene, the swordsman model and poses, movement and sprint, the mid-air leap and bamboo kick-off, the aerial dive slash, the three-hit light chain with target snap and hit-stop, the charged sweep with two charge levels, the dash thrust, the combo cancel rules, sabre grunts, spearmen, archers, the three mixed waves, HP and HUD, Ready/Victory/Defeat/R reset, determinism, and the `window.__arena_state` export.

Keep the existing local classic Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

`index.html` must remain directly runnable by double-clicking it through `file://`, and the complete game must stay in this single `index.html`.

This round gives the swordsman a defense built on inner energy — block, parry, and guard break — and teaches the bandits to fight as a pack.

### Inner Energy

Add an inner-energy gauge with a maximum of `100`, shown as its own bar in the HUD, visually distinct from HP. Inner energy regenerates at `10` per second whenever the swordsman is not blocking and not in guard-broken stagger. Blocking and taking blocked hits spend it, as defined below. Inner energy starts full, and `R` restores it to full.

### Block

Hold `I` to block: the swordsman plants their feet and holds the blade up in a readable guard pose. While blocking, movement is not possible. A blocked melee hit (sabre swing or spear thrust) deals no HP damage but drains `15` inner energy; a blocked arrow drains `8`. Holding block also drains `5` inner energy per second. Attacks from behind the swordsman are not blocked and deal full damage — the guard covers roughly the front half circle only.

### Parry

If block is pressed within the `0.2` seconds before an enemy melee attack would land — measured against that enemy's own attack moment, not a fixed animation clock — the hit is parried instead of blocked: no HP loss, no inner-energy loss, time visibly slows to about `0.3×` speed for `0.6` seconds, the attacker is staggered for `1.5` seconds with a readable reel, and the first `J` during the slow-motion window performs an enhanced riposte slash for `25` damage. A parry must work identically against sabre swings and spear thrusts, keyed to each enemy type's own telegraph timing. Arrows cannot be parried, only blocked. The parry window is strict: pressing block early simply blocks the hit with the normal inner-energy cost.

### Guard Break

If a hit is blocked while inner energy is below its cost, or inner energy reaches `0` while holding block, the guard breaks: the swordsman is staggered for `1.5` seconds, unable to act, with a readable broken-guard pose, and takes full damage from any hit landing during the stagger. After a guard break, inner energy must climb back above `30` before block can be raised again.

### Pack AI: Encirclement Geometry

Replace the enemies' independent approach with coordinated pack behavior:

- **Ring positions.** Melee bandits (sabre and spear) distribute themselves around the player at distinct bearings, so the player is surrounded from multiple directions whenever at least `3` melee bandits are alive. Neighboring bandits keep a visible gap and never stack on one spot or drift into a single-file line. When the player moves, the ring re-forms around the new position.
- **Attack tokens.** At most `2` melee bandits may be mid-telegraph or mid-swing at the same time. The others hold position in the ring, visibly waiting in guard, shuffling sideways to keep their bearing. When an attacker finishes or dies, a waiting bandit takes its turn — so pressure is continuous but never an unreadable simultaneous pile-on.
- **Archer discipline.** Archers keep their existing distance band, spread out along different edges of the courtyard rather than bunching, and hold fire while a melee bandit is directly between them and the player.

The pack behavior must be deterministic: the same wave against the same player route produces the same ring assignments and attack order. Absent player interference, ring assignments and attack order are identical on every load; after interference the pack recovers by fixed, deterministic rules.

### Wave Pressure Retuning

Keep the three-wave composition from the previous round, but bring the new defense into the fight: in waves 2 and 3, spearmen begin their thrust telegraph while a sabre grunt is attacking, so the player faces staggered attack timings from different ranges. This must emerge from the token system above, not from scripted one-off events.

### HUD, State Export, and Reset

The HUD shows the inner-energy bar with a distinct depleted/broken visual during guard break. Show a readable parry flash and slow-motion presentation distinct from a normal block. Extend the player section of `window.__arena_state` with `{ energy, blocking, parryActive, guardBroken }`, and each melee enemy entry with `{ attackState }` reflecting idle / telegraph / swing / recover. The Ready screen documents block and parry. `R` restores inner energy, guard state, and all pack-AI state. Every reload and reset must reproduce identical waves and AI behavior. Never use `Math.random()` or any other source of randomness anywhere in the game.

Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file.
