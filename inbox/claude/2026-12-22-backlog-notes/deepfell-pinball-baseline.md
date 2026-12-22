# Deepfell — pinball design baseline

Prepared Dec 22, 2026, for Josh and Ziggy to sketch from or send to Claude.
Status: research/recommendations. Sent to Claude Dec 22, 2026 at Josh's
direction, as part of the Dec 22 backlog-notes folder.

Starting point: restart the layout from the drawing board. First make a good,
readable, fun basic pinball table. Add Deepfell layers only after the basic
table proves itself kinetically.

This builds on the Dec 21 layout research in
`~/workspace/your_files/deepfall-pinball-layout-research.md` (ten reference
tables, three concepts). This document turns that research into a baseline
spec: proportions, a shot map, return rules, failure modes, and playtest
criteria.

---

## 1. The one-sentence design target

A fan-layout table with one upper deck and three ways to fall: the player
should always be able to name the next shot, a made shot should almost always
come back under control, and the ball should regularly travel sideways or
change level instead of only bouncing up and down.

## 2. Proportions to sketch with

Use ball diameter = 1 unit. Sketch on graph paper in ball-widths; it keeps
everyone honest about whether a lane actually fits.

- Playfield: roughly 19–21 ball-widths wide, 38–42 long (real table:
  20.25" × 42", ball 1-1/16"). On the Flip's 720×480 screen this means the
  playfield is portrait and the ball will be small; readability beats realism,
  so err toward the wide/short end and a slightly oversized ball.
- Flippers: about 3 ball-widths long. Resting tip gap about 1.3–1.9
  ball-widths — wide enough to drain, narrow enough that a trapped ball is
  safe. This gap is the difficulty dial for the whole table; tune it last,
  in tiny steps.
- Ramp mouths: 2 ball-widths = medium difficulty, 2.6 = easy. Below ~1.6
  reads as unfair, especially on a small screen. (Josh's current complaint —
  on-ramps very narrow and difficult — is exactly this failure.)
- Lanes (inlane/outlane/orbit channels): about 1.5 ball-widths.
- Top rollover lanes: about 2 ball-widths.
- Middle third of the playfield stays mostly empty. Shots live in the top
  third; the middle is travel space. Clutter in the middle truncates every
  shot and is the fastest way to make a table feel broken.
- Slope feel: a ball dropped from the top should take roughly 1.2–1.5
  seconds to reach the flippers. Faster than that and the player is reacting,
  not deciding.

## 3. Shot map baseline (8 major shots)

Modern tables converge on 6–10 shots: 1–3 ramps, 2–4 orbits/loops, 1–3
scoops/kickouts, 1–2 target banks. Baseline for Deepfell, left to right:

1. **Left orbit + spinner** — pass shot, feeds right inlane. The "rip it"
   shot; spinner gives speed feedback.
2. **Left ramp to upper deck** — the climb. Entrance in the strong part of
   the right flipper's arc (steep ramps belong in strong flipper angles,
   never at the weak extremes).
3. **Center gate** — bash target bank that lowers/opens to reveal a sinkhole
   behind it. Two-state centerpiece; future Deepfell layer-drop socket.
4. **Right scoop** — mode start / mystery; also the whirlpool exit. Kicks
   out to the right flipper, predictably, every time.
5. **Right ramp, wavy return** — loop shot back to right inlane; the
   repeatable combo shot. The waviness is visual identity, not difficulty.
6. **Right orbit** — pass shot feeding left inlane, with a diverter that can
   drop the ball into the bumper pocket instead.
7. **Drop-target bank** guarding a subway tunnel entrance — complete the
   bank, tunnel opens, ball emerges at the opposite inlane. The "secret
   passage" shot.
8. **Upper-deck flipper choice** — whirlpool bowl (spirals down, exits via
   scoop; laps build a multiplier) vs. trapdoor (drops through a tunnel to
   the opposite inlane). Two exits, player's choice, every visit.

Plus the furniture: plunger lane with a skill shot, three pop bumpers in a
pocket top-center fed by the orbits, two slingshots, inlane/outlane pairs.

Asymmetry is deliberate: left side climbs, right side loops, center falls.
The two flippers should not have mirrored jobs.

## 4. Return rules (where "flow" actually comes from)

- Classify every shot as **pass** (returns to opposite flipper) or **loop**
  (returns to same flipper) before sketching anything else. Baseline mix:
  roughly half pass, half loop, so the player is constantly re-aiming.
- A made shot returns the ball under control at least ~90% of the time.
  Danger comes from misses and rebounds, never from successes. If making a
  shot can drain you, players stop shooting it.
- Each flipper needs at least three meaningful shots it owns. If one flipper
  is just a pass-through, the table is half-designed.
- No shot may require shooting *through* the bumpers. Shots through bumpers
  are hell; bumpers are seasoning that injects chaos into a lane, not a
  gate.
