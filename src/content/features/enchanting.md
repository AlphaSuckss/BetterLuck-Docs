---
title: "Enchanting table"
description: "Luck may raise an enchantment you get at the enchanting table by a level."
order: 3
---
When you enchant something at an enchanting table, luck may raise one of its new enchantments by a level.

| Setting | Default |
|---|---|
| Chance | 3% per luck, up to 30% |
| Above the max level | no: each enchantment stops at its normal max |

One enchantment is picked at random from those that can still go up. Turn on `allowAboveMaxLevel` to let them go past
their normal max, for example Sharpness VI.

It also works with tables from other mods that report enchanting the vanilla way, such as Apothic Enchanting's table.

The settings are in `[enchanting]` in the [config](/config).
