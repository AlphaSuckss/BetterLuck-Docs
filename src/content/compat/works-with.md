---
title: "Works with"
nav_title: "Works with"
description: "Mods that work alongside Better Luck without special settings."
order: 16
---
These mods need nothing special. Most are tested in game with Better Luck; L_Ender's Cataclysm, The Twilight Forest,
Ars Nouveau and Vanilla Backport were checked against their loot tables and code.

## Apotheosis

Extra loot rolls go through Apotheosis too, so extra gear from chests can come out with affixes, gems and rarities.

## Lootr

Lootr gives each player their own copy of a chest. Each copy gets that player's extra rolls. Lootr's suspicious
sand and gravel work too: each player's find can come with a [bonus find](/features/archaeology).

## L_Ender's Cataclysm

Its structure chests (Acropolis, Frosted Prison and the rest), boss and mob drops, and Cursed Pyramid brushing all get
luck. Bosses don't get extra copies of their unique drops, and the pyramid's necklace isn't doubled by a
[bonus find](/features/archaeology).

## The Twilight Forest

Its structure chests and barrels get chest luck, including the many it keeps outside a `chests/` folder. Its bosses'
drop chests get the mob drop extra rolls, without extra unique drops such as scepters, bows or the Minoshroom axe.
Extra rolls never add a Tower Key, Lamp of Cinders or Mazebreaker Pickaxe, and hitting a Death Tome (which drops loot
on every hit) doesn't count as a kill.

## Artifacts

The artifacts it adds to chests come again with each of the chest's extra rolls. Its Lucky Scarf and Superstitious
Hat add Fortune and Looting levels, which the game applies as usual. Mimics are ordinary mobs, so their drops get the
mob drop extra rolls. Its Villager Hat stacks with the [villager discount](/features/villager-trades).

## Ars Nouveau

Spell kills count as your kills, so mob drops get luck as usual. The loot it adds to dungeon chests grows with their
extra rolls, and the Wilden Chimera counts as a boss. Its Drygmy and Alakarkinos farms run without a player, so luck
doesn't apply to them.

## Vanilla Backport

Its Abandoned Camp chests and barrels get chest luck.

## The Frozen Dominion

Its bosses (Velkhar, Eira, the Herald of Winter, the Ice Monstrosity and the rest) count as
[bosses](/features/loot#bosses), so they never drop a second copy of an unstackable item. Extra rolls never add its keys,
the Ancestors' Signet or the Seal Core, so you can't skip ahead in the citadel. `[frozenDominion]` `enabled` in the
[config](/config) turns this off.

## Villager Overhaul, Visiting Villagers and Trading Post

The [villager discount](/features/villager-trades) works with all three. Villager Overhaul's prices get the discount on
top, and Visiting Villagers' visitors get it like wandering traders.

## Tide, Aquaculture and Fishing Real

All three already count luck for their catches. Better Luck's fishing setting (off by default) also covers
Aquaculture's lava and nether fishing and Tide's bonus catches. See [Extra loot](/features/loot).

## Structure mods

Any mod's chests, barrels and decorated pots get chest luck when a player opens or breaks them, whatever the mod calls
the loot table: Luki's Grand Capitals, Jaki's villages, Dwarf's Tyranny, Villages & Pillages, Supplementaries'
galleons and the rest. A few that hand out chest loot in other ways are covered by name: Moog's structure mods, Sunken
Spires, Luki's Crazy Chambers, ShellBound for Airship, Structory and Kings & Monsters. See
[Extra loot](/features/loot#which-chests-count).

## Archaeology mods

Better Archeology, Wan's Ancient Beasts and Sweety's Archaeology use the vanilla brushing code, so their finds can
come with a lucky second find. See [Archaeology](/features/archaeology).

## Where luck can't reach

A few mods hand out rewards in a way that doesn't involve a player, so there's no luck to use:

- **Incursions** rolls its encounter rewards without a player.
- **Goblin's Tyranny** fills its chests when the world is generated.
- **Sniffers** dig up seeds on their own.
