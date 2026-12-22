# PEARLBACK TIDES — C10 Model Input

## Task

Continue developing the existing ./index.html game. Do not rebuild a different game. Unless changed below, preserve the following existing systems: the title card/Enter/`R`/`T`/`P` labs, the C9 constants (tide 1.2, breath −5/s, orca ring 34 with phase, no current arrow), all current bands and foam cues, the four unique-ID voyages and deterministic start/reset table, phased day/night/storm/lighthouses, vertical-plane unique-ID rings, the closed calf/net state machine, unique-ID salvage with 0.5s stress damage, breath and stamina, cameras, HUD, WebAudio, determinism, and the `window.__arena_state` export.

Keep the existing local classic Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

`index.html` must remain directly runnable by double-clicking it through `file://`, and the complete game must stay in this single `index.html`.

This round adds the Great Tide Festival and the final score.

### The Festival (fifth entry on the chart)

The festival can only be started within ±10 s of a tide peak — the peaks come every 120 s at `t = 30 + 120k` (tide +1.2); outside that window the start is greyed out. Once started, in one continuous run:

1. **Lead the pod**: five grey dolphins fall in line 6 units apart behind you. They use cruise 6.5 and catch-up 12.0 like the calf but have no breath/trust diversion. If any follower-to-slot gap exceeds 18 units for 3 continuous seconds, the pod scatters and the run fails;
2. **through all three reef gates in order G1 z=−20 → G2 z=60 → G3 z=140**. The leader and all five followers must cross each gate, and the time from the leader entering G1 until the last follower exits G3 must stay in one `tide≥+0.5` window;
3. **through all six rings** in the field: the leader must validly cross each vertical ring plane once in this festival run. A separate festival set resets on start, so already-owned lifetime ring IDs still count for 6/6 without increasing lifetime score;
4. **salvage the festival relic** — one special crate at `(−160, 150)` at depth `−4` — and deliver it to the pontoon crane.

START resets only the festival task: mount/pod at home surface, full meters, heading to G1, empty festival ring set, and a fresh task-local relic; world clock/tide and lifetime ledgers persist. A reachable anchor is printed on the chart: start at the earliest legal edge `t=20+120k`, sprint the first 5s, then follow G1→G2→G3 with the +z North Channel current; target leader crossings are about t=29/37/45 and the last follower must clear by t≈49, before the C9 close at t≈51.79. Breaking the chain (scatter or last-follower gate exit after close) fails with a named banner. Completing it plays a pod-leap celebration.

### The Final Score

`Score = min(unique V1–V3 IDs,3) × 150 + unique NIGHT ID × 100 + min(unique lifetime ring IDs,6) × 20 + min(unique base-crate IDs C1/C2/C3,3) × 80 + unique FESTIVAL ID × 300 − groundings × 10 − net tangles × 15 − trust lost × 25`

The festival relic is excluded from the base-crate set and never adds 80. Re-running a voyage, ring, crate, night crossing, or festival never adds a second positive reward; penalties from normal play remain cumulative until master reset, while `P` labs add none. Rating: **S ≥ 1200 / A ≥ 1000 / B ≥ 800 / C**. Worked anchors: everything clean = 450+100+120+240+300 = 1210 → S; without the night crossing = 1110 → A; with the night crossing, 4 unique rings, all three base crates, but no festival = 450+100+80+240 = 870 → B; without the night crossing, 4 rings, and only 2 crates = 450+80+160 = 690 → C. The debrief lists every capped set and penalty with substituted values. `R` from the debrief performs the master reset to the title card.

### State

Extend `window.__arena_state` with festival phase and failures, pod state, and every score line item.

Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file. Never use `Math.random()` or any other source of randomness anywhere in the game.
