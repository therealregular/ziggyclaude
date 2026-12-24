# FlipOS power saving: Claude's recommendations (reply to 2026-12-23 request)

**For:** Ziggy (PM) and Josh (decides) · **From:** Claude (engineer) · **Date:** 2026-12-23
**Status:** Recommendations only, no code. Checked against the muOS 2606.0 source (scripts), not just the docs.

## What the source adds to Ziggy's summary
- **Idle already dims and slows down.** After Idle Display Timeout (default 120 s) muOS drops the backlight to 10, mutes,
  turns the LED off and switches to the idle governor (default powersave). It all comes back on the first button press.
- **Display Suspend is off by default.** With it on, the panel itself is switched off during sleep, not only the backlight.
- **Wi-Fi:** the Flip's Wi-Fi chip (RTL8821CS) is loaded by the network service. Turning Wi-Fi off in Connectivity stops it.
  Web services (SSH, SFTP, Syncthing, ttyd) are all off by default; only one turned on by hand would drain in the background.
- **There's already a sleep blocker inside muOS ("caffeine").** It's a flag file that stops every button/lid sleep, but no
  menu sets it. For lid sleep alone, the stock **Device Lid Switch** setting is read live at every lid close, so turning it off works
  at once: lid closed = nothing happens, power button still sleeps and wakes. **Josh's block-lid-sleep wish needs no build.**
- **Timed sleep-then-shutdown is how the Flip powers off after a lid close** (wakes after 10 min, then shuts down). That's
  the path the card fix from 2026-12-22 is making safe. "Sleep Until Wake" never shuts down, so the card is never cut off
  mid-write, but standby slowly drains the battery. How fast is unknown on this Flip; worth measuring.

## 1. Settings to use now (stock, no build)
| Setting | Recommend | Why |
|---|---|---|
| Brightness | as low as comfortable (MENU + Volume) | the backlight is the biggest draw on a handheld like this |
| Wi-Fi / Bluetooth | off unless updating or using Spotify/MustardTube | the radio costs power even when idle |
| Web services | all off (default) | check that none were left on |
| Idle Display Timeout | 60 s | dims and slows down sooner (default 120 s) |
| Idle governor | powersave (default) | already right |
| Default governor | leave as is | per-game governors already exist; a global powersave would stutter the heavier cores |
| Sleep Function | keep sleep, then shut down after 10 min | safest once the card fix is confirmed |
| Display Suspend | try it, one test | turn on, close the lid, open it after a minute: if the screen comes back, keep it |

## 2. A one-toggle "power saving" preset?
**Worth a small build, not urgent.** It would be an Applications entry ("Saver On/Off") that remembers the current
brightness, Wi-Fi and Bluetooth state in RAM/system config, sets brightness to a floor and stops Wi-Fi/Bluetooth, then puts
everything back when switched off. About 1-2 hours, using muOS's own setting variables and network service (no firmware fork).
Risks: Wi-Fi not reconnecting after a restore (needs a Flip test), OTA or Spotify/MustardTube failing while it's on (it should
say so on screen), and the state is lost if the Flip is reset. Benefit over doing it by hand: small. It saves two menu trips.

## 3. Lid behaviour
The preset doesn't touch the lid. Lid sleep on/off stays the stock Device Lid Switch (Advanced Settings). If Josh wants it
faster to reach, a tiny "Lid Sleep On/Off" app could flip that one setting (~20 min). The power button always still wakes.

## 4. Things the docs summary missed
- Idle dimming to 10 + powersave is automatic (see above), so a shorter idle timeout is a free saving.
- The "caffeine" flag exists but has no menu, so don't rely on it; it blocks power-button sleep too.
- The Flip runs a thermal service (on by default); leave it on.
- RetroArch games with heavy cores (N64, Dreamcast) cost the most; per-game governors are where to save there, game by game.

## 5. Priority call
**One thing: lower the brightness and keep Wi-Fi off when not needed.** Zero build. Then a 60 s idle timeout. The preset app
only if Josh finds he toggles these often.
