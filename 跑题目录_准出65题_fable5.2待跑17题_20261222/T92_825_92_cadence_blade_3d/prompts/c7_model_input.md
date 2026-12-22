# Cadence Blade — C7 Model Input

## Task

Continue developing the current **Cadence Blade** `index.html`. Do not rebuild a different game. Unless changed below, preserve the existing scenery of both arenas, the song clock and WebAudio loop, the beat ring and HUD, the ON BEAT / OFF BEAT judgment, guarding and perfect parries, all three enemy types with their phrase strike tables, the rhythm-break state, the phrase burst, both weapons, the metronome toggle, the wave structure, the ROUND COMPLETE board, the chase camera rules, Ready/Enter/`R`, determinism, and the `window.__arena_state` export.

Keep the existing local classic Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

`index.html` must remain directly runnable by double-clicking it through `file://`, and the complete game must stay in this single `index.html`.

This round splits each arena into two tempo zones, so the same fight is played at two speeds.

### Tempo Zones

Each arena is now divided by a visible glowing seam into two halves:

- **ZONE A** (starting half): the existing `120` BPM;
- **ZONE B** (far half): `150` BPM (beat length `0.4` s).

The seam is a ring of light on the floor; crossing it changes the song tempo at the **next bar boundary** (never mid-bar), with a one-bar transition fill drumming the change. The bass/hi-hat loop, the beat ring, the bar/beat HUD, and the metronome all follow the new tempo. Judgment windows stay fixed in **seconds** (±0.12 s blade / ±0.06 s dagger ON BEAT, ±0.10 s parry) — only the grid density changes.

### Enemies Follow the Zone

All enemy strike schedules are defined in bars/beats, so in Zone B they simply run faster. Each puppet keeps striking on whichever zone's grid applies to the **player's** current zone (hardcoded rule: enemies read the player's zone, not their own position). The Rest Warden's phrase phases follow the same rule.

### Zone Awareness

The HUD additionally shows the current zone and BPM. Crossing zones while a tell is active does not reset the tell; it re-times to the new grid at the bar boundary like everything else.

### State

`window.__arena_state` additionally reports the current BPM and zone letter. The object stays read-only and must never change gameplay.

Everything remains deterministic; the tempo change must be frame-stable (the same crossing moment produces the same bar alignment every reload).

Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file. Never use `Math.random()` or any other source of randomness anywhere in the game.
