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

## One level past the max

A separate roll can take an enchantment that came out at its max level one level past it, for example Sharpness V to
Sharpness VI:

| Setting | Default |
|---|---|
| Chance of one level past the max | 1% per luck, up to 10% |

It never goes more than one level past, and it never picks curses or enchantments that only have one level (Mending,
Silk Touch, Infinity and the like). On an anvil, combining it with another item that has the same enchantment brings
that enchantment back down to its normal max (vanilla's rule); adding other enchantments leaves it alone.

Turn it off with `overMax = false` in `[enchanting]`. Enchanted loot (`[loot.enchantUpgrade]`, off by default) and
Locks Reforged loot use the same roll, with the settings in `[loot.enchantUpgrade]`.

It also works with tables from other mods that report enchanting the vanilla way, such as Apothic Enchanting's table.

The settings are in `[enchanting]` in the [config](/config).
