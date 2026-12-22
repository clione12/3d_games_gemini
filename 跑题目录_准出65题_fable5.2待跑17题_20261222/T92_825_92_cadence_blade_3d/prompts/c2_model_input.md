# Cadence Blade — C2 Model Input

## Task

Continue developing the current **Cadence Blade** `index.html`. Do not rebuild a different game. Unless changed below, preserve the existing neon amphitheatre scenery, the stage fencer and Beat Puppet models with their secondary motion, the 120 BPM 4/4 song clock with the WebAudio bass/hi-hat loop, the beat ring and bar/beat HUD, the ±0.12 s ON BEAT / OFF BEAT attack judgment with the 10/5 damage values and the combo multiplier (1 + 0.1 × combo, capped ×2), the puppet's hardcoded every-2-bars strike with the one-bar red tell, the three-wave structure, the ROUND COMPLETE board, the chase camera rules, Ready/Enter/`R`, determinism, and the `window.__arena_state` export.

Keep the existing local classic Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

`index.html` must remain directly runnable by double-clicking it through `file://`, and the complete game must stay in this single `index.html`.

This round adds guarding, perfect parries on the beat, and counter windows.

### Guarding

Add a guard button. Holding guard raises the blade: incoming puppet strikes deal `×0.5` damage while guarded (a held guard never breaks), and guarding does not consume anything. The fencer cannot attack while holding guard.

### Perfect Parry

If the guard button is pressed within `±0.10` seconds of a beat — a **PERFECT PARRY** — and a puppet strike lands while that parry is active (parries last `0.25` seconds):

- The strike deals `0` damage;
- A bright parry spark and a sharp chime play;
- The puppet is **staggered for exactly 1 beat** (`0.5` s) — it cannot act and glows white;
- the player enters a **COUNTER WINDOW** for the next `1` beat: any attack landed during that window automatically counts as ON BEAT (even if its raw timing is off), keeping the combo alive.

Pressing guard off the beat is just the normal guard described above. A perfect parry that no strike tests simply expires.

### HUD and State

The HUD additionally shows a small parry indicator that flashes on a successful perfect parry. `window.__arena_state` additionally reports the perfect-parry count, the staggered flag of the puppet, and whether the counter window is open. The object stays read-only and must never change gameplay.

Everything remains deterministic: the same inputs produce the same fight every reload.

Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file. Never use `Math.random()` or any other source of randomness anywhere in the game.
