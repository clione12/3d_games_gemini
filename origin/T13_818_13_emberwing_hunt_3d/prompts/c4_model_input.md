# Emberwing Hunt — C4 Model Input

## Task

Continue developing the current **Emberwing Hunt** `index.html`. Do not rebuild a different game. Unless changed below, preserve the existing volcanic crater, the segmented articulated hunter, both camera modes and lock-on, the combo system, the dodge roll, stamina and mana, the skill system with interrupts and recovery-cancel, damage numbers and hit feedback, the yellow/red attack flashes, block, guard break, parry, riposte, all three enemy species and their behaviors, the HUD, Ready/Enter/SLAIN/R, determinism, and the `window.__arena_state` export.

Keep the existing local classic Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

`index.html` must remain directly runnable by double-clicking it through `file://`, and the complete game must stay in this single `index.html`.

This round is a combat rebalance: precise numeric changes across the combo, skills, and guard, one movement rule replaced, one skill replaced outright, and the enemy population rearranged. Change exactly what is listed and nothing else.

### Combo and Heavy Rebalance

- CHANGE the light combo damage from `8 / 10 / 14` to `8 / 11 / 16`.
- CHANGE the heavy finisher after the third light attack from `25` to `30` damage.
- CHANGE the standalone heavy attack from `18` to `20` damage.
- CHANGE the combo chain window from `0.9` seconds to `0.7` seconds — the fourth press arriving between `0.7` and `0.9` seconds after a swing must now restart the chain at the first swing instead of continuing it.
- All floating damage numbers must show the new values.

### Roll Now Costs Real Stamina

REMOVE the rule that a roll can always be started regardless of remaining stamina. From now on:

- CHANGE the roll stamina cost from `25` to `20`.
- A roll can only start if current stamina is at least `20`. Pressing Space below that threshold produces no roll, no invincibility frames, and no stamina change — only a brief red pulse on the stamina bar. There must be no residual way to roll at low stamina.

### Skill Rebalance and One Replacement

- CHANGE Flame Cleave: mana cost from `30` to `25`, cooldown from `6` to `8` seconds, damage stays `22`.
- CHANGE Shadow Dash: cooldown from `8` to `6` seconds, damage per enemy passed through from `15` to `12`, dash distance stays `8` units.
- REMOVE the Dragonbrand Sigil skill entirely. In its place on key `3`, add **Searing Javelin**: costs `35` mana, `10`-second cooldown. The hunter hurls a burning javelin as a fast, visible straight projectile up to `20` units in the facing (or lock-on) direction. The first enemy it hits takes `28` damage plus a burn of `4` damage per second for `3` seconds, ticking once per second with its own damage numbers. The javelin sticks in the ground or the target and fades after `2` seconds. No ground sigil, sigil circle, or sigil burn zone may remain anywhere in the game — the HUD icon, Ready-screen listing, and `window.__arena_state.skills` entry must all describe Searing Javelin instead.

### Guard Timing Tightened

- CHANGE the parry active window from `0.25` to `0.2` seconds; the whiff recovery stays `0.6` seconds.
- CHANGE the riposte damage from `40` to `50`.
- Block damage reduction, guard-break rules, and red-attack behavior are unchanged.

### Enemy Camp Rearrangement

Rearrange the crater's population into two deterministic camps, replacing the previous placements:

- **Bone camp** near the dragon-nest remains: `2` Ash Crawlers and `1` Bloatspore.
- **Gate camp** in front of the sealed bone gate: `2` Cinder Lancers and `1` Ash Crawler.
- Total population is now `6` (three crawlers, two lancers, one bloatspore). Members of one camp aggro together: when any camp member first detects the hunter or takes damage, its whole camp engages simultaneously. The other camp stays passive until triggered itself. Camp membership, positions, and patrols are fixed and identical on every load.
- "Grounds Cleared" now requires all `6` enemies dead.

### Regression, Export, and Reset

Everything not listed above keeps its exact previous behavior: enemy HP values, telegraph timings, yellow/red classifications, block cost rules, stamina regeneration, mana regeneration, damage feedback, camera behavior, and determinism. Update the Ready screen's skill and roll descriptions to the new values. `window.__arena_state` reflects the new skill on key `3` and the camp arrangement. `R` restores the new camp layout and the new numeric values. Never use `Math.random()` or any other source of randomness anywhere in the game.

Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file.
