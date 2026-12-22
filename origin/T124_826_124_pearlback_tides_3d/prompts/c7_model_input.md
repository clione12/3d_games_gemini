# PEARLBACK TIDES — C7 Model Input

## Task

Continue developing the existing ./index.html game. Do not rebuild a different game. Unless changed below, preserve the following existing systems: the title card/Enter/`R`/`T`/`P` labs, moving tide and gates, currents, vertical-plane unique-ID rings, the closed calf/net/orca state machine, unique-ID lift-bag salvage and 0.5s stress rule, three movement states, breath and stamina, cameras, HUD, WebAudio, determinism, and the `window.__arena_state` export.

Keep the existing local classic Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

`index.html` must remain directly runnable by double-clicking it through `file://`, and the complete game must stay in this single `index.html`.

This round binds three voyages onto the world.

### The Chart

`Tab` opens a voyage chart marking the seven landmarks, the ring field, the reef gates, the nets, and the orca's patrol ring. Three voyages can be started from it:

- **V1 — The Tide Run**: from the home cove through all three reef gates (each while `tide ≥ +0.5`) to a dock within 5 units of Lighthouse Isle. The objective list includes catching at least one opening window; the completion banner notes whether you did.
- **V2 — The Calf Migration**: escort Little Grey from the home cove through W1 `(40,120)` → W2 `(45,165)` → W3 `(45,225)` in order, keeping west of Net B after skirting the Maw eddy, then to the southern warm grounds. The calf must arrive with trust ≥1; scatter, orca panic, or a net tangle can fail the leg with the reason on the banner.
- **V3 — The Wreck Salvage**: raise all three crates and deliver them to the pontoon with at most one cargo damage.

Selecting START performs a deterministic task reset while preserving the current world clock/tide phase and lifetime ledgers/penalties. V1 places the mount at home `(0,0)`, surface, heading toward G1 `(−80,−20)`, full breath/stamina, and clears only its three-gate/dock checklist. V2 places mount and calf at home surface, full breaths, calf FOLLOW with its current trust, and clears only W1/W2/W3/arrival state. V3 places the mount at home with full meters and respawns task-local copies of C1/C2/C3; unique lifetime delivery IDs remain unchanged. A failed or completed voyage returns to the chart and can be re-run under the same reset table. Completing V1/V2/V3 adds its ID to a unique voyage set once; repeats never add score. Outside an active voyage the world behaves exactly as before.

Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file. Never use `Math.random()` or any other source of randomness anywhere in the game.
