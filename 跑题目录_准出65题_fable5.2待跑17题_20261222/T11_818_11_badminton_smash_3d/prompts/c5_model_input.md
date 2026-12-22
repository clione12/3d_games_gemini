# Shuttle Ace — C5 Model Input

## Task

Continue developing the current **Shuttle Ace** `index.html`. Do not rebuild a different game. Unless changed below, preserve the existing indoor hall and court, chase camera, humanoid players and rackets, the shuttle's asymmetric drag flight, the full stroke set with contact-quality rules, the below-tape smash-to-block conversion, forehand/backhand, star-step footwork, movement reach limits, AI placement and defence, the best-of-three format with `2`-point margins and the `30`-point cap, the `11`-point technical interval, change of ends, the Ready-screen match-state test starts, the `1.15` m service height line, the tightened net-shot zone, rally balance, line calls, HUD, Ready/Enter/R, `window.__arena_state`, and full determinism.

Keep the existing local classic Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

`index.html` must remain directly runnable by double-clicking it through `file://`, and the complete game must stay in this single HTML file.

This round makes the players' bodies mortal: stamina governs how hard they can attack and how far they can chase, and desperate rallies get a desperate answer.

### Stamina

Give each player a stamina pool shown as a bar next to their name in the HUD. Stamina drains from effortful actions and recovers when the body rests:

- A jump smash is the most expensive single action; a standing smash costs clearly less; rear jumps, lunges, and sustained running drain steadily; standing still and the time between rallies recover stamina slowly; the technical interval and change of ends recover a large amount.
- Consecutive jump smashes within one rally must drain visibly faster than the same number spread across rallies.

### Stamina Must Act Through Existing Systems

Low stamina must not be a separate damage number — it acts through the systems already in the game:

- **Through contact quality**: a tired player's jumps are lower, so a rear jump that used to establish strong high contact now reaches only weak contact, and the existing contact-quality rule turns the intended smash into the weak flat push it already produces from weak contact. The smash's speed and steepness therefore degrade because contact degrades.
- **Through footwork reach**: a tired player's movement and recovery slow down, shrinking the reachable distance, so corner placement that was retrievable at full stamina becomes a clean winner against a tired player.
- The same rules bind the AI: a tired AI must visibly stop jump-smashing every chance and start rationing its attacks. Both bars, both bodies, one rulebook.

### Dive Save

Add a dive: when the shuttle is about to land inside the court just beyond normal lunge reach, the player can launch a full-body dive — leaving their feet, extending flat, and sliding — to keep the rally alive with a simple upward block return. Its input is `Space`, listed on the Ready screen. A dive costs a large chunk of stamina, and after the slide the player must visibly climb back to their feet before they can move or swing again, leaving them badly exposed. A dive attempted with nearly empty stamina fails to reach as far. The AI dives under exactly the same rules when a rally-ending shot is barely beyond its footwork reach.

### Long Rally Presentation

When a single rally reaches `10` crossings, show a `LONG RALLY` banner briefly without freezing play, and from then on a live crossing counter stays visible until the rally ends. When such a rally ends, the winner's call is joined by the final crossing count. This is presentation only — no points, no rule changes.

### Balance Under Fatigue

Attack and defence must stay balanced: rallies regularly last several crossings, smashes end rallies often but not always, both sides earn clean winners as well as forced errors, and neither side may become unbeatable or helpless. A user playing only one pattern — for example only smashing from every high contact — must not win every such rally against the AI's defence. Under fatigue this means: a fresh player's smash is a genuine threat, a tired player must play placement instead of power, and matches must not collapse into either endless smash winners or endless retrieval. Both the user and the AI must be able to win rallies in both fresh and tired states.

### HUD and Reset

The Ready screen lists `Space` as the dive input. The HUD shows both stamina bars at all times and greys out or visibly dims the smash indication when the user's stamina is too low for an effective jump smash. `R` restores full stamina to both sides along with every existing reset item. Determinism holds: identical play reproduces identical stamina traces.

Keep `window.__arena_state` updated every frame, adding `stamina: { user, ai }`, `dive: { user, ai }`, and `rally: { crossings, longRally }`. Export stays read-only for gameplay.

Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file. Never use `Math.random()` or any other source of randomness anywhere in the game.
