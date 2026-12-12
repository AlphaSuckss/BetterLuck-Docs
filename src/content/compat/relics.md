---
title: "Relics"
description: "Luck in Relics: rerolling ability stats."
order: 10
---
Rerolling a relic's ability stats costs experience and rolls them again. Each relic has its own relic luck, from 0 to
100. Relics raises it after a worse roll, and more of it makes better rolls likelier.

When you reroll, your luck counts as extra relic luck for that reroll:

| Setting | Default |
|---|---|
| Extra relic luck | +2 per luck, up to +20 |

Afterwards the relic's own relic luck is exactly what Relics made it. Your luck only counts while you reroll, so it
doesn't build up on the relic. Bad luck takes relic luck away for the reroll instead, when `negativeLuckPenalties`
is on (never below 0).

A reroll costs the experience Relics shows on the screen. Relics prices rerolls by relic luck, so Better Luck only adds
as much as you can pay for and refunds the difference, so luck never makes a reroll dearer.

Relics found in chests already come more often with luck, since each extra chest roll can hold one.

The settings are in `[relics]` in the [config](/config). `relics = false` in `betterluck-startup.toml` removes the
hook altogether.
