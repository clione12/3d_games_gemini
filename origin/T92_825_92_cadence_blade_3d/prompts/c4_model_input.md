# Cadence Blade — C4 Model Input

## Task

Continue developing the current **Cadence Blade** `index.html`. Do not rebuild a different game. Unless changed below, preserve the existing neon amphitheatre scenery, the song clock and WebAudio loop, the beat ring and HUD, the ON BEAT / OFF BEAT judgment and combo multiplier, guarding and perfect parries, both puppet types with their hardcoded strike schedules and tells, the rhythm-break state, the metronome toggle, the wave structure, the ROUND COMPLETE board, the chase camera rules, Ready/Enter/`R`, determinism, and the `window.__arena_state` export.

Keep the existing local classic Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

`index.html` must remain directly runnable by double-clicking it through `file://`, and the complete game must stay in this single `index.html`.

This round gives the music a phrase structure, splits each phrase into attack and pressure halves, and rewards flawless phrases.

### The 8-Bar Phrase

Extend the loop from 4 bars to an **8-bar phrase** (16 seconds) — the same bass/hi-hat pattern continues, with a hardcoded fill drum figure in bar 8 to mark the phrase end. All enemy behavior is now defined against the phrase:

- **Bars 1–4 (OPEN half)**: Beat Puppets strike only once in this half (bar 2, beat 1) and Syncopation Puppets strike only on bar 3, beats 2 and 4 — the opening half is the player's attack window.
- **Bars 5–8 (PRESSURE half)**: Beat Puppets strike on bars 5 and 7 beat 1; Syncopation Puppets strike on bars 5, 6, and 7 on beats 2 and 4 — the closing half is dense, and playing through it cleanly is the real test.

The full strike table above is hardcoded and identical every run; tells keep their existing durations and colors.

### Phrase Burst

If the player lands **8 consecutive ON BEAT hits** (attacks only; parries don't count), the fencer charges with a visible glow; the **next** attack within the following 2 beats deals `×3` damage and is labeled **PHRASE BURST** in the pop-up. If the window lapses or the attack misses, the charge dissipates. The burst consumes the charge; the combo itself continues normally.

### HUD and State

The HUD shows the current phrase half (OPEN / PRESSURE) and a small charge meter for the burst. `window.__arena_state` additionally reports the phrase bar (1–8), the burst-charge count, and whether the burst is armed. The object stays read-only and must never change gameplay.

Everything remains deterministic.

Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file. Never use `Math.random()` or any other source of randomness anywhere in the game.
