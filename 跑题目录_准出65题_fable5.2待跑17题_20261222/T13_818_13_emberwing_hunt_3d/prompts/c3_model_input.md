# Emberwing Hunt — C3 Model Input

## Task

Continue developing the current **Emberwing Hunt** `index.html`. Do not rebuild a different game. Unless changed below, preserve the existing volcanic crater, the segmented articulated hunter, both camera modes and lock-on, the light combo and heavy finisher, the dodge roll with invincibility frames, stamina and mana, the three skills with cooldowns, interrupts and recovery-cancel rules, damage numbers and hit feedback, the Ash Crawlers, Cinder Lancers, and Bloatspores with their telegraphs and remains, the HUD, Ready/Enter/SLAIN/R, determinism, and the `window.__arena_state` export.

Keep the existing local classic Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

`index.html` must remain directly runnable by double-clicking it through `file://`, and the complete game must stay in this single `index.html`.

This round gives the hunter a guard: a shield raised on the left arm, a precise parry with a counter, and a guard-break penalty — and gives every enemy attack a color-coded warning that decides whether it can be parried at all.

### Attack Warning Colors on Enemies

Every enemy attack now telegraphs with a colored flash on the attacking enemy during its wind-up:

- **Yellow flash** — a parryable attack: the Ash Crawler's pounce-bite, the Cinder Lancer's melee jab, and the Cinder Lancer's spear throw (the spear projectile itself can be parried on arrival).
- **Red flash** — an unparryable attack: the Bloatspore's explosion (both the full and the small one). Red attacks cannot be blocked or parried; only distance or roll invincibility avoids them.

The flash must appear on the enemy's body clearly before the damage moment, long enough to react to (use the existing telegraph timings; the crawler's `0.8`-second crouch and the lancer's throw wind-up now carry the yellow flash, the bloatspore's warning phase carries red). The color must correspond to the attack, not the species — the lancer flashes yellow for both of its attacks.

### Block and Guard

Hold `L` to raise the shield: the hunter visibly lifts a shield on the left forearm (modeled and held like the sword — attached to the arm, never floating) and moves at walking speed only, unable to attack or use skills while guarding.

- Blocking a **yellow** attack reduces its damage to `30%` (rounded down) and costs stamina equal to the attack's full base damage.
- If a block would drop stamina to `0` or below, the guard breaks: the hunter staggers for `1.5` seconds, unable to move, attack, roll, or guard, with a distinct broken-guard animation and a "GUARD BREAK" floating label. During the stagger the hunter takes full damage from any hit.
- **Red** attacks ignore the shield completely: full damage, plus the guard-break stagger if the hunter was guarding.

### Parry and Counter

Tapping `L` (pressed and released quickly, rather than held) starts a parry attempt with an active window of `0.25` seconds and a whiff recovery of `0.6` seconds during which the hunter cannot act.

- A **yellow** attack whose damage moment lands inside the active window is parried: the attack deals no damage, a bright spark flashes at the point of contact, time briefly hitches for about `0.15` seconds, and the attacker is staggered for `2` seconds with a visible reeling pose. A parried spear projectile is knocked out of the air and clatters to the ground.
- Pressing `J` on any parry-staggered enemy within melee reach triggers a **riposte**: a unique close-up finishing thrust animation dealing `40` damage, during which the hunter is invincible. Only one riposte per stagger.
- Parrying a **red** attack must fail exactly like guarding it: full damage and the guard-break stagger if the tap coincided with the hit.
- A parry attempt costs `10` stamina whether it connects or not, and a parry can be attempted at any stamina above `0`.

### Enemies Pressure the Guard

Enemies must not ignore the new system: a Cinder Lancer whose melee jab is blocked twice in a row follows with a deliberate slower guard-crush jab that costs the hunter double stamina to block (still yellow, still parryable). AI attack cadence stays deterministic. Ash Crawlers, after their pounce is parried and they recover from stagger, back away for `2` seconds before re-engaging.

### HUD, Export, and Reset

The Ready screen adds the guard controls and one line each explaining yellow versus red flashes. The HUD shows a small shield icon while guarding and a distinct icon during guard-break stagger. Extend `window.__arena_state` with `guard: {holding, parryActive, staggered}` and per-enemy `attackFlash: "yellow" | "red" | null`. `R` also clears guard, parry, and stagger states. Everything remains deterministic. Never use `Math.random()` or any other source of randomness anywhere in the game.

Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file.
