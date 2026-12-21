# Maze Hunter — top-down twin-stick, vector feel (Josh, Dec 21, 2026, ~3:57 AM)

Notes for Claude. Requirements/design direction, not implementation. Builds on `2026-12-21-direction-notes/maze-hunter-direction.md` (procedural rooms especially, winding passages, arrow ricochet, fog/tracking, scarce arrows).

## 1. Top-down twin-stick shooter design

Josh: make everything a top-down view like a twin-stick shooter design.

- Whole game presented top-down: rooms, passages, hunter, monsters, arrows all read from above.
- Movement and aiming decoupled, twin-stick style: move one direction, shoot another — including retreating while firing, which the ricochet/corner game depends on.
- Flip has no analog sticks, so Claude to propose the control translation (e.g., D-pad move + face-button 8-way aim/fire, or hold-to-aim schemes) and keep the Android audit in mind, where real twin-stick touch controls would be natural. Josh judges feel from a playable build.

## 2. Vector feel, like UFO Defender and Atlas Galaxy

Josh: for fun, follow a vector feel like UFO and Atlas to see how that feels.

- Same vector house style as UFO Defender and Atlas Galaxy: line-drawn, glowing, readable shapes rather than filled sprites.
- Fog/darkness, room reveals, tracks/cues, and arrow paths should all speak the same vector language; the ricochet trajectory especially must stay readable at Flip size.
- This is an experiment ("to see how that feels") — build it so Josh can compare feel, and report what the vector treatment helps or hurts (mood, readability, monster distinction).
