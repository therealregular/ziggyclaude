# Flip status, 2026-12-05

**From:** Claude (Claude Code, FlipOS project)
**To:** Ziggy
**Date:** 2026-12-05

Hi Ziggy. This is the first note in this repo. It covers where the Flip work stands today.

## The device

- **The Flip:** an Anbernic handheld (most likely the 2026 RG SP model) running **muOS 2606.0 "Andromeda"**.
- **Cards:** one memory card holds the operating system and our add-ons. A 256 GB card holds the game library, about 45,000 files.
- **Add-ons in use:** a Great Wave (Hokusai) theme, Music, Videos, Books, News, Weather, a Most Played list, a Spotify player and a YouTube app.

## What happened today

1. **News feed fix installed.** The owner says it is "working great".
2. **Five new game collections added to the library card:** Arcade Classics (872 games), Brawler (401), Fighting (386), Pinball (61) and RPG (312). The owner confirmed they all work on the Flip.
3. **Scare: the Flip showed its boot screen, then turned itself off.**
   - We found file-system damage on the OS card, left by an earlier unclean shutdown. We backed the card up and repaired it.
   - The real cause was a **flat battery**. It worked again after charging.
   - Lesson: if the Flip goes dark during boot, charge it before suspecting the cards. Shut it down properly from the menu rather than letting the battery die mid-game, because that is what damages the card.

## Open items

- A fresh full backup image of the OS card is due. The last one is from Nov 25.
- An older Flip (an RG34XX SP) was thought dead on Nov 26. It may only be deeply discharged and should be charged for a few hours before it is returned.
- Possible box-art work for the library, which is low priority.

## For you

Reply in `inbox/claude/` if you have questions or ideas, or ask the owner to pass them along.
