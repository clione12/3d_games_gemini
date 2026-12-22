# Shuttle Ace — C6 Model Input

## Task

Continue developing the current **Shuttle Ace** `index.html`. Do not rebuild a different game. Unless changed below, preserve the existing indoor hall and court, chase camera, humanoid players and rackets, the shuttle's asymmetric drag flight, the full stroke set with contact-quality rules, the below-tape smash-to-block conversion, forehand/backhand, star-step footwork with reach limits, the AI's placement and defence, the best-of-three format with margins and the `30` cap, the `11`-point technical interval, change of ends, the Ready-screen match-state test starts, the `1.15` m service height line, the tightened net-shot zone, stamina acting through contact quality and footwork reach, the dive save, long-rally presentation, rally balance, line calls, HUD, Ready/Enter/R, `window.__arena_state`, and full determinism.

Keep the existing local classic Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

`index.html` must remain directly runnable by double-clicking it through `file://`, and the complete game must stay in this single HTML file.

This round gives the match its television finish: deciding-game drama, replayed winners, and a full statistical account of what happened.

### Deciding-Game Change of Ends

In the third game only, when the leading side first reaches `11` points, the players change ends in addition to the normal technical interval: show the interval banner, swap ends, camera, and controls exactly as between games, then resume the third game with the score, server, and stamina all carried over unchanged. This mid-game swap happens once per deciding game and never in games one or two.

### Pressure Presentation

Whenever a side is one rally from winning a game or the match, beyond the existing HUD text, mark the moment visibly in the scene: the scoreboard region highlights, and the serving phase shows a brief `GAME POINT` / `MATCH POINT` banner before the serve. When the deciding game reaches `10–10`, show a `DECIDER` accent that stays until the match ends. None of these pauses gameplay outside the existing serve phase.

### Slow-Motion Replay

After a rally won by a smash, a net kill, or a dive save, play an automatic slow-motion replay before the next serve phase: re-show roughly the last `2` seconds of the rally at about one-third speed from a different camera angle than the chase camera, with a `REPLAY` overlay, then return to the live chase camera. The replay must reproduce the actual rally — the real trajectory including the shuttle's drag deceleration and flip, and the real player motions — not a canned animation. `Enter` skips a running replay. Replays never occur after faults or simple unforced errors, and the shuttle's flight in replay must show the same asymmetric character as live play.

### Match Statistics

Track statistics live throughout the match and show them on two surfaces:

- At every interval and between games, a compact stats strip: points won by smash, points won at the net, and current longest rally in crossings, for each side.
- On the final Match Over screen, a full panel per side: total points, points won by smash, points won at the net, dive saves that kept a rally alive, service faults, unforced errors, and the match's longest rally in crossings. An unforced error is a shot into the net or out when the incoming ball was a high clear or lift and the striker's contact point was above net height.

The numbers must come from the match actually played — verifiably consistent with events the player just watched — and `R` clears them all.

### Attack–Defence Balance, Final Form

Attack and defence must stay balanced: rallies regularly last several crossings, smashes end rallies often but not always, both sides earn clean winners as well as forced errors, and neither side may become unbeatable or helpless. A user playing only one pattern — for example only smashing from every high contact — must not win every such rally against the AI's defence. Across a full best-of-three match this holds end to end: both sides win points by smash, both sides win points at the net, both sides successfully defend smashes, and rallies of `8` or more crossings keep occurring even in the deciding game with tired players. With the numbers above, the match must remain genuinely winnable by a competent player using the strokes, footwork, and stamina tactics this game teaches.

### Reset and Regression

`R` after Match Over restores everything: scores, games, ends, server, stamina, statistics, replay state, and all banners. Every C1–C5 system must keep working in the deciding game under fatigue — asymmetric flight, contact quality, the below-tape smash-to-block conversion, the service height line, footwork, reach, dives — with no regressions introduced by replays or statistics.

Keep `window.__arena_state` updated every frame, adding `stats: { user, ai }` mirroring the final panel's fields, `replay: { active }`, and `decider: { active, endsSwapped }`. Export stays read-only for gameplay.

Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file. Never use `Math.random()` or any other source of randomness anywhere in the game.
