---
title: "How luck works"
description: "Where luck comes from, how much of it counts, and what bad luck does."
order: 2
---
## Where luck comes from

Luck is a player attribute, `minecraft:generic.luck`. Better Luck reads it directly, so everything that changes it
counts:

- the **Luck** potion effect (+1 per level) and **Bad Luck** (-1 per level);
- gear and accessories from other mods that add luck;
- commands, such as `/attribute @s minecraft:generic.luck base set 5`;
- a Rabbit's Foot worn as a charm, with [Curios or Accessories](/compat/curios-and-accessories).

The [luck display](/features/luck-display), once you turn it on, shows your current total.

## How much counts

- **`maxCountedLuck`** (1024 by default) caps how much luck counts, both ways.
- **Every chance has a cap.** Each feature has a "per luck" value and a maximum, so very high luck stops helping at
  some point. For example, the enchanting table's upgrade chance is 3% per luck, up to 30%.
- **Extra loot skips your first luck point** by default, as Useful Luck did. The `luckOffset` setting changes that.

## Bad luck

With `negativeLuckPenalties` on (the default), bad luck works against you in the mod features:

- worse casino odds, and a deal that favours the dealer in card games;
- narrower forging zones, and a chance of a lower forged or looted quality in Overgeared;
- a higher break chance in Overgeared, and double lock pick wear in Locks Reforged;
- rarer shinies in Cobblemon;
- smaller cutting board bonuses in Farmer's Delight;
- higher villager prices;
- lower spell levels on Iron's Spells scrolls from loot, and less relic luck when rerolling a relic;
- lower engraving rarities and more curses, worse learning rolls, lower skill and summon chances and weaker Praying
  Path spirits in Tensura;
- troll weapons, hippocampus taming, cockatrice eggs and pixie drops turning from a hit into a miss in Ice and Fire;
- Candy Cane Sword and Pig Slayer rolls turning from a hit into a miss, and fewer Sheepuff wool, in The Aether;
- fewer crits and dodges with Apothic Attributes;
- worse chances in the [smaller mod features](/compat/more-mods): rarer relics, scraps, armour, gems and Tritons, smaller
  gateway and dwarf rewards and harder taming.

Bad luck never takes away loot from loot tables: below zero, chests, mobs, ores, pots and bartering give their normal loot. Turn `negativeLuckPenalties` off and bad luck does
nothing at all.

## Whose luck counts

- **Loot:** the player who killed the mob, mined the block, opened the chest or cast the line.
- **Casino games:** the player who starts a solo game. In a group round, everyone's; see
  [MineVegas Casino](/compat/minevegas-casino#group-rounds).
- **Texas Hold'em:** each player's luck above the lowest at the table; see [Everflame Core](/compat/everflame-core).
- **Everything else:** the player doing it: the one forging, picking, enchanting, cutting or cashing in.
