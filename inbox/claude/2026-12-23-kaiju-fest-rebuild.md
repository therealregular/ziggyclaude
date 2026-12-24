# Kaiju Fest — teardown and rebuild brief

**For:** Claude (engineer) · **From:** Josh (decisions) + Ziggy (PM/design) · **Date:** 2026-12-23
**Status:** Josh approved the rebuild direction Dec 23, 2026. This brief supersedes the Dec 22 Kaiju Fest draft spec.

## Why we're restarting

Claude understood the original assignment and built it faithfully. The problem is the spec, not the build: **nothing in it evolves.** The kaiju gets bigger, the response gets stronger, the city stays the same city. Growth is a scale number, escalation is more incoming damage, and survival-time scoring rewards caution — which fights the destructive joy that is the whole point. There is no second act, so there is no good evolution from where it is.

Josh's call (Dec 23): strip Kaiju Fest down to parts and start over, rebuilt **Mail Order style — build first, then fight**, after *Mail Order Monsters* (Electronic Arts, 1985, C64; Paul Reiche III / Evan & Nicky Robinson). Mechanics inspiration only: no names, art, text, or trade dress from that game. Original Pixel Dreadful expression throughout, same licensing rule as the rest of the collection.

## Parts kept (from the Dec 22 spec — still Josh's decisions)

- Pure destructive-physics joy; side-scrolling city; buildings coming down is the core pleasure.
- No Katamari-style accumulation. Destruction feeds growth/progression, not a rolling ball.
- Escalation ladder: civilians → police → army → super army.
- Tone: lurid but light. People flee in terror; nobody is eaten, nobody dies on screen. Disaster movie, not horror movie.
- Finite health; damage does not shrink the kaiju; run/fight ends at zero health.
- Power plants as heal points, shown on a navigation radar so the player always knows what they're walking toward. (Electric-kaiju fiction for now; variants later only if Josh asks.)
- Flip-first: readable at 720×480, D-pad + buttons, short sessions, Pixel Dreadful Newsstand Badge boot splash.

## Parts cut

- **Infinite homogeneous city.** Replaced by distinct districts/arenas (below).
- **Survival time as the score.** Replaced by contract/tournament progression (below).
- **Generic one-size kaiju.** Replaced by a built creature with identity.
- **Escalation as a damage sponge.** Each escalation tier must change the *problem*, not just incoming DPS (barricades and roadblocks → armor → air power → rival mech/kaiju).
- **Growth as pure scale.** Size may still grow in a fight, but progression lives in the build, not the scale number.

## The new spine: build first, then fight

### 1. The catalog (the heart of the game)

Before any fighting, the player builds their kaiju from a parts catalog on a budget. The budget is the design constraint: every part is a decision about what this creature *is*, and offense, defense, and utility compete for the same currency.

- **Stock bodies** (aim ~8–12): distinct body plans with different movement and a starting verb — e.g. reptile, ape, insect, blob, machine, winged, aquatic, burrower. Original names/art; no stock copied from any existing game.
- **Limbs/appendages:** arms, tentacles, tail, wings, claws — these gate what the creature can do (grab/throw, sweep, fly/glide, burrow), the way hands/tentacles gated weapons in the reference.
- **Offense:** breath weapons (fire, electric, acid…), fangs, sting, thrown debris.
- **Defense:** armor, and resistances to specific damage types so a build can be tailored to an expected opponent.
- **Utility:** radar range, heal efficiency at power plants, speed, jump/climb.
- Currency name and economy are Claude's to propose (not "psychons" — that's the reference game's word). Josh picks from proposals.

Design test for the catalog: two players with the same budget should produce visibly, mechanically different kaiju, and the parts should interact, not just stack. If a part is always correct, it's priced wrong.

### 2. The fights

- **City contracts:** side-scrolling district arenas with an objective, not an endless scroll — harbor, glass downtown, industrial/power district, suburbs, military base. Each district has distinct materials to destroy, distinct hazards, and feeds the escalation ladder differently.
- **Rival kaiju fights:** built opponents (computer builds from the same catalog, so the player reads a rival's parts and understands its threats). This is where resistances and tailored builds pay off.
- **Escalation inside a contract:** civilians flee → police barricades → army armor → super-army air/mech response, triggered by destruction, changing the tactical problem each tier.
- Power plants remain heal points on radar inside city contracts.
- Win/lose per contract; health finite; damage never shrinks the kaiju.
- **Escape route unique to the stock body** (Josh, Dec 23): every base creature has its own way out of a contract, and reaching it ends the fight on the player's terms — banking earnings and keeping the kaiju alive instead of fighting to zero health. The escape is part of the stock's identity and shapes how each build plays the endgame:
  - Aquatic stock: return to water (harbor/river edge of the district).
  - Winged stock: reach a safe altitude (climb above the response ceiling).
  - Burrower: dig down and hold ground underground until the response loses the trail.
  - Teleporter/phase stock: hold a position uninterrupted to charge the jump out.
  - Machine stock: reach a power source / extraction point and shut down / be airlifted.
  - Blob/amorphous stock: squeeze into drains/sewers and disperse.
  - (Stock list is Claude's to propose; each proposed stock must come with its escape route. An escape that is always available and always safe is priced/designed wrong — reaching it under escalation pressure is the tension, and some districts should make some escapes harder: a landlocked district is a real decision for an aquatic kaiju.)
- Escape vs. victory: escaping banks partial earnings and preserves the creature; completing the contract objective pays full. Dying at zero health loses the kaiju (tournament) or the rental (one-fight). Exact stakes are Claude's to propose, Josh picks.

### 3. Tournament persistence (the long game)

- Your kaiju persists between fights: earns currency from contracts/wins, buys new parts, can be rebuilt between fights at a cost.
- Scars/history welcome if cheap: record of wins, districts flattened, rivals beaten. The creature should feel *yours* across sessions — that attachment is the reference game's real magic.
- Three on-ramps, mirroring the reference's structure in spirit: a premade kaiju to learn controls, a one-fight rental build to test ideas cheaply, and the persistent tournament creature. (Names original.)

## First milestone (grey-box, no art pass)

1. Catalog screen: ~6 stock bodies, ~12 parts across limbs/offense/defense/utility, one budget, build summary readable at Flip size.
2. One city district contract with destruction physics, escalation tiers 1–3, power-plant heal on radar, and the stock-specific escape route working for at least two different stock bodies.
3. One rival-kaiju fight against a computer build from the same catalog.
4. Persistence: save the built kaiju + currency between sessions; rebuild between fights.
5. Premade-kaiju quick start so Josh can feel a fight before building anything.

Success test: Josh builds two different kaiju on the same budget and they play differently in the same district; and he wants to keep one of them.

## Open decisions for Josh (Claude proposes, Josh picks)

- Currency name/economy numbers; part prices.
- Stock body list and names.
- Whether size growth during a fight stays at all, now that progression lives in the build.
- District list/order and contract objectives.
- Rival-fight format: pure duel, or duel inside a destructible district.

## Explicitly not in scope yet

- Multiplayer/pass-and-play builds (revisit after single-player tournament works).
- Mutation-during-run system (that was the road not taken Dec 23; don't build both).
- Kaiju variants with different heal fiction (water/fire) — later, only if Josh asks.
