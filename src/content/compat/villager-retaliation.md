---
title: "Kingdoms: Villager Retaliation"
description: "Luck in Kingdoms: Villager Retaliation: quest rewards, gifts and skill trades."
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

## Gifts

Villagers who think highly of you give you a gift once a day. Luck makes it bigger: 5% more per luck, up to 50%. Part of an
item counts as the chance of a whole one. Single items, like a shield or a sword, stay single. Bad luck does nothing here.

## Rare skill trades

The mod has a skill trade overhaul with rare trades, which is off by default (`enableSkillTradeOverhaul` in its own config).
With it on, each rare trade may get another try when a villager or wandering trader works out new trades: 5% per luck, up
to 50%. Bad luck can take a rare trade away again. The luck of whoever is trading counts, or else of the nearest player
within 16 blocks.

## Settings

Quest rewards are in `[loot.quests]` in the [config](/config), gifts and trades in `[villagerRetaliation]`.
`villagerretaliation = false` in `betterluck-startup.toml` removes all of Better Luck's hooks from the mod.
