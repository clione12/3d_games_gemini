# Shuttle Ace — C4 Model Input

## Task

Continue developing the current **Shuttle Ace** `index.html`. Do not rebuild a different game. Unless changed below, preserve the existing indoor hall and court, chase camera, humanoid players and rackets, the shuttle's asymmetric drag flight, the full stroke set on its per-stroke keys with contact-quality rules and labels, forehand/backhand, star-step footwork (lunge, rear jump, defensive crouch, recovery), movement reach limits, the AI's four-corner placement, net kills and smash pickups, rally balance, line calls, serving laws, HUD, Ready/Enter/R, `window.__arena_state`, and full determinism.

Keep the existing local classic Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

`index.html` must remain directly runnable by double-clicking it through `file://`, and the complete game must stay in this single HTML file.

This round replaces the single game with a real match format and tightens several rules with exact values.

### Best of Three Games

CHANGE the match format: the single game to `21` is replaced by a best-of-three match. Each game is rally scoring to `21` points, but a game is only won with a margin of at least `2`; at `20–20` play continues until one side leads by `2`, and at `29–29` the next point wins the game at `30`. The first side to win `2` games wins the match. The old sudden-end at exactly `21` must be completely gone.

- **Interval**: when the leading side reaches `11` points within a game, play a `5`-second technical interval with an `INTERVAL` banner; `Enter` skips it.
- **Change of ends**: between games, show a `GAME` banner with the game score, swap the two players' ends, and swap the camera and controls so the user still plays from the near side. The next game starts at `0–0`, served by the winner of the previous game.
- The HUD now shows games won beside the point score, and shows `GAME POINT` or `MATCH POINT` whenever the leading side is one rally from taking the game or the match.

### Match-State Test Starts

On the Ready screen: holding `1` while pressing `Enter` starts game 1 with the score at `9–9`; holding `2` starts game 2 (games `1–0`); holding `3` starts the deciding game 3 (games `1–1`) at `9–9`. Normal `Enter` starts a fresh match. These starts must use the full normal rule set. In every test start the user is the side leading in games where a lead exists and the user serves next; list the three starts on the Ready screen.

### Service Height Line

CHANGE the serve legality presentation: instead of judging only "below the waist", render a fixed legal service height as a thin horizontal guide line at `1.15` m across the server's position, visible only during the serve phase. A serve struck with the shuttle's contact point above this line is an immediate `SERVICE FAULT` and the receiver scores. The below-waist wording disappears from the Ready screen in favor of the height line. The same rule and the same visible line apply to the AI's serves.

### Low Contact Can No Longer Smash

REMOVE the C2 leniency that allowed a smash input from any contact to still produce a stroke. From now on, below net height, the smash input is converted into a defensive block: a soft underarm push that just clears the net, with no downward power at all. The only strokes available from below-tape contact are lift, drive, block, or net shot, and the player's animation must show an underarm or side-arm action, never the overhead smash motion. There must be no leftover code path that turns a below-tape contact into any downward-directed hit.

### Precision Adjustments

Make exactly these tuning changes and nothing else:

- The net shot's landing zone tightens from within `1` m of the net to within `0.6` m; a successful net shot must visibly die closer to the net than before.
- The technical-interval and change-of-ends banners freeze all gameplay completely — shuttle, players, and AI — for their full duration.
- After a fault of any kind, the explicit call stays on screen for `1.5` seconds before the next serve phase begins.

### Reset and Regression

`R` after the match restores the full match state: `0–0` in points and games, initial ends, initial server, and all interval state. All C1–C3 systems — asymmetric flight, contact quality, stroke set, footwork modes, AI placement, reach limits — must keep working unchanged inside the new match format, in every game including a third game.

Keep `window.__arena_state` updated every frame, adding `match: { gamesWon, gamePoint, matchPoint, interval, ends }` and `serve: { heightLineY, lastServeContactY }`. Export stays read-only for gameplay.

Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file. Never use `Math.random()` or any other source of randomness anywhere in the game.
