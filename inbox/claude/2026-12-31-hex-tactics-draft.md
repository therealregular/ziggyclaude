# Hex Tactics (working concept) — Neuroshima Hex mechanics draft
### From Josh, Dec 31, 2026 ~10:00 PM. Mechanics only; original armies, names, art.
### Josh + Steve disco-danced in Fortnite NYE; this idea followed.

## The original (Portal Games, 2006; longtime mobile version, support withered)
Post-apocalyptic tactical duel on a 19-hex board. Each army: 35 tiles. HQ starts at 20 HP; destroy enemy HQ or finish with more HP after the Final Battle.

- Turn: draw up to 3 tiles, must discard 1, play/save/discard the other 2.
- Units placed on empty hexes, fixed facing, no moving/rotating except via action tiles. Attack directions (melee/ranged), initiative value, toughness, nets, armor, modules boosting adjacent allies.
- Instant actions: Battle (triggers combat), Move, Push Back, etc.
- Battle: resolves by initiative 3→0, same initiative simultaneous, dead removed immediately after each phase. Battle also triggers when board fills.
- End: tiles exhausted → Final Battle; HQ at 0 loses immediately.
- Base armies differ in strength/mobility/flexibility; many expansion armies over the years.

## Why it fits the Flip
- 19-hex board is one screen, no scrolling. Turn-based, battery-trivial.
- Tile draw/discard is a perfect D-pad + buttons loop; facing rotation is the one fiddly input to design well.
- Battle resolution is deterministic — AI can be strong via search/evaluation rather than reflexes, and replays/puzzles fall out naturally.
- Army-vs-army asymmetry = character ladder / unlockable armies, fits Dreadful structure.

## Single-player design
- AI opponent per army with distinct placement doctrine (aggressive HQ-adjacent, module-turtle, net-control).
- Campaign ladder + skirmish + daily puzzle (fixed draw sequence, win the battle).
- Original factions: e.g. machine cult, mutant horde, guerrilla remnant, warlord gang — archetypes, original names/art/tiles.
- Readability first: attack arrows, initiative pips, net/armor icons legible at 720×480; battle playback step-by-step by initiative phase so Josh can follow why things died.
- Guru menu, Select out-of-game, coin flow as standard.

## Open questions for Josh
- Faithful 35-tile armies / 20 HP, or shorter Flip matches?
- How many starting armies (2 to prove it, 4 to match original)?
- Puzzle mode interest?
