# Firetide (video game) — UI notes

**For:** Claude (engineer) · **From:** Josh (decisions) + Ziggy (PM) · **Date:** 2026-12-23
**Status:** Josh's Firetide notes Dec 23, 2026, after playing the build (Prime Convergence priming confirmed working as designed earlier today). Rules/gameplay stand as specced; these are presentation/UI notes.

## The notes

1. **More distinct borders, like old-school RPGs.** Frame the play areas, panels, and cards with pronounced decorative borders in the classic RPG manner — the screen should read as distinct framed regions (your hand, opponents, pot, action area), not floating elements. Pixel Dreadful register: penny-dreadful ornament meets old-school RPG window frames. Readable at Flip 720×480; borders must clarify layout, not eat play space.

2. **Move the dice to a modal window.** Dice rolls happen in a modal overlay window (framed, per note 1) that takes focus for the roll — doubles/end-of-hand drama gets its own stage — then dismisses back to the table. The dice are the hand timer, so the modal is also the tension beat: betting round ends → modal → roll → doubles ends the hand or play continues.

3. **Instructions from the start screen.** Add a button press on the start screen that opens the instructions (how to play: hand rankings, dice timer, action cards/spells, table progression). Instructions should be reachable before starting a game, dismissible back to the start screen, and readable at Flip size — paged/scrollable if needed, Claude proposes format.

## Open decisions for Josh (Claude proposes, Josh picks)

- Border style/ornament level.
- Dice modal behavior: auto-dismiss timing vs. button press to continue (button press preferred if it doesn't slow the loop — Josh playtests).
- Instructions format: single screen vs. paged.
