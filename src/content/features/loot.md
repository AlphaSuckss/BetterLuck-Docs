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
| Mobs killed by a player | a 10% chance of an extra roll for every 2 luck |
| Ores mined with Fortune | a 60% chance of an extra roll per luck point, sometimes (10/20/30% at Fortune I/II/III) |
| Fishing | off by default, since vanilla luck already helps fishing |

Your first luck point doesn't count (`luckOffset` is 1). So with luck 10, a dungeon chest gets 9 extra rolls.

The fishing setting covers vanilla fishing, Aquaculture's lava and nether fishing, and Tide's bonus catches. If you
turn it on, `fishingCountsLuckOfTheSea` decides whether Luck of the Sea levels count as luck too.

## How the numbers work

Each loot type has its own settings in `[loot.chests]`, `[loot.entities]`, `[loot.fortune]` and `[loot.fishing]`:

- **`luckPerStep`**: luck points needed for each step.
- **`rollsPerStep`**: extra rolls per step.
- **`rollChance`**: the chance that each extra roll happens.
- **`saturation`**: above this many stacks, duplicate unstackable items (like a fifth identical saddle) start being
  thinned out, so one item can't fill a whole chest.

Extra rolls = (luck - `luckOffset`) / `luckPerStep`, rounded down, times `rollsPerStep`. Each one then happens with
`rollChance`.

## What changed from Useful Luck

- **Extra rolls use the original roll's details.** Mob, block and fishing loot get the killer, the tool and the
  position. Useful Luck rolled every table as if it were a chest.
- **No lost items.** When merged stacks go over the stack size, Better Luck splits them. Useful Luck threw the extra
  away.
- **Optional enchantment upgrade.** Luck can raise one enchantment on enchanted loot by a level. It's off by default:
  turn it on in `[loot.enchantUpgrade]`.
- **Everything is in the config,** including the item blacklist and a loot table blacklist.

## Blacklists

- **`blacklistedItems`**: items that extra rolls never add. Maps and exploration scrolls are on it by default, since
  extra copies of them are pointless.
- **`blacklistedLootTables`**: loot tables that never get extra rolls, as regular expressions. `"^mvs:.*"` skips every
  table in the `mvs` namespace.

## Datapacks

Which tables each loot type covers is set by the loot modifier files in `data/betterluck/loot_modifiers/`. A datapack
can replace them. This is the chests file:

```json
{
  "type": "betterluck:luck_modifier",
  "profile": "chests",
  "conditions": [
    {
      "condition": "minecraft:any_of",
      "terms": [
        { "condition": "betterluck:loot_table_match", "loot_table_id": "^.*?:chests/.*" },
        { "condition": "betterluck:loot_table_match", "loot_table_id": "^mvs:.*" },
        { "condition": "betterluck:loot_table_match", "loot_table_id": "^structory[_:].*" }
      ]
    }
  ]
}
```

- `profile` picks which config section supplies the numbers: `chests`, `entities`, `fortune` or `fishing`.
- `betterluck:loot_table_match` matches the loot table's id against a regular expression.
- A file can also set `roll`, `per`, `chance` and `saturation`. A number given in the file wins over the config.