- Bumpers stay away from the lower flippers. Low bumpers produce random,
  uncontrollable drains.
- Slingshots throw the ball across the table toward the opposite outlane —
  that is their job — so outlane posts/guides must give a skilled player a
  nudge-save chance. Tune outlane width before blaming the player.
- Orbit exits should lean inward: a ball carrying speed passes inside the
  outlane post into the inlane; a ball that lost the wall goes outside and
  drains. Speed is rewarded, sloppiness is punished, both legibly.

## 5. States beat stuff

One entrance with two or three behaviors across game states adds more variety
than three static entrances, and costs less screen:

- Center gate: closed = bash target, open = sinkhole. Two shots, one mouth.
- Right-orbit diverter: orbit or bumper pocket depending on lit state.
- Trapdoor/whirlpool: shortcuts in the basic game; layer descents later.
- Later, if the table still feels vertical: one upper flipper shooting an
  inner loop across the middle (Iron Maiden/Godzilla lineage). Horizontal
  circulation is the single biggest cure for "just up and down."

Pitfalls (trapdoor, whirlpool, sinkhole, abyss) must be telegraphed and
rewarding: the player wants to fall in, or can see the risk coming. The
abyss animation at the drain (Josh's Dec 21 note) is the telegraph for the
one pitfall that costs a ball — danger you can see, without obscuring
flipper play.

## 6. What doesn't work (failure modes to design against)

- **Narrow ramp mouths** (< ~1.6 ball-widths): reads as unfair, kills the
  ramp as a shot. Current Deepfell complaint; fix first.
- **Vertical-only trajectories**: every shot straight up, straight back =
  metronome. Cure: orbits, crossing habitrails, inner loops, subway exits
  on the opposite side.
- **Middle-third clutter**: bumpers/pegs mid-table truncate shots (NES
  Pinball problem).
- **Symmetrical shot map**: mirrored ramps make half the table redundant.
- **Success that drains**: made shots must return controlled.
- **Random drains**: low bumpers, slingshot-to-outlane with no save chance,
  unmarked pitfalls. Theft, not difficulty.
- **Maximalism on a small screen**: Twilight Zone has fourteen modes and a
  mini-playfield; on 3.4 inches that reads as mud. One centerpiece, eight
  shots, states over stuff.
- **Safe upper deck with no cost**: if the deck can't drain, it becomes a
  camping spot. Pay for safety up top with a timer (slowly opening pitfall)
  or a faster, drainier lower field (Black Knight bargain).
- **Procedural layout**: pinball is composed, not generated. Every element
  placed to feed a specific lane. Hand-author the geometry; tune by playing.
- **Art before kinetics**: if the grey-box isn't fun, no theme saves it.

## 7. Prototype order

1. Grey-box the shot map: flippers, eight shots, returns, upper deck,
   whirlpool, trapdoor, tunnel. No art, no modes, no scoring beyond
   shot counters.
2. Kinetic test (pass/fail): can Josh chain three made shots in a row
   without the ball ever feeling like it's just going up and down? Can he
   trap, aim, and call his shot on both flippers?
3. Tune in this order: ramp mouth widths → return paths → outlane fairness →
   flipper gap (last, tiny steps).
4. Only then: rules spine (each shot owns a progression track; completing
   tracks lights the center sinkhole), art, abyss animation, Deepfell
   layer sockets (center sinkhole, whirlpool, trapdoor become descents).

## 8. Playtest criteria for "the basic table works"

- A new player can name every shot's purpose within one ball.
- Made-shot controlled-return rate ≥ ~90% across a session.
- Both flippers get used for aimed shots, not just saves.
- Drains feel attributable: the player can say what they did wrong.
- Ball times vary: some quick drains, some long controlled sequences —
  not a uniform grind.
- Josh wants one more ball. That's the real metric; the rest is diagnostics.

## 9. Open decisions for Josh

- Concept confirmation: fan + upper deck (this baseline) vs. adding the
  inner-loop upper flipper from the start.
- Skill shot target: upper deck, a lit top lane, or the center gate.
- One active defensive verb (Magna-Save-style outlane magnet on a button)
  now or later, if drains feel unfair.
- Multiball: lock via center sinkhole (baseline assumption) or deferred.

## Sources

- Dec 21, 2026 layout research (ten reference tables): Medieval Madness,
  Attack from Mars, Monster Bash, Addams Family, Theatre of Magic, Cirqus
  Voltaire, White Water, Black Knight, Twilight Zone, Iron Maiden/Godzilla.
- Orbital Pinball Framework table planner (shot counts, pass/loop, ramp
  widths in ball units, bumper placement).
- Real-table proportions: 20.25" × 42" playfield, 1-1/16" ball, ~3"
  flippers, ~6.5° slope.
