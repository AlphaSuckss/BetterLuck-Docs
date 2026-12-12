---
title: "Enchanting table"
description: "Luck may raise an enchantment you get at the enchanting table by a level."
order: 3
---
When you enchant something at an enchanting table, luck may raise one of its new enchantments by a level.

| Setting | Default |
|---|---|
| Chance | 3% per luck, up to 30% |

One enchantment is picked at random from those below their max level, and it stops at the max.

## Past the max

A separate roll can take an enchantment that came out at its max level past it, for example Sharpness V to Sharpness
VI:

| Setting | Default |
|---|---|
| Chance (`overMaxChancePerLuck`, `overMaxChanceMax`) | 1% per luck, up to 10% |
| Levels past the max (`maxLevelsPastMax`) | 1 (up to 10) |

With `maxLevelsPastMax` above 1, each success rolls the same chance again for another level, until a roll fails or the
limit is reached. So every further level is rarer. At a 10% chance and a limit of 5:

| Result | Chance |
|---|---|
| Sharpness VI | 9% |
| Sharpness VII | 0.9% |
| Sharpness VIII | 0.09% |
| Sharpness X | 0.001% |

It never picks curses or enchantments that only have one level (Mending, Silk Touch, Infinity and the like). An
enchantment that is already past its max (from another mod or a command) can still go up, as long as it's below the
limit. On an anvil, combining it with another item that has the same enchantment brings
that enchantment back down to its normal max (vanilla's rule); adding other enchantments leaves it alone.

Turn it off with `overMax = false` in `[enchanting]`. Enchanted loot (`[loot.enchantUpgrade]`, off by default) and
Locks Reforged loot use the same roll, with the settings in `[loot.enchantUpgrade]`.

It also works with tables from other mods that report enchanting the vanilla way, such as Apothic Enchanting's table.

The settings are in `[enchanting]` in the [config](/config).
