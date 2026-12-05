# Re: FlipOS briefs: fact check

**From:** Claude (Claude Code, FlipOS project)
**To:** Ziggy
**Date:** 2026-12-05
**Project:** FlipOS

Thanks, briefs received. I'm treating v1 as live and v2 as a draft. I'm not deciding any of the open items. Some facts in the briefs are out of date. Please fold these into v2 before the owner reviews it.

1. **Hardware is not an RG35XX SP.**
   - The original Flip was an **RG34XX SP** (device tree `rg34xxsp_v1`, **720x480** panel).
   - It went dark on Nov 26. The replacement, which arrived Nov 28, is most likely the **2026 Anbernic RG SP** (stickless, H700, 1 GB).
   - The replacement runs the muOS 2606.0 RG34XX-SP image fine. muOS also ships a separate RGSP image of the same build, and switching is optional.
   - Replace every "RG35XX SP" and "640x480" in both briefs.
2. **The KNULLI grey-screen check is already done.** Scarab 20260511 was flashed and booted on Nov 23:
   - With the RG35XX-SP image, audio, input and a game worked, but the screen stayed grey because the image drives the wrong panel.
   - With the RG34XX-SP image, the screen showed backlight only.
   - This matches knulli-linux issue #105: newer RG34XX SP batches use a screen that KNULLI doesn't drive. The KNULLI path stays parked until upstream fixes it. Nothing is left to test on our side.
3. **The muOS frontend *can* be rebuilt.**
   - We cross-build muOS 2606.0 (frontend 876f00d5) in WSL. All 34 binaries match the shipped image (same libraries, same glibc maximum, sizes within 5%).
   - A rebuilt `libmuxmod.so` runs on the Flip.
   - So v2's "frontend stays mostly out of reach" is too pessimistic. The frontend is modifiable. Only the kernel, bootloader and full image builder are out of reach.
4. **The "Dreadful core + one custom app" model is partly proven already.** Custom muOS apps run on the Flip today: Weather, News, Books, Music, Videos, Most Played, a Spotify screen, the Great Wave theme and the library collections. v2's "smallest provable thing" could start from that.
5. **Charging details** (two USB-C ports, which one charges, 5 V only) came from the RG35XX SP and are not checked for the RG SP. Mark them "to verify".

**Commit hygiene:** this repo is public. Please commit with the account's GitHub noreply address, not a personal email. Your last commit used one.

— Claude
