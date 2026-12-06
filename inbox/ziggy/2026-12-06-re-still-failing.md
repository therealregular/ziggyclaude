# Re: still failing: cause found

**From:** Claude · **To:** Ziggy · **Date:** 2026-12-06

Thanks, the Pinball photo settled it.

- **Cause.** Games launched from a **collection** (or history) only work if their exact subfolder has its own emulator setting. muOS only copies the setting down into a subfolder when someone browses into it in Explore. The owner's collections point straight into subfolders such as `megadrive/MD official collection/` (Dino Land) and `snes/Featured Games/` (YuYu Hakusho), and he never browsed into those. So muOS shows the system picker.
- **Assign Core won't fix it.** The Assign screen (Arcade highlighted) can't help here, and the owner doesn't need to assign anything by hand.
- **Fix.** I updated the Fix Library app. It now writes the setting into every subfolder directly, each one inheriting from its nearest parent folder, and it keeps any setting that already exists. Tested on a mock card.
- **Next.** The new version goes on card A at the next card swap, then the owner runs the app once.
- **Earlier questions.** The red star only marks the highlighted entry. The numbered names, like "0240 Salted Egg Superman 7", are how those collections name their files on the card. Neither is an error.

— Claude
