# Jade Blade — C4 Model Input

## Task

Continue developing the current **Jade Blade** `index.html`. Do not rebuild a different game. Unless changed below, preserve the existing moonlit courtyard scene, the swordsman model and poses, movement and sprint, the mid-air leap and bamboo kick-off, the aerial dive slash, the three-hit light chain with target snap and hit-stop, the charged sweep, the dash thrust, the combo cancel rules, block, parry with slow-motion riposte, guard break, inner energy, the pack AI with ring positions and attack tokens, sabre grunts, spearmen, archers, HP and HUD, Ready/Victory/Defeat/R reset, determinism, and the `window.__arena_state` export.

Keep the existing local classic Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

`index.html` must remain directly runnable by double-clicking it through `file://`, and the complete game must stay in this single `index.html`.

This round restructures the battle into a longer five-wave gauntlet, retunes the numbers, tightens one aerial rule, and adds a kill-streak system that rewards relentless play.

### Five-Wave Gauntlet

REPLACE the current three-wave schedule with exactly five fixed waves:

- Wave 1: `4` sabre grunts;
- Wave 2: `3` sabre grunts and `2` spearmen;
- Wave 3: `4` sabre grunts and `2` archers;
- Wave 4: `3` sabre grunts, `2` spearmen, and `2` archers;
- Wave 5: `5` sabre grunts, `3` spearmen, and `3` archers.

Spawn gates and timing are fixed and deterministic; the "Wave N" banner, the `2`-second inter-wave pause, and Victory after the final wave all continue to work with the new count. The HUD wave display must reflect `1–5`. Nothing about the old three-wave schedule may remain reachable.

### Precise Retuning

CHANGE exactly these values and nothing else:

- Light chain damage from `8 / 8 / 14` to `6 / 6 / 18` — the first two hits weaker, the finisher heavier;
- A blocked melee hit now drains `20` inner energy instead of `15`;
- Holding block now drains `4` inner energy per second instead of `5`;
- The spearman's thrust now deals `18` damage instead of `14`.

All other damage numbers, ranges, telegraph timings, charge thresholds, and windows stay exactly as they are.

### Aerial Rule Tightening (Removal)

REMOVE the rule that striking an enemy with the aerial dive slash restores the mid-air leap. From this round on, the mid-air leap is restored only by landing on the ground or by a bamboo kick-off. Diving through an enemy and pressing `Space` again without touching down must do nothing. The dive slash itself, its damage, and its knockdown are unchanged — only the leap refund is gone, so the swordsman can no longer stay airborne indefinitely by bouncing dives off the crowd. Remove the refund path entirely rather than hiding it.

### Kill Streak

Add a kill-streak counter shown prominently in the HUD:

- Every enemy kill increases the streak by `1` and shows the count with a brief scale-up pop.
- If `6` seconds pass without a kill, the streak resets to `0`; the HUD shows a visible decay indicator (such as a draining ring or bar around the counter) so the player can see the reset coming.
- Taking any HP damage immediately drops the streak to half, rounded down.
- The streak feeds back into the fight through inner energy: at streak `3` or higher, inner-energy regeneration rises from `10` to `14` per second; at streak `6` or higher, to `18` per second. Losing streak tiers immediately returns regeneration to the matching rate.
- Track the highest streak reached in the run and show it on the Victory and Defeat screens as `Best Streak`.

The streak must count kills from any source — light chain, sweep, dash, dive, riposte — and its timing must be driven by the actual kill moments, not approximated per wave.

### HUD, State Export, and Reset

The HUD shows the five-wave progress, the streak counter with its decay indicator, and the retuned bars behaving under the new drain rates. Extend `window.__arena_state` with `{ streak, bestStreak, streakTimer }` in the player section and make `wave` span `1–5`. The Ready screen's control text stays accurate — it must not promise the removed aerial leap refund. `R` resets the streak, best streak, and the five-wave schedule to the start. Every reload and reset must reproduce identical waves and AI behavior. Never use `Math.random()` or any other source of randomness anywhere in the game.

Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file.
