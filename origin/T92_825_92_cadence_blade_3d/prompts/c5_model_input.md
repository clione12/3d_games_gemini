# Cadence Blade — C5 Model Input

## Task

Continue developing the current **Cadence Blade** `index.html`. Do not rebuild a different game. Unless changed below, preserve the existing neon amphitheatre scenery, the song clock and WebAudio loop, the beat ring and HUD, the ON BEAT / OFF BEAT judgment and combo multiplier, guarding and perfect parries, both puppet types with their phrase-based strike tables, the rhythm-break state, the phrase burst, the metronome toggle, the wave structure, the ROUND COMPLETE board, the chase camera rules, Ready/Enter/`R`, determinism, and the `window.__arena_state` export.

Keep the existing local classic Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

`index.html` must remain directly runnable by double-clicking it through `file://`, and the complete game must stay in this single `index.html`.

This round adds a second weapon that lives on a different beat subdivision.

### Twin Daggers

Add a second weapon, **twin daggers**, switchable at any time with a dedicated key (switching takes no time but resets no state). The two weapons differ only in their rhythmic subdivision and damage:

| Weapon | Judgment window centers | Damage per hit | Attack rate |
|---|---|---|---|
| Fencing blade | the quarter-note beats (1, 2, 3, 4) | 10 ON / 5 OFF | one attack per beat at most |
| Twin daggers | the eighth notes (every half beat) | 4 ON / 2 OFF | two attacks per beat at most |

The blade keeps its `±0.12` s ON BEAT window; the daggers use a `±0.06` s ON BEAT window (half the blade's, so the windows of adjacent eighth notes can never touch or overlap at any tempo). OFF BEAT behavior, combo counting, the multiplier, rhythm breaks, and phrase bursts all work identically for both weapons (the burst's ×3 applies to whichever weapon lands it). A dagger attack pressed exactly on a quarter note counts as ON BEAT for both grids.

The HUD additionally shows the current weapon name. The fencer visibly carries and uses the selected weapon (blade = single long glow; daggers = two short glows with alternating arms).

### Wave Update

Keep the existing three-wave composition; puppet HP rises to `50` for both types to absorb the faster dagger pressure (hardcoded).

### State

`window.__arena_state` additionally reports the current weapon. The object stays read-only and must never change gameplay.

Everything remains deterministic.

Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file. Never use `Math.random()` or any other source of randomness anywhere in the game.
