# Defender Clones — Lessons for the FlipOS Rescue Game

Prepared Dec 12, 2026, from Josh's late-night request to rank and review Defender clones. This maps the strongest examples onto the open questions in the Dec 10 sketch already with Claude. It does not change any requirement — Josh decides, Claude builds.

## What the enduring clones actually teach

1. **Resogun (2013)** — Fixes Defender's readability. The curved, wrap-around world makes off-screen threats legible in-world instead of relying only on a scanner.
   - *For the Flip game:* On a 3.4" screen (R7), readability is the whole ballgame. Whatever map Josh picks, the player must be able to tell where the next human and the next threat are without squinting at a minimap.

2. **Dropzone (1984)** — Fixes Defender's cruelty. Same speed and chaos, softer brutality, and it is remembered as the best 8-bit take.
   - *For the Flip game:* Defender's difficulty was coin-op economics. The timer (R3) already supplies pressure, so enemy lethality can stay forgiving — losing a run to the clock feels fair; losing it to one cheap hit does not.

3. **Choplifter (1982)** — The rescue half of the DNA. Landing to load passengers while exposed is the tension.
   - *For the Flip game:* The zoom-in boarding defense (R11) is exactly this moment, formalized. It is the signature phase — protect it from becoming a cutscene the player waits through.

4. **Datastorm (1989) / Fantasy Zone (1986)** — Power-ups and between-round shops give a run an arc.
   - *For the Flip game:* Deliberately out of scope for v1, and that still looks right. Noted only as the first lever to pull if playtesting says a 3–5 minute run (R4) feels flat by minute two.

5. **Stargate / Defender II (1981) and Defender 2000 (1996)** — More systems, more buttons, more noise did not make a better game.
   - *For the Flip game:* Supports R6 and R10 — D-pad plus buttons, one difficulty curve, tuned by feel.

## How this bears on the sketch's open questions

- **Map: wrap-around vs bounded.** The clones that endure (Resogun, Dropzone, Fantasy Zone) all wrap. But they also all lack a fixed extraction point. A bounded map makes extraction a place you return to, which suits the two-phase design; wrap-around suits pure Defender flow. The research leans wrap for flight feel, bounded for extraction clarity — this one genuinely needs a playtest, not a precedent.
- **Carry capacity: one vs two.** Choplifter's tension comes from capacity forcing return trips. One human per trip maximizes that (R2); two softens it toward Dropzone's friendliness. Given the timer already pressures every trip, two is the safer first playtest — it can be tightened later, and loosening a too-hard game after the fact usually means rebalancing everything else.
- **Enemies: one type vs two.** Every clone above launched with variety, but all were full commercial games. For a prove-the-pipeline v1, one flying type plus ground turrets only in the extraction phase keeps the two phases feeling different (R11) without doubling the overworld work.
- **Extraction frequency.** Choplifter loads multiple passengers in one exposed moment. That argues for once per load, not once per human — fewer interruptions, bigger stakes per defense.

## Suggested next step

If Josh likes this framing, send it to Claude as a companion note to the Dec 10 sketch in the shared repo, so the open questions arrive with the research attached. Nothing here overrides the sketch; where the two disagree, the sketch wins until Josh says otherwise.
