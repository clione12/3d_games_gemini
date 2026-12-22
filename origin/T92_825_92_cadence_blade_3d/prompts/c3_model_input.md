# Cadence Blade — C3 Model Input

## Task

Continue developing the current **Cadence Blade** `index.html`. Do not rebuild a different game. Unless changed below, preserve the existing neon amphitheatre scenery, the song clock and WebAudio loop, the beat ring and bar/beat HUD, the ON BEAT / OFF BEAT judgment and combo multiplier, guarding and perfect parries with the stagger and counter window, the Beat Puppet's hardcoded strike schedule with the red tell, the three-wave structure, the ROUND COMPLETE board, the chase camera rules, Ready/Enter/`R`, determinism, and the `window.__arena_state` export.

Keep the existing local classic Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

`index.html` must remain directly runnable by double-clicking it through `file://`, and the complete game must stay in this single `index.html`.

This round adds a syncopated enemy, a rhythm-break state, and a metronome toggle.

### The Syncopation Puppet

Add a second enemy type, the **Syncopation Puppet** (HP `40`), appearing in waves from wave 2 onward (wave composition hardcoded: wave 1 = two Beat Puppets; wave 2 = one Beat Puppet + one Syncopation Puppet; wave 3 = one of each plus one more Syncopation Puppet). It looks distinct — asymmetric limbs and a tilted control bar.

Its attack schedule is hardcoded and different: it strikes on the **weak beats** — beat `2` and beat `4` of every bar — instead of beat 1. Its tell is much shorter than the Beat Puppet's one-bar tell: it starts exactly `1.5` beats before the strike and glows amber instead of red. All other strike rules (range, damage, parry behavior) are identical.

### Rhythm Break

Add a player state, **RHYTHM BREAK**: landing `3` consecutive OFF BEAT hits puts the fencer off-rhythm for `2` beats (`1` second) — the fencer's outline flickers gray, and during that time **every attack is judged OFF BEAT regardless of timing** (combo stays broken as usual). After the 2 beats pass, judgment returns to normal. A perfect parry immediately clears an active rhythm break.

### Metronome Toggle

Add a metronome option on the Ready screen: ON (default) plays a soft woodblock click on every beat in addition to the existing loop; OFF silences the click (the bass/hi-hat loop still plays). The choice only affects audio, never judgment.

### HUD and State

The HUD shows a RHYTHM BREAK tag while the state is active. `window.__arena_state` additionally reports the consecutive-offbeat count, the rhythm-break flag, and each puppet's type. The object stays read-only and must never change gameplay.

Everything remains deterministic.

Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file. Never use `Math.random()` or any other source of randomness anywhere in the game.
