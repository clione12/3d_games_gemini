# Cadence Blade — C10 Model Input

## Task

Continue developing the current **Cadence Blade** `index.html`. Do not rebuild a different game. Unless changed below, preserve the existing scenery of all three arenas, the song clock and WebAudio loop, the combo multiplier, guarding and perfect parries at the tightened windows (ON BEAT ±0.09 s blade / ±0.045 s daggers, parry ±0.08 s), all three enemy types with their phrase strike tables, the rhythm-break state, the phrase burst, both weapons, the tempo zones, The Conductor with its three movements, the encore mode, the FINALE and DEFEAT boards, the metronome toggle, the wave structure, the chase camera rules, Ready/Enter/`R`, determinism, and the `window.__arena_state` export.

Keep the existing local classic Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

`index.html` must remain directly runnable by double-clicking it through `file://`, and the complete game must stay in this single `index.html`.

This round closes the game as the Full Concert: three consecutive movements, one clock, and a final report — and removes the beat ring so the finale is played by ear.

### The Full Concert

The Ready screen now offers two modes: **SINGLE** (the existing arena run; the arena selector applies to Single mode only) and **CONCERT**, whose stages are fixed as listed below. Concert mode plays, in one unbroken session with a single continuous song clock:

1. Movement I — waves 1–2, staged in the Amphitheatre at a fixed `120` BPM (the tempo seam is dormant during this movement);
2. Movement II — wave 3, staged in the Echo Gallery (the interlude relocates the fight there), with both of the Gallery's tempo zones active;
3. Movement III — The Conductor, all three of its movements, staged in the Echo Gallery.

There are no boards between movements; a brief 2-bar musical interlude (no enemies) marks each transition, and the HUD shows MOVEMENT I/II/III. Player HP carries across movements; puppets and boss follow all existing rules.

### The Beat Ring Removed

REMOVE the beat ring entirely in **Concert mode**: the lamps around the arena stay dark and unresponsive, and the bar/beat HUD counter is hidden. Judgment, tells, and all audio remain exactly as before — the finale is played by ear and by enemy telegraphs. Single mode keeps the beat ring.

### The Concert Report

At the end of Movement III (victory) or on player death (defeat), freeze into the **CONCERT REPORT**, readable without scrolling, with exactly these labeled rows:

- Movements cleared (I / II / III);
- Total score;
- Max combo;
- ON BEAT accuracy (ON BEAT hits ÷ total hits, one decimal, with `%`);
- Perfect-parry count;
- Phrase-burst count;
- Boss time (seconds, one decimal; `--` if the boss was never reached);
- **GRADE**, from the hardcoded formula below.

Grade score = `floor(total score ÷ 100) + 2 × floor(max combo ÷ 10) + 20 × ON BEAT accuracy fraction + 5 × min(perfect-parry count, 30) + 2 × phrase-burst count` (the parry term is capped by the count, so it contributes at most `150`). Grades: `≥ 160` MAESTRO, `120–159` VIRTUOSO, `80–119` PERFORMER, below PERFORMER: UNDERSTUDY. Defeated runs show the same report with the movements-cleared row reflecting progress. `R` restores the exact initial Ready state.

### State

`window.__arena_state` additionally reports the concert mode flag and the movement index. The object stays read-only and must never change gameplay.

Everything remains deterministic; a full concert replayed with the same inputs produces an identical report.

Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file. Never use `Math.random()` or any other source of randomness anywhere in the game.
