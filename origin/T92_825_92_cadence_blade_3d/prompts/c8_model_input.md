# Cadence Blade — C8 Model Input

## Task

Continue developing the current **Cadence Blade** `index.html`. Do not rebuild a different game. Unless changed below, preserve the existing scenery of both arenas, the song clock and WebAudio loop, the beat ring and HUD, the ON BEAT / OFF BEAT judgment, guarding and perfect parries, all three enemy types with their phrase strike tables, the rhythm-break state, the phrase burst, both weapons, the tempo zones, the metronome toggle, the wave structure, the ROUND COMPLETE board, the chase camera rules, Ready/Enter/`R`, determinism, and the `window.__arena_state` export.

Keep the existing local classic Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

`index.html` must remain directly runnable by double-clicking it through `file://`, and the complete game must stay in this single `index.html`.

This round adds the boss: The Conductor.

### Boss Mode

After the third wave of any arena, the lights dim and **The Conductor** descends onto the stage: a tall robed figure with a glowing baton, hovering above the orchestra pit. Boss HP is `300`. Clearing the third wave no longer freezes into ROUND COMPLETE — the run flows straight into the boss; defeating the Conductor ends the run with a **FINALE** board (same stats as ROUND COMPLETE plus boss time).

### The Three Movements

The Conductor fights in three hardcoded movements, switching at HP thresholds:

1. **ADAGIO (300 → 200 HP)** — tempo `100` BPM. Every 2 bars, on bar beat 1, it swings the baton in one of four telegraphed directions (down / left / right / thrust), shown by the baton drawing a glowing arc one full bar before impact. Each swing deals `15` damage in its direction zone (a 3 m half-plane). Perfect parries work normally.
2. **ALLEGRO (200 → 100 HP)** — tempo `160` BPM. Swings come every bar on beat 1, alternating down / thrust, each telegraphed by the same one-bar glowing arc, plus every fourth bar a full-circle **crescendo sweep** (20 damage, dodge-only — it cannot be parried; it is telegraphed by the baton spinning for one bar).
3. **CADENZA (100 → 0 HP)** — tempo stays `160` BPM. The pattern is a hardcoded 4-bar loop: bar 1 left swing on beat 1, bar 2 syncopated double thrust (beats 2 and 4), bar 3 crescendo sweep, bar 4 rest (the only safe bar — it takes ×1.5 damage during bar 4).

### Direction Zones and Tells

Direction zones are visible as faint floor markings while a tell is active, disappearing at impact. All patterns, directions, and thresholds are identical every run. The beat ring and all judgment rules follow the movement's tempo exactly like tempo zones do. While the Conductor is active, its movement tempo overrides the tempo zones: crossing the floor seam during the boss fight changes nothing until the boss is defeated.

### HUD and State

The HUD shows the boss HP bar and the current movement name. `window.__arena_state` additionally reports boss HP, movement index, and the next telegraphed direction. The object stays read-only and must never change gameplay.

Everything remains deterministic.

Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file. Never use `Math.random()` or any other source of randomness anywhere in the game.
