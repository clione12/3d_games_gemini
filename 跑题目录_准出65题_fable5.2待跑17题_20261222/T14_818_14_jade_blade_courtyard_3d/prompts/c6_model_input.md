# Jade Blade — C6 Model Input

## Task

Continue developing the current **Jade Blade** `index.html`. Do not rebuild a different game. Unless changed below, preserve the existing moonlit courtyard scene, the swordsman model and poses, movement and sprint, the mid-air leap restored only by landing or bamboo kick-off, the aerial dive slash, the retuned light chain, the charged sweep, the dash thrust, the combo cancel rules, block, parry with slow-motion riposte, guard break, inner energy with streak-tiered regeneration, the kill streak, the ultimate gauge and Sword Storm, the Brocade Blade elite and his third-hit parry, destructible bamboo, breakable lanterns and flame patches, the pack AI with ring positions and attack tokens, sabre grunts, spearmen, archers, the five-wave gauntlet, HP and HUD, Ready/Victory/Defeat/R reset, determinism, and the `window.__arena_state` export.

Keep the existing local classic Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

`index.html` must remain directly runnable by double-clicking it through `file://`, and the complete game must stay in this single `index.html`.

This round crowns the gauntlet with its final fight: the Bandit King takes the courtyard while his gang keeps pouring in, and the run ends with a full run report.

### Wave 6: The Bandit King

After wave 5 is cleared, a final wave 6 begins with its own banner. The **Bandit King** enters through the main gate: a broad, armored figure a head taller than any elite, wielding two sabres, with a large named boss health bar of `400` HP across the top of the screen.

His moveset, all with readable telegraphs:

- **Twin combo**: a three-slash dual-sabre string — telegraph `0.6` seconds, then slashes of `12 / 12 / 16` damage. The full string can be blocked, and each slash can be parried on its own timing; a parry staggers him for `1.0` second (shorter than a grunt's stagger).
- **Crossed-arm guard**: after being hit `4` times in a row within `2` seconds, he crosses both sabres and blocks the next player attack outright with a metallic flash, taking no damage from it; a charged sweep of level 2 breaks this guard and staggers him.
- **Leaping quake**: at fixed HP thresholds of `300` and `150`, he leaps at the player and slams both sabres down, sending a visible shockwave ring of radius `4` that deals `20` damage and knocks the player down unless the player is airborne or outside the ring when it lands.

### Reinforcements During the Boss

While he lives, fixed reinforcement squads enter on a schedule: at the fight's start, `2` sabre grunts and `1` spearman; each time the squad is fully wiped, the next identical squad enters `4` seconds later through a fixed gate rotation. Reinforcements use the existing pack AI and count toward the streak and the ultimate charge. The attack-token limit now covers the king and the adds together: at most `2` melee attackers mid-attack at once, of which the king always gets a token when he wants one.

### Frenzy at Half Health

When the Bandit King drops below `200` HP, he enters a frenzy for the rest of the fight: a visible red aura ignites around him, his movement and attack animations run about `1.3×` faster, his twin combo's telegraph shortens to `0.4` seconds, and the reinforcement squad grows to `3` sabre grunts and `1` spearman. The frenzy threshold, aura, and speed change must be observable in a single fight without instrumentation. With the numbers above, the wave-6 fight must remain genuinely winnable by a competent player using the tactics this game teaches.

### Victory, Defeat, and the Run Report

Killing the Bandit King ends the run: any surviving adds collapse, and a Victory sequence plays with a slow-motion final blow before the report appears. Defeat still triggers if player HP reaches `0` at any point.

The end screen — for both Victory and Defeat — becomes a full run report:

- Time spent on each wave `1–6`, in seconds, plus total time;
- `Best Streak`;
- Total parries performed;
- Total Sword Storms unleashed;
- Bamboo cut and lanterns broken.

Every figure must come from live tallies of the actual run (performing exactly three parries must show `3`).

### Full Regression

All prior systems must work during the boss fight exactly as specified in their own rounds: cancel rules, parry windows keyed to each attacker's own timing, guard break, streak tiers feeding regeneration and ultimate charge, elite parry of the chain's third hit (the wave-5 elite, not the king), destructible bamboo and lantern fire affecting both the king and the adds, and the pack-ring geometry re-forming as adds die and respawn. The removed aerial-leap refund must remain removed.

### HUD, State Export, and Reset

The HUD adds the boss bar with the frenzy state visibly marked. Extend `window.__arena_state` with `{ boss: { hp, frenzied, attackState }, waveTimes, parries, ults }`. `R` after Victory or Defeat resets the full six-wave run, the boss, reinforcement schedule, report tallies, bamboo, and lanterns to the initial state. Every reload and reset must reproduce identical waves, boss thresholds, reinforcement timing, and AI behavior. Never use `Math.random()` or any other source of randomness anywhere in the game.

Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file.
