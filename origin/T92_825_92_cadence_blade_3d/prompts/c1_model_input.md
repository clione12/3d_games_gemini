# Cadence Blade — C1 Model Input

## Task

Create a polished 3D rhythm-combat arena game called **Cadence Blade** using Three.js.

Use the shared classic local Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

Keep the complete game in a single `index.html` in the current directory, directly runnable by double-clicking it through `file://`.

### The Neon Duelling Amphitheatre

Set the game in a circular neon amphitheatre built for musical swordplay: a duelling disc at the center, a sunken orchestra pit around it with abstract instrument shapes, a ring of beat lamps circling the arena edge, spotlights sweeping slowly, and tiered seating fading into darkness. The exact layout, colors, and geometry are up to you. Use a cohesive, neon-noir, theatrical stylized 3D art direction.

The player character is a **stage fencer** with a recognizable head, torso, fencing arm holding a glowing blade, off-arm in guard, and legs — never a plain capsule from any camera angle. The enemy puppet is likewise a readable marionette figure with visible joints and a hanging control bar. Keep secondary motion alive: spotlights sweep, the fencer bobs gently in idle, and the puppet's limbs sway.

### The Song Clock

All gameplay timing comes from a single internal **song clock** — never from `Date.now()`. The music is a hardcoded `4/4` loop at `120` BPM (beat length `0.5` s), synthesized entirely with the WebAudio API (no external audio): a bass pulse on beats 1 and 3, a hi-hat tick on every beat, both at fixed oscillator pitches. The loop is exactly `4` bars (`8` seconds) and repeats.

The **beat ring** — the circle of lamps around the arena — pulses on every beat, and a small HUD shows the current bar (1–4) and beat (1–4).

### Beat-Driven Attacks

The fencer's attack button scores by timing against the song clock:

- If the press lands within `±0.12` seconds of the nearest beat, the hit is **ON BEAT**: `10` damage, a bright flash, and it continues the combo.
- Outside that window the hit is **OFF BEAT**: `5` damage, a dull sound, and it resets the combo to `0`.

An attack connects when an enemy is within `2.0` m in front of the fencer; a swing that reaches no enemy is a whiff — it deals no damage, counts as neither an ON BEAT nor an OFF BEAT hit, and leaves the combo unchanged.

Combo counts consecutive ON BEAT hits. The damage multiplier is `1 + 0.1 × combo`, capped at `×2.0`, where `combo` is the count entering the current hit (so the 10th consecutive ON BEAT hit lands at `×1.9`). Every landed hit adds its final damage to the **score**. The HUD shows score, combo, and the current multiplier.

### The Beat Puppet

The enemy **Beat Puppet** (HP `40`) follows a hardcoded behavior table, identical every run: it shuffles slowly toward the player, and attacks once every `2` bars — always on bar beat `1`. Exactly one bar before its strike, its weapon glows red as a tell. Its strike deals `10` damage if the player is within `1.5` m and does not move away; the strike itself has a fixed wind-up and lunge that reads clearly.

The player has `100` HP. When the puppet dies, the next one spawns after `2` seconds (same rules); the arena runs `3` such single-puppet waves. Clearing the third wave freezes the game into a **ROUND COMPLETE** board showing score, max combo, and ON BEAT accuracy (ON BEAT hits ÷ total hits). If the player's HP reaches `0`, freeze instead into a **DEFEAT** board showing the same three stats.

### Camera, Ready, HUD, Determinism, and State Export

Use a chase camera that stays behind and above the fencer, keeps the puppet and the beat ring readable, and never flips, shakes, clips through scenery, or enters either character model.

Open in a fully frozen Ready state with the English title, the controls, and **"Press Enter to Start"**. Enter starts the music and the first wave. `R` on either end board restores the exact initial Ready state.

Every frame, write the key state into a read-only debugging object `window.__arena_state`: phase, song clock seconds, current bar/beat, combo, multiplier, player HP, puppet HP, and the count of ON BEAT / OFF BEAT hits. This object must never change gameplay.

Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file. Never use `Math.random()` or any other source of randomness anywhere in the game.
