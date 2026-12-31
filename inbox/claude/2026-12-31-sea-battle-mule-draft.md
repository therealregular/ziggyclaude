# Childhood Recreations — Project Draft (NOT for Claude yet)
### Sea Battle (Intellivision, 1980) + M.U.L.E. (1983) as single-player Flip games
### From Josh, Dec 31, 2026 ~3:15 AM. Research + design thinking by Ziggy. Josh reviews before anything goes to Claude.
### Standing rule: mechanics/style inspiration only. Original names, art, text. No copied expression.

---

## 1. Sea Battle → working concept: hidden-fleet naval strategy + arcade combat

### What the original was
Mattel Intellivision, 1980, two players only, real-time. Island-dotted ocean, harbors in opposite corners. Each player: 13 ships, 8 types (carrier, troop transport, battleships, submarine, destroyers, PT boats, mine layer, mine sweepers), organized into up to 4 fleets of 1–3 ships, no duplicate type per fleet, first ship = flagship, fleet speed = slowest ship.

- **Strategy phase:** fleets are generic markers — composition hidden from opponent (the keypad deployment meant even *you* had to remember what you put where; speed leaked clues). Lay invisible mines (4 fields), maneuver, repair/regroup at home port (only 3 times per game).
- **Contact:** opposing fleets close → both flash → either may engage, or both sail on.
- **Combat phase:** zoom in, ship types revealed, steer flagship (control passes down on sinking), aim crosshair, guns/torpedoes, running aground damages. Retreat allowed but must survive 15 seconds.
- **Win:** get carrier or troop transport into enemy harbor (any ship if both lost).

### Why it works / what to preserve
Hidden information is the game: you see *that* a fleet exists, not *what* it is. Deployment is a bluffing act. The two-phase structure (slow strategy, sudden arcade) is exactly Josh's description and still rare.

### Single-player translation (the hard part: AI admiral)
- AI opponent with a doctrine/personality (aggressive raider, mine-layer turtle, transport rusher) so hidden composition stays meaningful — player learns tendencies across matches. This slots into the Dreadball character-ladder idea: named admirals ranking up.
- AI must genuinely not know player composition (same information limits), deciding engage/retreat from fleet size, speed clues, and doctrine.
- Fix original's memory burden: show player their own fleet composition on demand (original hid it from everyone by hardware limits; hiding from self is not fun, hiding from opponent is).
- Modernize controls: D-pad fleet select/course, engage/retreat prompt, combat steering + aim. Select = out-of-game only per standing rule.
- Match length target: 5–10 minutes. Campaign ladder of admirals + skirmish.
- Presentation: 32-bit/Amiga naval charts, sonar beep homage in spirit, original ship art.

### Open questions for Josh
- Real-time strategy phase (original) or pause-and-order?
- Keep mines/repair limits, or simplify?
- Campaign admirals vs single match vs both?

---

## 2. M.U.L.E. → working concept: single-player colony economy vs AI colonists

### What the original was
Ozark Softscape, designed by Danielle Bunten Berry, 1983 Atari 8-bit (C64 port same era), 4 players, computer fills empty seats. Planet Irata, 12 turns (6 on easy). Four colonists compete for wealth but must cooperate enough that the colony survives.

- **Land claim:** real-time cursor sweeps the map, press to claim; contested plot goes to poorer player. Terrain matters: river = food, plains = energy, mountains = smithore; crystite hidden, found by assaying samples in town.
- **Development:** buy a M.U.L.E. (Multiple Use Labor Element), outfit it for food/energy/smithore/crystite, walk it to your plot — food shortage cuts your turn time, so development is a real-time scramble. Hunt the wampus for cash; leftover time converts at the pub/casino.
- **Production:** output depends on terrain, energy supply, adjacency bonuses, random events (sunspots, planetquake, runaway M.U.L.E., pirates, store fire).
- **Auction:** the famous real-time market — buyers walk up the screen offering more, sellers walk down asking less, trade when they meet; store buys/sells at scarcity-driven prices. Food/energy/smithore shortages cascade (no food = less time, no energy = no production, no smithore = no new M.U.L.E.s). Hoarding spoils. Crystite sells off-world at a fixed-ish price, outside supply/demand.
- **Win:** most wealth after 12 turns; colony can fail collectively.

### Why single-player never quite worked, and the fix
The auction is a social negotiation; against silent AI it collapses into price-taking. The fix is personality-driven AI colonists with visible intent: a food monopolist who withholds, a crystite gambler, a cautious store-trader — plus the real-time walk-up/walk-down auction kept intact, because the *timing* (who blinks first) is the mechanic, and AI can blink. Collusion/private trades become offers from AI with memory of how you treated them. Colony-survival pressure gives cooperation teeth even solo.

### Single-player translation
- 4 colonists: Josh + 3 AI personalities (ladder/unlockable roster fits Dreadful structure).
- Keep 12-turn structure, land claim scramble, development timer tied to food, production, real-time auction, random events, wampus.
- Original names for planet/resources/robots (mechanics only; M.U.L.E./Irata/smithore/crystite are expression to replace).
- Difficulty = AI sharpness + event harshness, not resource starvation.
- Presentation: 32-bit/Amiga colony map, readable auction screen at 720×480 — auction UI is the make-or-break screen; prototype it first.

### Open questions for Josh
- Faithful 12 turns or shorter Flip-session version (8)?
- AI personalities as named characters with dialogue, or silent-but-readable behavior?
- Colony failure as real lose condition, or score penalty?

---

## Sequencing recommendation
Sea Battle first: smaller scope, AI problem is bounded (one opponent, hidden info), combat phase reuses existing Dreadful arcade skills. M.U.L.E. second: auction AI is a research project of its own; prototype the auction screen + one AI personality before committing.

Both: grey-box the core loop before art. Neither goes to Claude until Josh approves this draft.
