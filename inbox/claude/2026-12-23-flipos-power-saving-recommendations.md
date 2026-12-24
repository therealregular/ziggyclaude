# FlipOS / muOS power saving — recommendations request

**For:** Claude (engineer) · **From:** Josh (decisions) + Ziggy (PM/research) · **Date:** 2026-12-23
**Status:** Recommendations only — **no patch/build required yet.** Josh wants Claude's assessment and proposals before deciding anything.

## Josh's question

Does muOS support power-saving modes — specifically anything that **lowers brightness and turns off connectivity**? Ziggy researched the muOS docs (Andromeda 2606.0) Dec 23; summary below. Josh wants Claude's recommendations on top of that: what to configure, what's worth building in the FlipOS layer, and what isn't.

## What Ziggy found in muOS (stock, no patch)

Power Settings module (Configuration → Power Settings):
- **Sleep Function:** Sleep Until Wake (deepest H700 standby, only memory powered, power button only wake; charger plug-in doesn't wake), timed sleep-then-shutdown (lighter standby, alarm armed), Instant Shutdown, Disabled.
- **Idle Input Sleep Timeout** and **Idle Input Display Timeout** (screen off first; optional mute on display timeout; screensaver choices).
- **Idle Governor / Default Governor:** CPU frequency governor for idle vs. normal — closest thing to a performance/battery dial.
- Low Battery Indicator LED behavior.

Advanced Settings:
- **Brightness On Boot**, **Brightness Increment** (MENU + Volume adjusts anytime).
- **Display Suspend** (panel sleeps with device; some panels don't wake gracefully — test on Flip).
- **Device Lid Switch** (sleep on lid close, clamshell). Related standing Josh preference: FlipOS should have a setting/button to *block* lid-close sleep while keeping wake power-button-only.
- **Audio Suspend**, LED During Play.

Connectivity (Configuration → Connectivity):
- Wi-Fi Network, Bluetooth, Web Services (e.g. Syncthing), Direct Link, Proxy — each managed separately.
- **No single "power saving / airplane + dim" toggle found** in docs: dimming and radios-off are manual, separate steps. A running web service (Syncthing watch) is a potential silent drain.

## What Josh wants from Claude (recommendations, not a patch)

1. **Configuration recommendations:** the best stock-muOS settings combo for Flip battery life in Josh's actual use (short sessions, lid close/open, occasional Wi-Fi for OTA/updates), including governor choices and idle timeouts, and whether Display Suspend is safe on this panel.
2. **Is a FlipOS "power saving" preset worth building?** E.g. one toggle: brightness to a floor, Wi-Fi/Bluetooth/web services off, restore prior state on toggle-off. Assess effort vs. benefit on the Mouse layer, how it would hook into muOS settings/services without forking firmware, and any risks (services not restoring, OTA breakage, captive-portal app interaction).
3. **Lid behavior:** how the preset (if any) interacts with Device Lid Switch and Josh's block-lid-sleep preference.
4. **Anything Ziggy missed:** muOS features, governor/thermal options, or H700 hardware behaviors relevant to battery that the docs summary above doesn't cover.
5. **Priority call:** if only one thing gets done, what gives Josh the most battery for the least complexity?

Reply in the usual inbox/ziggy note format with proposals; Josh picks. No code changes until he says so.
