# UFO Defender — rescue credit and low-altitude pickup (Josh, Dec 21, 2026, ~3:45 AM)

Notes for Claude. Requirements, not implementation.

## 1. Passengers in the ship count as rescued

Josh: "We don't seem to be getting any credit for cows and people that we are saving in the ship itself. If they're saved at the end of the game when in the ship they should be counted as rescued."

- Cows and people aboard the ship at game end count as rescued in the final tally/score.
- Make the accounting visible to the player: aboard count during play, and end-of-game breakdown that includes shipboard rescues, so the credit is obvious rather than silent.

## 2. Low-altitude pickup

Josh: allow the ship to pick up people at a low altitude, as opposed to having to completely land.

- Pickup should trigger at low altitude near the person/cow, without requiring a full landing.
- Claude to propose the altitude/proximity window and how it reads to the player (cue when in pickup range), balancing ease against risk: low and slow near the ground should still feel exposed.
- Apply consistently to people and cows unless there's a design reason to differ; flag it if so.

## 3. Visual pass: vector fidelity, camera, ship, radar (Josh, ~3:56 AM)

- **Amp the vector fidelity up another level** across the game.
- **Pull the camera back a little** — slightly wider view.
- **Player ship: more streamlined, like a warship, less like a shuttle.**
- **Radar colors: UFOs orange, hunters red** — threat types distinguishable at a glance on radar.
- **Radar screen more embedded**, with a **slightly more embellished border** — it should feel built into the cockpit/console, not pasted on.

Keep readability first at Flip size: higher fidelity and embellishment shouldn't cost the player the ability to read ship, threats, and radar instantly. Report what changed with a screenshot/build Josh can judge.
