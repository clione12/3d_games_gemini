# Emberwing Hunt — C7 Model Input

## Task

Continue developing the current **Emberwing Hunt** `index.html`. Do not rebuild a different game. Unless changed below, preserve the existing volcanic crater, the segmented articulated hunter, both camera modes and lock-on, the rebalanced combo and stamina-gated roll, the three skills with interrupts and recovery-cancel, damage numbers, the yellow/red flash system, block, guard break, parry and riposte, the two enemy camps with group aggro, the Emberwing Whelp with its rotation, wing break, enrage, phase transition at `250`, molten pools, Magma Spit, the one-time summon, the execution finisher, the campfire death-respawn loop with death counter, the HUD, Ready/Enter/R, determinism, and the `window.__arena_state` export.

Keep the existing local classic Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

`index.html` must remain directly runnable by double-clicking it through `file://`, and the complete game must stay in this single `index.html`.

This final round binds everything into one complete hunt: a gated progression from camps to boss, a reward choice that upgrades the hunter, and a hunt report — with every system from the earlier rounds still working inside the full flow.

### The Hunt Flow and the Bone Gate

Structure a full run as a gated sequence:

1. **Cull phase**: the massive bone-and-obsidian gate in the crater wall starts sealed, with a visible barrier effect, and the boss cannot be woken — approaching its perch shows a "The gate still stands" hint instead. The hunter must kill all `6` camp enemies. The HUD shows remaining camp enemies as `Cull: n/6`.
2. **Gate opening**: when the sixth camp enemy dies, the gate visibly grinds open over about `3` seconds (the barrier effect ends with it) and stays open. The boss perch area behind/near the gate becomes reachable, and the whelp can now be woken by proximity as before.
3. **Boss phase**: the complete C5–C6 boss fight — rotation, wing break, enrage, phase transition, pools, summon, execution.
4. **Settlement**: after "QUARRY SLAIN", show the hunt settlement (below).

Dying during any phase uses the campfire respawn: camp enemies restored, boss reset — and the gate re-seals, so the cull must be completed again. The death counter persists.

### Trophy Drop and Three-Way Upgrade Choice

When the whelp dies, it drops a glowing **Emberwing Heart** at its body. Walking onto it opens a full-screen settlement panel with a three-way upgrade choice, selected with `1`/`2`/`3`:

- **Blade of the Wyrm**: all light-combo and heavy-attack damage `+25%` (rounded down; damage numbers must show the boosted values, e.g. first light hit `10`).
- **Ashen Bulwark**: block damage reduction improves from `30%` to `15%` of base damage taken, and guard-break stagger duration on the hunter drops from `1.5` to `1` second.
- **Dragonfire Soul**: all three skill mana costs `−10`, and all skill cooldowns `−2` seconds.

Exactly one may be chosen; the choice takes effect immediately, is shown as a small permanent icon in the HUD, and persists through later deaths and respawns in the same session. It is cleared only by `R`. After choosing, the panel closes and free play in the crater continues with the upgrade active.

### Hunt Report

The settlement panel (before the upgrade choice is confirmed) also shows a hunt report with live statistics tracked across the whole session, not reconstructed afterward: total hunt time from Enter to the boss kill, deaths, damage dealt, damage taken, successful parries, ripostes performed, skills cast, and wings broken this kill (`0/1/2`). The same statistics must also be viewable at any time during play by holding `Tab`, as a compact overlay.

### Full-Flow Regression

Every earlier system must hold inside the complete flow — this round re-verifies them in context rather than adding new mechanics beyond those above:

- The gated sequence must not break camp behavior: camps still group-aggro independently, and camp remains persist until a death or `R`.
- The whelp fought after the gate opens must retain wing break (including dive removal at two breaks), the `250` transition with pools, Magma Spit, the `<180` summon, enrage below `150`, and the execution at `≤25` — all in a single continuous fight.
- Guard, parry, riposte, and yellow/red rules must work against camp enemies and boss alike, with the C4 numbers.
- The stamina-gated roll, the `0.7`-second combo window, and skill interrupt rules apply at every point in the flow, including during the boss fight and inside molten-pool terrain.
- The upgrade choice must genuinely flow through the existing systems: Blade changes existing damage numbers, Bulwark changes existing block math and stagger timing, Soul changes the existing cooldown icons — not parallel copies.
- After choosing an upgrade, dying and re-culling must show the upgrade still active during the second cull.

### HUD, Export, and Reset

The Ready screen describes the full hunt flow in a short paragraph. Extend `window.__arena_state` with `flow: {phase: "cull" | "boss" | "settled", cullRemaining, gateOpen}`, `upgrade: null | "blade" | "bulwark" | "soul"`, and a `stats` object mirroring the hunt report. `R` resets the entire flow to Ready: gate sealed, cull restored, boss dormant, no upgrade, statistics zeroed, deaths zeroed. Everything remains deterministic. Never use `Math.random()` or any other source of randomness anywhere in the game.

Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file.
