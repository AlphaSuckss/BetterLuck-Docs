---
title: "Extra loot"
description: "How luck gives extra rolls of loot tables, and how to change which tables."
order: 1
---
This is the part of Better Luck that comes from Useful Luck. Luck gives extra rolls of a loot table, added to what
you'd normally get.

| Loot | Default |
|---|---|
| Chests, barrels and other containers | 1 extra roll per luck point |
| Mobs killed by a player | a 10% chance of an extra roll for every 2 luck; bosses drop at most 2 of each one-of-a-kind item |
| Ores mined with Fortune | a 60% chance of an extra roll per luck point, sometimes (10/20/30% at Fortune I/II/III); never with Silk Touch |
| Fishing | off by default, since vanilla luck already helps fishing |
| Quest rewards rolled from a loot table with your luck | 1 extra roll for every 2 luck, 25% each |
| Trial spawner rewards | 1 extra roll for every 2 luck, 50% each |
| Bartering with piglins and Deep Ones | a 10% chance of an extra roll for every 2 luck |
| Loot boxes, treasure balloons and Incursions' victory loot | 1 extra roll for every 2 luck, 50% each |
| Breakable loot pots from mods | 1 extra roll for every 2 luck, 50% each |

Your first luck point doesn't count (`luckOffset` is 1). So with luck 10, a dungeon chest gets 9 extra rolls.

The fishing setting covers vanilla fishing, Aquaculture's lava and nether fishing, and Tide's bonus catches. If you
turn it on, `fishingCountsLuckOfTheSea` decides whether Luck of the Sea levels count as luck too.

## Which chests count

Any loot you get by opening a container counts, whatever the loot table is called: chests, barrels, dispensers,
minecarts with chests and Lootr's containers, from vanilla or any mod. So does a decorated pot's loot when you break it,
using the luck of whoever broke it. That takes in structure mods that name their chest tables their own way, such as
Luki's Grand Capitals, Jaki's villages, Dwarf's Tyranny, Villages & Pillages and Supplementaries' galleon chests and
safes.

A container only has so much room: a pot holds one item, and a chest can fill up. Whatever doesn't fit drops on the
ground beside it instead of being lost.

`anyContainer = false` in `[loot.chests]` turns this off, leaving only the tables below.

Loot tables in a `chests/` folder count however they're rolled, from any mod. So do structure mods that roll their
chest tables in other ways:

- Moog's Temples Reimagined, Moog's Mineshafts Reimagined, Moog's Bountiful Structures and Moog's Voyager Structures
- Sunken Spires
- Luki's Crazy Chambers' boss rewards
- ShellBound for Airship's barrels
- Structory
- the King's Tribute bag from Kings & Monsters
- most of The Twilight Forest's structure chests and barrels (hollow hills, labyrinth, Dark Tower, stronghold, Aurora
  Palace, troll caves and more)
- any mod's tables in a `barrels/` folder, such as Vanilla Backport's Abandoned Camp barrels

Some mods add their own loot to vanilla chests by rolling a second table on top, as Iron's Spells and Artifacts do.
That added loot comes again with each of the chest's extra rolls, so it grows with your luck too. Iron's added tables
don't also get extra rolls of their own, so its loot doesn't grow twice as fast as everything else.

Loot rolled some other way, such as a reward handed straight to you or a table rolled with `/loot`, isn't chest loot
unless its table is one of the above. Suspicious sand and gravel are left alone: brushing has its own bonus, see
[Archaeology](/features/archaeology).

## Trial spawners

A beaten trial spawner throws out one reward for each player who fought. Each reward uses that player's luck. This
works for vanilla trial chambers and for any mod's trial spawners, such as Moog's Mineshafts Reimagined and Sunken
Spires, whatever loot table they throw out.

