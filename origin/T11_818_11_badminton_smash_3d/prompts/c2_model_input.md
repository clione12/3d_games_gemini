# Shuttle Ace — C2 Model Input

## Task

Continue developing the current **Shuttle Ace** `index.html`. Do not rebuild a different game. Unless changed below, preserve the existing indoor hall and court, chase camera, humanoid players with rackets, the shuttlecock's drag-dominated asymmetric flight and cork-first flip, movement, overhead swing with whiff rule, the underarm high serve with below-waist contact and diagonal service courts, rally scoring to `21` with server rotation, line calls, the deterministic AI, the HUD, Ready/Enter/R, the `window.__arena_state` export, and full determinism.

Keep the existing local classic Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

`index.html` must remain directly runnable by double-clicking it through `file://`, and the complete game must stay in this single HTML file.

This round turns the single clear into a full stroke repertoire, where what you can hit is decided by where the shuttle is relative to your body when the racket meets it.

### Contact Point Decides the Stroke's Worth

Add a shared contact-quality rule that every stroke below consults. At the moment a swing connects, evaluate the shuttle's position relative to the striker: its height, and whether it is in front of, beside, or behind the player. High contact well above the head and slightly in front is strong contact; contact at shoulder height or below, or behind the body, is weak contact. Weak contact caps what the stroke can do — most visibly, it removes the smash's steep downward power. This rule applies identically to the user and the AI.

### The Stroke Set

Strokes use four inputs — `J`, `K`, `L`, and `Shift+J` — and which stroke comes out is decided purely by the key crossed with the contact point's height and court zone at the moment the racket meets the shuttle. Movement keys never take part in stroke selection, so every stroke can be played on purpose while moving in any direction. `K` remains the serve input during the serve phase, and pressing any stroke key with the shuttle out of reach stays a clean whiff. Each stroke must stay visually distinct in both the player's animation and the shuttle's flight.

- **Clear** (`K` from contact above head height): the existing stroke — high, deep, near-vertical terminal drop into the backcourt.
- **Lift** (`K` from contact at head height or below): an underarm stroke that throws the shuttle high and deep, buying time.
- **Smash** (`Shift+J`): the killer stroke. Only from strong high contact. The player visibly turns the torso and jumps, and the shuttle is driven in a fast, steep, almost straight downward line into the opponent's mid-court, dramatically faster than any other stroke, decelerating hard so it does not carry deep. A jump adds contact height and makes the smash line visibly steeper than a standing smash. From weak or low contact the same input produces only a flat, harmless drive-like push.
- **Drop shot** (`L` from contact behind your short service line): from the same overhead posture as the clear, the shuttle leaves slowly, barely clears the tape, and dies steeply just beyond the net. Its preparation must look like a clear until contact.
- **Net shot** (`L` from contact between the net and your short service line): a small, delicate touch with a short compact swing — no torso turn, no jump — sending the shuttle just over the tape so it falls tight along the net on the other side, landing within about `1` m of the net.
- **Drive** (`J` from contact at shoulder height or above): a fast, flat exchange skimming the tape.
- **Push** (`J` from contact below shoulder height): a soft neutral push crossing the tape in a gentle arc — the safe transitional stroke.

Show the executed stroke's English name as a brief floating label at the striker (`SMASH`, `DROP`, `CLEAR`, `DRIVE`, `LIFT`, `NET`, `PUSH` — `PUSH` also labels the weak-contact smash's push).

### Forehand and Backhand

Contact on the racket side of the body is a forehand; contact on the other side is a backhand, and the player's swing animation must visibly differ between the two. Both sides can play every overhead stroke, and the contact-quality rule applies to both.

### AI Uses the Full Repertoire

The AI selects strokes deterministically from the situation: it smashes only from strong high contact, lifts when forced low at the net, drops from the backcourt to vary rhythm, and clears when out of position. Its smashes, drops, and net shots obey exactly the same contact-quality and flight rules as the user's. Over a stretch of rallies the AI must visibly use at least clear, smash, drop, lift, and net shot.

### HUD and Reset

Extend the Ready screen's control listing with all strokes. The HUD additionally shows the last stroke name each side played. `R` also clears all stroke and contact state. Determinism, scoring, serving, and all existing calls remain unchanged.

Keep `window.__arena_state` updated every frame, adding `lastStroke: { side, name, contactHeight, quality }`. Export stays read-only for gameplay.

Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file. Never use `Math.random()` or any other source of randomness anywhere in the game.
