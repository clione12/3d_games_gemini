# Cadence Blade — C9 Model Input

## Task

Continue developing the current **Cadence Blade** `index.html`. Do not rebuild a different game. Unless changed below, preserve the existing scenery of both arenas, the song clock and WebAudio loop, the beat ring and HUD, the combo multiplier, guarding and perfect parries, all three enemy types with their phrase strike tables, the rhythm-break state, the phrase burst, both weapons, the tempo zones, The Conductor with its three movements and direction zones, the metronome toggle, the wave structure, the FINALE and DEFEAT boards, the chase camera rules, Ready/Enter/`R`, determinism, and the `window.__arena_state` export.

Keep the existing local classic Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

`index.html` must remain directly runnable by double-clicking it through `file://`, and the complete game must stay in this single `index.html`.

This round tightens the judgment windows, adds an encore scoring mode, and opens a third arena.

### Tighter Windows

CHANGE the blade's ON BEAT window from `±0.12` seconds to `±0.09` seconds and the daggers' ON BEAT window from `±0.06` seconds to `±0.045` seconds, everywhere they apply (every tempo, every mode). CHANGE the perfect-parry window from `±0.10` seconds to `±0.08` seconds. All related feedback (flashes, pop-ups, the counter window, rhythm-break counting) follows the new windows; nothing else changes.

### Encore Mode

After the FINALE board appears, pressing Enter now starts an **ENCORE**: a fixed 60-second free-performance segment, hardcoded — no enemies attack; instead, three practice puppets shuffle in slow circles, and the player is scored purely on performance: every ON BEAT hit scores its normal damage value as **encore points**, phrase bursts apply, OFF BEAT hits break the combo as usual. When the 60 seconds end, the FINALE board gains an ENCORE row showing encore points and the encore ON BEAT accuracy. The encore is optional — `R` on the FINALE board still returns to Ready directly.

### Third Arena: Mirror Hall

Add a third arena, the **Mirror Hall** — a dark hall whose polished side walls show moving reflections of the fight (the reflections are decorative and never gameplay objects). The Ready screen now offers all three arenas. Arena choice still changes scenery only.

### State

`window.__arena_state` additionally reports the encore state (inactive / running / done) and encore points. The object stays read-only and must never change gameplay.

Everything remains deterministic.

Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file. Never use `Math.random()` or any other source of randomness anywhere in the game.
