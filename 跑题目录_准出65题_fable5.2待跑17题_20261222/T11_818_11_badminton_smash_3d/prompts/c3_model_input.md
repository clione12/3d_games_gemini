# Shuttle Ace — C3 Model Input

## Task

Continue developing the current **Shuttle Ace** `index.html`. Do not rebuild a different game. Unless changed below, preserve the existing indoor hall and court, chase camera, humanoid players and rackets, the shuttle's asymmetric drag flight and cork-first flip, the full stroke set on its per-stroke keys (clear, smash, drop, drive, lift, net shot, push) with floating stroke labels, the contact-quality rule tying stroke power to contact height and body-relative position, forehand/backhand animations, the underarm high serve and service courts, rally scoring to `21`, line calls, the deterministic AI, HUD, Ready/Enter/R, `window.__arena_state`, and full determinism.

Keep the existing local classic Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

`index.html` must remain directly runnable by double-clicking it through `file://`, and the complete game must stay in this single HTML file.

This round puts real badminton footwork under both players and teaches the AI to move you around the court.

### Star-Step Footwork

Replace uniform gliding with visible, situation-dependent footwork for both players. Movement across the court happens in recognizable steps along the eight court directions from a central base position, and the movement style must change with the situation:

- **Lunge to the net**: approaching a shuttle dying in the forecourt, the player finishes with a long forward lunge — rear leg extended, front knee bent, racket arm reaching — instead of running upright into the net.
- **Rear jump behind the shuttle**: to smash or clear a shuttle deep behind them, the player performs a backward scissor-style jump that gets the body behind the shuttle before swinging; a player who cannot get behind it in time is forced into weak contact by the existing contact-quality rule.
- **Defensive crouch**: while the opponent is about to smash, the defending player drops into a wide low stance, and returns played from this crouch are limited to lift, drive, or block-style short returns — never a smash.
- **Recovery to base**: after every stroke, the player visibly recovers a few steps towards their base position near the court center rather than standing where they hit.

Both players' feet must stay in contact with the floor except during jumps, without sliding while the legs are still, and without foot–floor interpenetration.

### Movement Reach and Being Beaten

Footwork has honest limits: a player far out of position cannot teleport to the shuttle. When the shuttle lands inside the court beyond the reachable distance, the point is simply lost with the normal IN call — clean winners must be possible for both sides.

### AI Court Craft

Upgrade the AI's stroke selection into deliberate placement:

- **Four-corner rotation**: the AI aims its clears, drops, and lifts at the four corners of the user's court and deterministically picks the corner farthest from the user's current position, visibly pulling the user front-to-back and side-to-side across consecutive strokes.
- **Punishing the net**: when the user plays a loose net shot that rises too high above the tape, the AI steps in and kills it downward at the net.
- **Smash pickup**: when the user smashes at the AI from strong contact, the AI drops into the defensive crouch and, when the smash is within its reach, returns it as a lift or block; smashes aimed well away from the AI's crouch position still win the point outright.

AI movement obeys the same footwork, reach, recovery, and crouch-return restrictions as the user.

### Rally Balance

Attack and defence must stay balanced: rallies regularly last several crossings, smashes end rallies often but not always, both sides earn clean winners as well as forced errors, and neither side may become unbeatable or helpless. A user playing only one pattern — for example only smashing from every high contact — must not win every such rally against the AI's defence.

### HUD and Reset

The HUD additionally shows the current rally's crossing count. `R` also restores both players' base positions and clears all footwork state. Determinism everywhere: identical inputs after a reload reproduce identical footwork, placement, and rallies.

Keep `window.__arena_state` updated every frame, adding `footwork: { user: { mode }, ai: { mode } }` where `mode` names the current movement state (`base`, `lunge`, `rearJump`, `crouch`, `recover`, `run`). Export stays read-only for gameplay.

Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file. Never use `Math.random()` or any other source of randomness anywhere in the game.
