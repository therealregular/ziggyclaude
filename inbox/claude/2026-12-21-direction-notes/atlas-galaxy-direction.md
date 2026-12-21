# Atlas Galaxy — direction notes (Dec 21, 2026)

One of Josh's two strongest games right now. This appends his Dec 20–21 playtest notes with research on where the design is heading. Requirements, not implementation.

## What Josh has said

- **Pirates too fragile** (Dec 20): they explode after only a few hits; fights should last long enough to feel like fights.
- **Asteroid yield too generous** (Dec 20): every asteroid gives minerals; it should be most but not all, so an empty rock is a real outcome and mining has variance.
- **Rich asteroids should shimmer** (Dec 20): in vector mode, some asteroids render distinctly to signal better minerals, so the player learns to hunt the shimmer before committing.
- **Trading license as next progression goal** (Dec 20): earn enough to buy the license; it unlocks exchanging commodities across outposts/space stations. The "what am I saving for" hook.
- **Station distance unreadable** (Dec 20): needs a visual cue readable at a glance while flying, not a number to parse.
- **Way, way more asteroids** (Dec 21): the asteroid field should feel like a field. Substantial density increase, not a tweak.

## Where this is heading — research

Atlas is converging on the classic space-trading loop (mine → sell → upgrade → range farther), compressed for short Flip sessions. Three references map cleanly onto Josh's notes:

**Escape Velocity (1996) / Nova — the economy.** Six commodities, each world holds a fixed low/medium/high opinion of each, and the difference between opinions is the player's income. Prices don't move when you trade, so a good route stays good; the limits are cargo space and willingness to fly. Delivery/ferry jobs pay less but carry no market risk. Lessons for Atlas: (1) a small commodity set with legible per-station price bands beats a simulated market — the player should be able to *learn* the galaxy; (2) the trading license works as a gate between "sell what you mine" and "buy low, haul, sell high," which is exactly Josh's progression hook; (3) give the player price information in-game (bands on the map/station list) rather than forcing notebook-keeping, which EV famously lacked.

**Elite Dangerous mining — the asteroid field.** Mining there is a prospect-extract-collect-sell production line: hotspots concentrate specific materials, a pulse-wave analyser lights up rocks carrying deposits, prospector limpets report contents before you commit, and different extraction methods suit different deposits. The skill is site selection and process efficiency, with pirates as occasional pressure on a laden miner. Lessons for Atlas: (1) Josh's shimmer is the pulse-wave analyser — prospecting as a visual skill, not a menu; (2) density plus variance is the point: a dense field where most rocks pay a little, some pay nothing, and shimmering rocks pay a lot creates hunting behavior; (3) a full hold should create tension — pirates tougher (Josh's note) matter most when the player is carrying value home; (4) hotspots/zones within the field (rich core, sparse edge) give the field geography instead of uniform soup.

**Starflight (1986) — the long arc.** No set path: mine, fight, trade, talk, explore; income from minerals, artifacts, lifeforms, and recommending colony worlds; a slow-emerging larger mystery underneath. Lessons for Atlas, later: artifacts/rare finds as jackpot income distinct from bulk minerals, and knowledge itself as progression (learning where things are) alongside money. Not now — noted so early systems don't paint it into a corner.

## Design requirements distilled

1. **Field density with geography.** Way more asteroids, arranged so the field has texture: clusters, lanes, a richer core, sparser edges. Navigation and performance on the Flip are constraints, not afterthoughts. Report how density interacts with mineral income; rebalance yield so a fuller field doesn't just inflate the economy.
2. **Mining variance in three tiers.** Most rocks: small yield. Some: nothing. Shimmering rocks: rich. The player reads the field at a glance and chooses where to spend time and risk.
3. **Pirates as pressure, not targets.** Tougher hulls, fights with duration; threat scales with what the player is carrying or how deep in the field they are, so greed has a price. Escape should usually be possible; standing and fighting is a choice.
4. **Trading license economy.** Before the license: sell mined goods only. After: buy/sell commodities across stations with legible low/medium/high price bands per station, a small commodity set, routes the player can learn and exploit. Cargo capacity is the throttle. Claude to propose license cost target and commodity/price-band sketch for Josh's approval.
5. **Station distance at a glance.** A visual cue (size, brightness, ring, edge indicator — Claude proposes) readable while flying. Same treatment likely needed for other navigation targets; propose a consistent language.
6. **Session shape.** A satisfying loop inside a short session: launch, mine/hunt, decide how greedy to get, run home, sell, progress toward the license (then toward the next goal). Death/damage trade-offs over hard failure where possible, per Mouse philosophy.

## Open questions for Josh (via Claude's proposals)

- License cost and what the first post-license trade routes look like.
- Pirate toughness values and whether pirates specifically hunt laden players.
- Asteroid density multiple and yield rebalance.
- Station-distance cue options.
- What the goal after the trading license is (ship upgrades? cargo? range? artifacts?) — propose, don't build yet.