Extra rolls never add trial keys or ominous trial keys, so you can't open more vaults than usual. What a vault gives
you does get [chest luck](#which-chests-count), like any chest. The spawner rewards land on
the spawner like normal, so in multiplayer whoever picks them up gets them.

## Bartering

A barter uses the luck of whoever gave the piglin its gold, whether they threw it or right-clicked with it. Gold from a
dispenser or hopper has no player behind it, so automatic barter farms give what they always did. Legionary's bone
bartering counts too.

Alex's Caves' Deep Ones, Knights and Mages work the same way, with the luck of whoever put the pearl or Heart of the Sea
on the Abyssal Altar. The altar only holds one item, so anything extra drops on top of it.

The Sift's Singer does too: anything extra for your Soul Block is thrown to you with the rest.

## Loot boxes and balloons

- **Aquaculture's box, lockbox and treasure chest** use the luck of whoever opens them. They normally give a single item;
  extra ones go into your inventory, or drop at your feet if it's full.
- **Neptune's Bounty** comes out of the water already filled, so it uses the luck of whoever fishes it up. Extra items go
  into its free slots.
- **Treasure Balloons** use the luck of whoever pops the balloon.
- **Incursions'** victory loot: when every nearby player gets a payout, each one uses that player's luck. A single shared
  payout uses the luckiest player nearby.

## Loot pots

Supplementaries' urns, Better Archeology's loot vases and The Beyond's amphoras get extra rolls with the luck of whoever
breaks them. With Silk Touch you get the one pot back, as usual, never a copy. Their settings are in `[loot.pots]`.
Decorated pots count as [containers](#which-chests-count).

## Bosses

Bosses are the mobs in the shared `c:bosses` tag: the Wither, L_Ender's Cataclysm's and The Twilight Forest's bosses,
and other mods' that use the tag. Better Luck also counts bosses that aren't in it:

- The Frozen Dominion's, Echoes of Horizon's, Arkane Domains' and Legendary Monsters' bosses
- Craft of the Wild's taluses
- the Ogre Lord from Kings & Monsters and the Queen of Orchid
- the Skeleton Dwarf King from Dwarf's Tyranny, and Goblin's Tyranny's leader and champion
- the Monarch from The Sift

Datapacks can add more to the `betterluck:bosses` entity type tag.

A boss kill gets extra rolls of stackable drops like ingots, scales and materials, as many as your luck gives. But a boss
never drops more than 2 of an unstackable one: a boss weapon, scepter, egg or music disc. `bossUniqueLimit` in
`[loot.entities]` changes that. Set it to 1 and luck never adds a second one.

## Quest rewards

Quest rewards are their own loot type, `quests`. Right now that's
[Kingdoms: Villager Retaliation](/compat/villager-retaliation).

## How the numbers work

Each loot type has its own settings in `[loot.chests]`, `[loot.entities]`, `[loot.fortune]`, `[loot.fishing]`,
`[loot.quests]`, `[loot.spawners]`, `[loot.bartering]`, `[loot.boxes]` and `[loot.pots]`:

- **`luckPerStep`**: luck points needed for each step.
- **`rollsPerStep`**: extra rolls per step.
- **`rollChance`**: the chance that each extra roll happens.
- **`saturation`**: above this many stacks, duplicate unstackable items (like a fifth identical saddle) start being
  thinned out, so one item can't fill a whole chest.

Extra rolls = (luck - `luckOffset`) / `luckPerStep`, rounded down, times `rollsPerStep`. Each one then happens with
`rollChance`. One roll never gets more than `maxExtraRolls` (64) extra rolls, however high the luck, so huge luck
values from commands can't roll a table hundreds of times at once.

## What changed from Useful Luck

- **Extra rolls use the original roll's details.** Mob, block and fishing loot get the killer, the tool and the
  position. Useful Luck rolled every table as if it were a chest.
- **No lost items.** When merged stacks go over the stack size, Better Luck splits them. Useful Luck threw the extra
  away.
- **Optional enchantment upgrade.** Luck can raise one enchantment on enchanted loot by a level (chests, mobs, fishing
  and the like; not block drops). It's off by default: turn it on in `[loot.enchantUpgrade]`.
- **Everything is in the config,** including the item blacklist and a loot table blacklist.

## Blacklists

- **`blacklistedItems`**: items that extra rolls never add. Maps and exploration scrolls are on it by default, since
  extra copies of them are pointless, and so are The Twilight Forest's Tower Key, Lamp of Cinders and Mazebreaker
  Pickaxe, which are each placed once in their vault or key chest. It covers everything an extra roll brings, including what other mods'
  loot modifiers add to it, and bonus archaeology finds.
- **`blacklistedLootTables`**: loot tables that never get extra rolls, as regular expressions. `"^mvs:.*"` skips every
  table in the `mvs` namespace.

## Datapacks

Which tables each loot type covers is set by the loot modifier files in `data/betterluck/loot_modifiers/`. A datapack
can replace them. This is the start of the chests file:

```json
{
  "type": "betterluck:luck_modifier",
  "profile": "chests",
  "conditions": [
    {
      "condition": "minecraft:any_of",
      "terms": [
        { "condition": "betterluck:container_fill" },
        { "condition": "betterluck:loot_table_match", "loot_table_id": "^.*?:chests/.*" },
        { "condition": "betterluck:loot_table_match", "loot_table_id": "^mvs:.*" },
        { "condition": "betterluck:loot_table_match", "loot_table_id": "^structory[_:].*" },
        { "condition": "betterluck:loot_table_match", "loot_table_id": "^mtr:(?!.*(suspicious|empty)).*" }
      ]
    }
  ]
}
```

- `profile` picks which config section supplies the numbers: `chests`, `entities`, `fortune`, `fishing`,
  `quests`, `spawners`, `bartering`, `boxes` or `pots`.
- `betterluck:container_fill` passes while a player is opening a container or breaking a decorated pot, whatever the
  table. It follows `anyContainer` in `[loot.chests]`.
- `betterluck:trial_spawner_reward` passes while a trial spawner is throwing out a reward. The spawners file uses it
  instead of table names, since trial spawners can throw out any table.
- `betterluck:handed_loot` passes while a loot box, a balloon or an Incursions payout is rolling a player's loot.
- `betterluck:loot_table_match` matches the loot table's id against a regular expression.
- A file can also set `roll`, `per`, `chance` and `saturation`. A number given in the file wins over the config.
