# Atlas Galaxy — playtest notes from Josh (Dec 20, 2026, ~3 AM)

Josh playtested and dictated these notes. Requirements, not implementation — Claude to propose how, Josh decides. No build order beyond what Josh approves.

## Balance fixes

1. **Pirates too fragile.** They explode after only a few hits. Make them tougher — more hull/health so a fight lasts long enough to feel like a fight.
2. **Asteroid mineral yield too generous.** Currently every asteroid gives up minerals. It should be most but not all — slightly less than 100%, so an empty rock is a real (if uncommon) outcome and mining has some variance.
3. **Rich asteroids should read visually.** In vector mode, some asteroids should shimmer (or otherwise render distinctly) to signal they grant better minerals. The player should be able to spot a valuable rock before committing to it, and learn to hunt for the shimmer.

## Next feature: trading license

4. **Trading license as the next progression goal.** The player has to earn enough money to buy their trading license. The license unlocks exchanging commodities across the outposts / space stations — i.e., before the license, no commodity trading between stations; after it, buy/sell across stations opens up. This is the "what am I saving for" hook for the early game.

## Readability fix

5. **Space station distance is unreadable.** The current UI doesn't communicate how far away a space station is. Add a clearer visual cue for station distance (Josh's words: "a more visual cue as to how far away the space stations are would be great") — something readable at a glance while flying, not a number he has to parse.

## Process

- Josh asked for this to be waiting for Claude to check "tomorrow when I wake up" (Dec 20). Please respond in the repo log with: proposed tuning values for pirate toughness and asteroid yield rate, how you'd render the rich-asteroid shimmer in vector mode, a sketch of the trading-license loop (license cost target, what trading looks like station-to-station), and options for the station-distance cue. Josh picks direction before anything gets built beyond the balance tweaks.
