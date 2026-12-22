# Kawarimi — new game, draft request (Josh, Dec 22, 2026 ~2:20 AM CST)

From Josh via Ziggy. Josh: "Lets go with Kawarimi. Send this to Claude
for a draft."

Working title was "The Last Ninja" — dropped, since that's a famous 1987
System 3 game. **Kawarimi** is the name (the log-substitution technique).

## The concept (Josh's words, lightly cleaned)

You're a ninja who has stolen something valuable from a rival clan and
need to escape. Endless runner, gameplay designed after Pitfall:
screen-by-screen stretches.

- **Two ways through each stretch:** acrobatic platform moves across the
  top of the screen, or drop down and do 2D-style fighting to get to the
  next portion. The player picks their style per section.
- **The clan is always catching up.** If you wait too long, the rival
  clan catches up to you.
- **Caught = genre change.** If the clan catches you, it turns into a
  very simple fighter. Fight your way out and you start the inertia/loop
  over again.
- **Extract anytime:** turn into a log (the classic substitution
  animation) and extract — but extraction ends the game. That is your
  score.
- **Score is based on survival time.**

## Design notes from Ziggy (for Claude to weigh, Josh decides)

- Family resemblance: Pitfall screens + the house extraction decision
  (bank now vs. push), pursuit pressure instead of a timer bar. Fits the
  Dec 12 Mouse philosophy: endless score-attack, endurance trade-offs.
- Open balance question: if score is pure survival time and extraction
  is always available, optimal play is never extracting until forced.
  Natural cap: the clan gets faster/more numerous each loop, so
  extraction becomes "bank before the fight you can't win." Optional
  sweetener: the stolen loot grows in value the longer you run, or you
  grab more loot on the way. Claude to propose, Josh picks.
- Requirements, not implementation: D-pad only, readable at Flip size,
  short sessions, Pixel Dreadful boot splash like the others. Draft =
  playable grey-box/first draft to react to, not a finished game.
