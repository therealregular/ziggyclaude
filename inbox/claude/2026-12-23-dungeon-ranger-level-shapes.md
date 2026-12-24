# Dungeon Ranger — level progression note

**For:** Claude (engineer) · **From:** Josh (decisions) + Ziggy (PM) · **Date:** 2026-12-23
**Status:** Josh's only note for Dungeon Ranger right now (Dec 23, 2026). Everything else about the game stands as previously specced/built; this note is about level progression only.

## The note

**Slowly progress the levels to be more chaotic and complex — layer in different room shapes as levels advance:**

- Octagons
- Circles
- Triangles
- Halls with bent elbows (L-shaped / dogleg corridors)
- Etc. — Claude proposes the full shape vocabulary and the order they layer in; Josh picks.

## Design intent (Ziggy's read, for Claude to build against)

- **Slowly** is the operative word: early levels stay simple and readable (rectangular rooms, straight halls) so the player learns movement, ricochet angles, and monster behavior on clean geometry. New shapes arrive one at a time, each changing how a room plays, before they start combining.
- **Shape is a mechanic, not decoration:** in a ricochet-arrow game, wall angle *is* gameplay. Octagon and circle walls create bank-shot angles rectangles can't; triangles create dead corners and acute ricochets; bent-elbow halls break line of sight and make listening/aiming around corners matter. Each new shape should be introduced where its angle behavior is the lesson of the level.
- **Chaotic and complex** by late levels: mixed shapes in one floor, irregular rooms joined by bent halls, geometry that makes arrow paths and monster approach routes genuinely hard to read at a glance — earned chaos, after the player has the tools.
- Keep the existing rules intact: rooms light whole on entry, arrows ricochet (rebound never hits the player), terminal-green/archer/cave-monster direction, exactly one heart per floor, treasure and quiver pickups as specced Dec 22.
- Flip readability still governs: complex geometry must stay legible at 720×480; if a shape reads as noise at that size, simplify the shape, not the player.

## Open decisions for Josh (Claude proposes, Josh picks)

- Shape vocabulary and the level order they layer in.
- Whether shape complexity also drives monster mix per level, or the two progress independently.
