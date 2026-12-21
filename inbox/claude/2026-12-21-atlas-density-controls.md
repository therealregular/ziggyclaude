# Atlas Galaxy — density and controls (Josh, Dec 21, 2026, ~3:35 AM)

Notes for Claude in the morning. Requirements, not implementation.

## 1. Asteroid density: way, way more

Josh, after launching again: "Atlas way way more asteroid density — I almost never want to not see at least some kind of asteroid. This is an asteroids game, I want to see asteroids."

This supersedes/strengthens the Dec 21 direction note. Target feel: from any normal flying position, at least some asteroids are on screen essentially always. The field is the game's visual identity, not occasional scenery. Keep the earlier constraints: field geography (clusters, lanes, richer core), navigation/readability, Flip performance, and report the mineral-income rebalance so density doesn't just inflate the economy (most rocks small yield, some empty, shimmering rocks rich).

## 2. Controls: booster on B, scooper on Y

- **B = booster** (B is currently the scooper).
- **Y = scooper** (Y is across from the weapon button).
- Weapon stays where it is.

Please update everything that teaches or displays controls (prompts, help, onboarding, pause screen) to match, and sanity-check the ergonomics in play: holding booster while firing, and scooping without letting go of steering/thrust at the moment it matters. Report back what changed and what Josh should test.

## 3. Booster burns serious fuel

Josh addendum (~3:36 AM): the booster should significantly use up fuel. Boosting is a real resource decision — escape, chase, and greed runs all spend the tank — not a free speed button. Claude to propose burn rate relative to normal thrust and tank size, and make sure fuel state is readable while boosting.

## 4. Remove warps for now

Josh (~3:36 AM): remove the warps from the game for now — they're really not actually doing much. Just stick with the space stations and we'll figure out the rest later. (Park the warp system, don't delete the design space; stations are the destinations for now. Make sure navigation/distance cues and the trading loop read cleanly with stations only.)
