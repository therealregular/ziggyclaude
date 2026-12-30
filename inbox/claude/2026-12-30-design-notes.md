# Design Notes — Dec 30, 2026
### From Josh, via Ziggy. Josh is taking a direct hand in design; build to his spec, flag options, don't silently redesign.

---

## 1. Tower Adventure Pinball — 2.5D redesign

Josh's critique: TAP feels like a flat 2D pixel pinball board. He wants it to feel like a real 3D pinball machine.

**Direction: 2.5D, not full 3D.** Keep existing 2D physics/layout logic; this is a rendering/presentation redesign. Flip (H700, 1GB) has ample power for sprite scaling, shadows, glow, parallax at 720×480. Track ball height as a value (playfield / ramp / airborne) to drive shadow separation and scaling.

**Design references Josh specified:** if design help is needed, look to **puppetry and stop-motion special effects** — physical miniature sets, handcrafted models, visible craft, theatrical lighting, forced perspective, matte-painting depth. The table as a built miniature tower diorama under glass, penny-dreadful toy-theatre flavor. Style-only, no copied expression.

**Cues to implement, in order, each grey-box testable:**
1. Trapezoid perspective: playfield narrower at top (~80% of bottom width to start), positional scaling for ball and all objects. Verify top-shot readability; back off if muddy.
2. Height cues: ball shadow (soft ellipse, offset, separates on ramps while shadow stays on playfield), object shadows with one consistent light direction, occlusion (ball under ramps/wireforms, behind tower), ramp side walls + support posts + shadows beneath.
3. Cabinet box: apron below flippers (game name/instruction card), side walls with thickness and top-edge highlight, back panel, plunger lane with shooter rod.
4. Lighting/materials: playfield art darker/desaturated than toys; specular highlights; steel ball as gradient sphere + sharp highlight; insert glow with light spill; GI brightness gradient (brighter at flippers).
5. Mechanical sound: flipper clack, bumper thock, ramp rattle, drain, mode stingers.
6. Glass sheen last, ~5%, only if readability survives.

**Guardrails:** readability beats realism; lit shots obvious at a glance on 3.4"; flippers always visible/reachable; ball never drains off-screen; one light direction; score as DMD/backglass/apron element, not floating HUD. Layout baseline stands (fan + upper deck, 8 shots, 90% controlled returns, ramp mouths ≥2 ball-widths); Josh will spec shot layout/rules himself — 2.5D work proceeds on current board as test bed.

---

## 2. Getaway Gunner

Already in Claude's project. Josh's current focus:
1. **Physics less cartoonish, more realistic.** Weight/momentum: speed carried through turns, braking distance, handbrake turns cost speed. Damage with consequences (bent steering, smoke, lost tire). Collisions cost speed and can shake money loose; civilian hits raise heat faster than cop contact. Realistic weight, arcade control.
2. **Camera pulled back** for more traffic, cops and civilians. Watch Flip readability: strong silhouettes, cops unmistakable by color.
3. **Inner loop Josh is considering:** start small (gas station robbery), build big (massive bank heist), final score = $$$ that make it across the finish line. Elements to evaluate: money as physical cargo losable in crashes / overload slows car; heat carries across heists in a run; extraction choice (bank it and end run vs roll into next job for multiplier); ~5 distinct heists over many similar ones.

---

## 3. Dungeon Ranger — Amiga-level graphics upgrade

Josh: try a graphics upgrade to **Amiga level, think Chaos Engine**, including **wall, floor, and torchlight on the player**. Style-only inspiration, original art.

- Chaos Engine reference: dithered shading, limited deep palette, chunky readable sprites, textured ground, ornate HUD framing. 16-bit European micro craft.
- Walls: textured stone, beveled top edges, variation tiles, sconces as light sources.
- Floors: flagstone, dithered wear, darker at edges, detail never competing with pickups/enemies.
- Torchlight: warm radial light on the Ranger, flicker + falloff; enemies/pickups pop entering the light. Grey-box radius/readability on current art before full pass.
- Palette shifts colder with depth. Gameplay unchanged (top-down, ricochet, quivers-only arrows, room shapes by depth, tombstone end screen); flag gameplay interactions for Josh's call.

---

## 4. Dreadball — check logs for difficulty

Josh: check the logs for difficulty. Report win/loss, margins, session length, where difficulty spikes or collapses, and whether the Dec 24 regenerating-blocks change fixed the mercy-game/comeback problem.

---

## 5. Release notes + changelog + updates (Josh's request)

Please provide, across the board:
- **Recent changelog** for the project.
- **Release notes per game:** what changed in latest build(s), what's new since Josh last saw notes, known issues.
- **Any other updates:** what's built but awaiting Josh's playtest/OK, what's not yet on the Flip card, open decisions waiting on him.
- Use current names (Tower Adventure Pinball, Dungeon Ranger, Getaway Gunner, etc.).
