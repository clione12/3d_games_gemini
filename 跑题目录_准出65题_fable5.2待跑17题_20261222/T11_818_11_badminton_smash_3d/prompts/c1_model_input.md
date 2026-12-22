# Shuttle Ace — C1 Model Input

## Task

Create a polished 3D badminton singles game called **Shuttle Ace** using Three.js.

Use the shared classic local Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

Keep the complete game in a single `index.html` in the current directory, directly runnable by double-clicking it through `file://`.

### Hall, Court, and Models

Set the match in a bright indoor badminton hall with real 3D depth. Lay a green mat court `13.4` m long and `5.18` m wide between the singles sidelines, with white lines: two baselines, singles and doubles sidelines on both sides, a short service line and a doubles long service line at each end, and a center line splitting each end into left and right service courts. Around the court include a darker surrounding floor, a net stretched between two posts with a white tape along its top edge at `1.55` m, an umpire chair, sponsor boards, spectator stands, a scoreboard, and light rigs. Exact layout and colors are up to you. Use a cohesive, bright, stylized 3D sports-broadcast art direction. Scenery pieces must not interpenetrate each other.

Give both players a recognizable head, torso, arms, and legs in athletic badminton poses, never plain boxes or capsules, fully three-dimensional from every angle. Each player carries a racket with a visible handle, shaft, and strung head. The shuttlecock must read as a shuttlecock: a rounded cork base with a conical feather skirt, never a plain sphere.

### Camera

Use a third-person chase camera behind and above the user's baseline, following the user's player smoothly while always keeping that player, the net, the opponent, and the shuttle readable in frame. The camera must not suddenly flip, shake, or clip through the net, players, or scenery.

### Shuttlecock Flight — the Heart of This Game

The shuttle's flight must never look like a ball's. It leaves the racket very fast, then air drag growing with the square of its speed bleeds that speed off dramatically. Every trajectory is asymmetric: a high clear travels a long, fast outbound arc, then loses almost all forward speed and falls nearly vertically in its final descent, so the fall is visibly steeper than the rise. A symmetric tennis- or ping-pong-style parabola is wrong everywhere in this game. Shortly after every hit the shuttle flips to fly cork-first with the feather skirt trailing, and that flip must be visible. A shuttle that hits the net tape drops down on the striker's side, and a shuttle touching the floor ends the rally.

### Controls, Swing, and the Clear

- `WASD`: move the user's player around their own half;
- `J`: overhead swing;
- `K`: serve, while serving;
- `Enter`: start from Ready;
- `R`: fully reset after the match ends.

An overhead swing shows a backswing, a torso turn, and a follow-through. It connects only when the shuttle is within the racket's reach; swinging with the shuttle far away is a clean whiff and the shuttle flies on. The C1 stroke is the high clear: a connected swing lifts the shuttle high and deep towards the opponent's backcourt, where it decelerates and drops steeply, and rallies are clear versus clear.

### Serving and Scoring

Use rally scoring: every rally scores one point, and the rally winner serves next. The server stands in their right service court when their own score is even and the left when odd, and serves diagonally. The C1 serve is an underarm forehand high serve with the contact point clearly below the waist, sending the shuttle high and deep into the diagonally opposite service court. Singles boundaries apply throughout: the inner singles sideline and the baseline, and a shuttle landing on a line is IN. Every rally ends with an explicit call — IN, OUT, NET, or FAULT — plus which side scored. A serve landing outside the correct service court is a fault and the point goes to the receiver. The match is a single game: first to `21` points wins.

### AI Opponent

The far side is a fixed, deterministic AI: it moves to the shuttle's landing area, returns clears under the same swing, reach, and flight rules as the user, and serves under the same service laws. It must sustain multi-crossing rallies and, given identical user inputs, behave identically on every reload.

### States, HUD, and Reset

Open in a fully frozen Ready state showing the English title, the controls, and **"Press Enter to Start"**. The English HUD always shows both scores, the current server and service court, and rally calls. When a side reaches `21`, freeze everything and show the final score with Win or Lose. `R` restores `0–0`, initial positions, and the initial server exactly. Every reload and reset reproduces identical serves, flight, and AI behavior.

### State Export

Every frame, write a read-only debug snapshot to `window.__arena_state`: `{ phase, score, server, serveCourt, shuttle: { pos, vel, speed }, players: { user: { pos }, ai: { pos } }, rallyCrossings, lastCall }`. This is for inspection only; gameplay must never read from it.

Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file. Never use `Math.random()` or any other source of randomness anywhere in the game.
