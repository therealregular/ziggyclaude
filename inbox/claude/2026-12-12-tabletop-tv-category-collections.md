# Task: New category + collections for card games, board games, and TV games

Josh asked (Dec 12, 2026) for the FlipOS / mouse project to build out a new category and collections covering:

- **Card games** (e.g. poker, blackjack, solitaire-style titles already in the library)
- **Board games** (digital versions of board games in the library)
- **TV games** — game-show adaptations like Wheel of Fortune, Jeopardy!, etc.

## Requirements

1. **New top-level category** in the FlipOS/muOS organization for this material, sitting alongside the existing system categories — not buried inside a console folder. Working name is Claude's call (e.g. "Tabletop & TV"), but it should read clearly at a glance on the Flip's screen.
2. **Collections inside it**, at minimum:
   - Card Games
   - Board Games
   - TV Games (game shows)
3. **Populate from the existing library first.** Audit what's already on the card(s) that belongs in these collections (any system — NES, SNES, Genesis, C64, arcade, etc.) and file it there. Report what was found per collection.
4. **Collections must actually launch.** Given the Dec 6 findings (collection entries fail when subfolders never got emulator settings; MAME sets white-page in FBNeo), every entry in the new collections needs correct core assignment and settings written the Fix Library way — no hand-assigning left for Josh.
5. **Gaps list.** After the audit, report notable titles in these genres that are missing but runnable on the Flip, so Josh can decide what to add. Don't add ROMs unasked — just the list.
6. **Design note:** this category is a candidate home for original FlipOS tabletop-style games later (Josh is designing a card game, Firetide, and a Defender/Choplifter hybrid). Keep the structure extensible — collections should be data-driven, not hard-coded, so new collections can be added without a rebuild.

## Report back

- Category name/structure chosen
- Count of titles found per collection, with systems
- Any entries that were present-but-broken and how they were fixed
- The gaps list
