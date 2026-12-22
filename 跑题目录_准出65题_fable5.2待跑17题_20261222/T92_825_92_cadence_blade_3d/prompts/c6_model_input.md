# Cadence Blade — C6 Model Input

## Task

Continue developing the current **Cadence Blade** `index.html`. Do not rebuild a different game. Unless changed below, preserve the existing neon amphitheatre scenery, the song clock and WebAudio loop, the beat ring and HUD, the ON BEAT / OFF BEAT judgment, guarding and perfect parries, both puppet types with their phrase strike tables, the rhythm-break state, the phrase burst, both weapons with their beat subdivisions, the metronome toggle, the wave structure, the ROUND COMPLETE board, the chase camera rules, Ready/Enter/`R`, determinism, and the `window.__arena_state` export.

Keep the existing local classic Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

`index.html` must remain directly runnable by double-clicking it through `file://`, and the complete game must stay in this single `index.html`.

This round adds an elite enemy that lives on the rest, a second arena, and bigger waves.

### The Rest Warden

Add an elite enemy, the **Rest Warden** (HP `120`), a tall motionless figure holding a tuning-fork blade. Its hardcoded behavior, per 8-bar phrase:

- **Bars 1–3**: completely still and invulnerable — attacks on it deal `0` damage and play a muted sound (it "rests");
- **Bar 4**: it raises the fork and charges energy (clear wind-up, glowing rings rising) — still invulnerable;
- **Bar 5, beat 1**: it unleashes a heavy strike (20 damage, 2 m radius arc) — its only attack of the phrase;
- **Bars 5–8 after the strike**: vulnerable (takes normal damage) until the next phrase, then returns to stillness.

A **perfect parry against its heavy strike** staggers it for 2 beats and opens a counter window exactly like normal parries; a counter hit landed during that window deals a fixed bonus `+15` damage on top of weapon damage.

### Second Arena: Echo Gallery

Add a second arena, the **Echo Gallery** — a long vaulted hall with reflective side walls and hanging chandeliers, same gameplay dimensions, new art pass. The Ready screen now offers ARENA 1 (Amphitheatre) and ARENA 2 (Gallery); the choice only changes scenery, never rules.

### Waves Grow

Wave structure updates (hardcoded): wave 1 = two Beat Puppets; wave 2 = one Beat + two Syncopation Puppets; wave 3 = one of each + one Rest Warden. Victory board unchanged.

### HUD and State

The HUD shows the Rest Warden's phase (REST / CHARGE / EXPOSED). `window.__arena_state` additionally reports that phase and the selected arena. The object stays read-only and must never change gameplay.

Everything remains deterministic.

Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file. Never use `Math.random()` or any other source of randomness anywhere in the game.
