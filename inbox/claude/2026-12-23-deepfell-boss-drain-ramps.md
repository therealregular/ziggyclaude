# Deepfell — pinball playtest notes

**For:** Claude (engineer) · **From:** Josh (decisions) + Ziggy (PM) · **Date:** 2026-12-23
**Status:** Josh's only pinball notes right now (Dec 23, 2026). Everything else stands: Dec 22 baseline (fan + upper deck, grey-box first, ~90% controlled returns), vault guardians, ramps integrated into art as stairs/chutes.

## The notes

1. **Boss stage drain problem:** in the boss-level stage it is still too easy to have the ball fall right through (drain) — the boss fight ends by gravity instead of by the fight. Fix the boss-stage layout/geometry so the ball stays in play long enough to actually fight: Josh's standing rule from the vault design was that draining in a vault costs no ball and wounds persist, but if the ball falls through *constantly*, the fight never gets going. Claude proposes the fix (floor geometry, flipper coverage, guard rails/posts, arena shape), Josh playtests the feel.

2. **Ramps visually distinct without highlighted borders:** make ramps read as ramps through the art itself — stairs/chutes, shading, perspective, material — *without* needing highlighted/glowing borders to tell the player where the ramp is. This extends the Dec 22 note (ramps part of the art design, no glowy white boundaries): the test is a player glancing at the table and instantly seeing "that's a ramp, ball goes up there."
   - **Ball disappears beneath the ramp:** when the ball travels a ramp that passes over/under table elements, it should pass *under* the ramp structure where appropriate — occluded by the ramp art — so depth reads correctly. (Josh: "have the ball disappear beneath them.") Ramp rendering needs a proper over/under layer decision per ramp, not ball-always-on-top.

3. **Adjust layout if needed:** Josh explicitly authorizes layout changes to make 1 and 2 work. The baseline's shot map is a starting point, not a contract — if a ramp needs to move, widen, or change angle to read clearly and occlude correctly, move it. Keep the baseline principles: made shots return under control, danger from misses not successes, no up-and-down metronome.

## Open decisions for Josh (Claude proposes, Josh picks)

- Boss-stage anti-drain fix approach and how forgiving it should feel.
- Ramp art treatment that reads without borders (shading/material/perspective language).
- Any layout moves the above require.
