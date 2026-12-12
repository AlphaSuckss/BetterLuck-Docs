---
title: "Kingdoms: Villager Retaliation"
description: "Luck in Kingdoms: Villager Retaliation: quest rewards."
order: 8
---
[Kingdoms: Villager Retaliation](https://www.curseforge.com/minecraft/mc-mods/villager-retaliation) rolls
quest rewards with your luck. Better Luck gives those rolls extra rolls, using the `quests` loot type. That covers both
the reward tables written inside its quest files and any loot table a quest points to:

| Setting | Default |
|---|---|
| Extra rolls | 1 for every 2 luck past the first point, each with a 25% chance |

So with luck 9, a quest reward gets 4 extra rolls, and each one happens a quarter of the time. Items and money paid
out directly, without a loot table, aren't affected.

Villagers' own drops (from its profession tables) count as mob drops, so they get the mob drop extra rolls when a
player kills them.

The settings are in `[loot.quests]` in the [config](/config). No Better Luck setting is needed to turn it on.
`villagerretaliation = false` in `betterluck-startup.toml` removes the small hook that finds the rewards written
inside quest files.
