---
title: "Config"
nav_title: "Config"
description: "Where the settings are, how to change them, and every setting with its default."
order: 3
---
Better Luck has three config files:

- **`config/betterluck-server.toml`**: everything that changes the game. It's a per-world server config, synced to
  players when they join.
- **`config/betterluck-client.toml`**: the [luck display](/features/luck-display). Each player has their own.
- **`config/betterluck-startup.toml`**: switches that stop Better Luck from hooking into a mod or game feature at all.
  See [Turning things off](#turning-things-off).

## Changing settings

- **In game:** Mods, Better Luck, Config. In singleplayer you can change everything there. On a dedicated server
  NeoForge doesn't let players change the server's config, so edit the file on the server instead.
- **In the file:** changes are picked up while the game is running.
- **With a datapack:** which loot tables each loot type covers. See [Extra loot](/features/loot#datapacks).

Every compat section only does anything when its mod is installed.

## Turning things off

Everything can be turned off on its own:

- **One feature:** each feature has its own switch in `betterluck-server.toml`. For example, `[loot.spawners]`
  `enabled`, `[archaeology]` `enabled`, `[overgeared]` `breakSave` or `[minevegas]` `poker`.
- **A whole mod's compat:** each compat section has an `enabled` switch, such as `[cobblemon]` `enabled`.
- **One structure mod's extra chest loot:** add its namespace to `blacklistedLootTables`, such as `"^mtr:.*"`.
- **All extra loot:** `[loot]` `enabled`.

These all change while the game is running. If you need Better Luck to not touch a mod or game feature at all, for
example because another mod's update clashes with it, use `config/betterluck-startup.toml` instead:

| Section | Switches |
|---|---|
| `[compat]` | `overgeared`, `locks`, `minevegas`, `cobblemon`, `farmersdelight`, `bountiful`, `curios`, `accessories`, `lootr`, `villagerretaliation`, `ironsspellbooks`, `relics`, `tensura`, `iceandfire`, `exdeorum`, `aether`, `villageroverhaul`, `everflamecore`, `recased`, `aquaculture`, `treasureballoons`, `alexscaves`, `arkanedomains`, `thesift`, `wanancientbeasts`, `dwarfstyranny`, `netherexpansion`, `gatewayofdoom`, `incursions`, `frozendominion`, `ancientremnants`, `echoesofhorizon`, `apothicattributes` |
| `[features]` | `archaeology`, `trialSpawners`, `piglinBartering`, `enchantingTable`, `villagerDiscount`, `containers`, `petTaming` |

Turning one off there means Better Luck never hooks into it. It's read once when the game starts, so restart after
changing it. On a server, change it on the server. Overgeared's forging zone and Re-Cased's reel run on each player's
game, so players turn `overgeared` or `recased` off in their own file for those.

## Server settings

### `[luck]`

How luck is read. Luck is the luck attribute: Luck and Bad Luck potions, items and mods that change it all count.

| Setting | Default | Range | What it does |
|---|---|---|---|
| `maxCountedLuck` | `1024.0` | 0.0 to 1000000.0 | Luck above this (and bad luck below minus this) is ignored. |
| `negativeLuckPenalties` | `true` |  | If true, negative luck (Bad Luck) works against the player in the compat features: worse casino odds, more lost pick durability and so on. Bad luck never takes loot away: extra loot rolls just stop. |

### `[loot]`

Extra loot rolls (the Useful Luck system). Which loot tables a profile covers is set by the data/betterluck/loot_modifiers/*.json files, which a datapack can override.

| Setting | Default | Range | What it does |
|---|---|---|---|
| `enabled` | `true` |  | Master switch for all extra loot rolls. |
| `luckOffset` | `1.0` | 0.0 to 1000.0 | Luck points ignored before extra rolls start. Useful Luck used 1 (your first luck point did nothing); 0 makes every point count. |
| `maxExtraRolls` | `64` | 0 to 1000 | Most extra rolls one loot roll can get, however high the luck. Keeps huge luck values (from commands or stacked effects) from rolling a table hundreds of times in one tick; a chest can't hold that much anyway. |
| `fishingCountsLuckOfTheSea` | `true` |  | For the fishing profile: count Luck of the Sea levels as luck. |
| `blacklistedItems` | `["minecraft:map", "minecraft:filled_map", "ars_additions:exploration_warp_scroll", "ars_nouveau:exploration_scroll", "the_bumblezone:honey_compass", "twilightforest:tower_key", "twilightforest:lamp_of_cinders", "twilightforest:mazebreaker_pickaxe", "irons_spellbooks:decrepit_key", "iceandfire:gorgon_head", "iceandfire:hydra_heart", "iceandfire:hydra_skull", "aether:bronze_dungeon_key", "aether:silver_dungeon_key", "aether:gold_dungeon_key", "aether:life_shard"]` |  | Items that extra rolls never add (each extra roll skips them). |
| `blacklistedLootTables` | `[]` |  | Loot tables (regular expressions on the table id) that never get extra rolls. Example: "^mvs:.*" skips every table in the mvs namespace. |

### `[loot.chests]`

Container loot: chests, barrels, decorated pots, minecarts with chests, Lootr containers.

| Setting | Default | Range | What it does |
|---|---|---|---|
| `enabled` | `true` |  | Give extra loot rolls here at all. |
| `luckPerStep` | `1` | 1 to 1000 | Luck points needed for each step of extra rolls (after the luck offset). |
| `rollsPerStep` | `1` | 0 to 1000 | Extra rolls of the loot table gained per step. |
| `rollChance` | `1.0` | 0.0 to 1.0 | Chance (0-1) that each extra roll actually happens. |
| `saturation` | `27` | 0 to 1000 | Above this many stacks, duplicate unstackable items start being thinned out so one item cannot fill the whole container. 0 turns the thinning off. |
| `anyContainer` | `true` |  | Also count any loot a player gets by opening a container (or breaking a decorated pot), whatever the loot table is called. Covers structure mods that keep their chest loot outside a chests/ folder. Off: only the tables in luck_chests.json count. |

### `[loot.entities]`

Mob drops when a player gets the kill.

| Setting | Default | Range | What it does |
|---|---|---|---|
| `enabled` | `true` |  | Give extra loot rolls here at all. |
| `luckPerStep` | `2` | 1 to 1000 | Luck points needed for each step of extra rolls (after the luck offset). |
| `rollsPerStep` | `1` | 0 to 1000 | Extra rolls of the loot table gained per step. |
| `rollChance` | `0.1` | 0.0 to 1.0 | Chance (0-1) that each extra roll actually happens. |
| `saturation` | `10` | 0 to 1000 | Above this many stacks, duplicate unstackable items start being thinned out so one item cannot fill the whole container. 0 turns the thinning off. |
| `bossUniqueLimit` | `2` | 1 to 64 | Most copies of each unstackable item (weapons, trophies, eggs, music discs) a boss can drop from one kill, counting what it drops by itself. 1 means luck never adds a second one. Stackable drops like ingots and materials aren't limited. Bosses are the mobs in the c:bosses and betterluck:bosses tags. |

### `[loot.fortune]`

Ore drops mined with Fortune.

| Setting | Default | Range | What it does |
|---|---|---|---|
| `enabled` | `true` |  | Give extra loot rolls here at all. |
| `luckPerStep` | `1` | 1 to 1000 | Luck points needed for each step of extra rolls (after the luck offset). |
| `rollsPerStep` | `1` | 0 to 1000 | Extra rolls of the loot table gained per step. |
| `rollChance` | `0.6` | 0.0 to 1.0 | Chance (0-1) that each extra roll actually happens. |
| `saturation` | `12` | 0 to 1000 | Above this many stacks, duplicate unstackable items start being thinned out so one item cannot fill the whole container. 0 turns the thinning off. |

### `[loot.fishing]`

Fishing catches. Vanilla luck already improves fishing, so this is off by default.

| Setting | Default | Range | What it does |
|---|---|---|---|
| `enabled` | `false` |  | Give extra loot rolls here at all. |
| `luckPerStep` | `2` | 1 to 1000 | Luck points needed for each step of extra rolls (after the luck offset). |
| `rollsPerStep` | `1` | 0 to 1000 | Extra rolls of the loot table gained per step. |
| `rollChance` | `0.25` | 0.0 to 1.0 | Chance (0-1) that each extra roll actually happens. |
| `saturation` | `4` | 0 to 1000 | Above this many stacks, duplicate unstackable items start being thinned out so one item cannot fill the whole container. 0 turns the thinning off. |

### `[loot.quests]`

Quest rewards that mods roll from loot tables with your luck, such as Kingdoms: Villager Retaliation's.

| Setting | Default | Range | What it does |
|---|---|---|---|
| `enabled` | `true` |  | Give extra loot rolls here at all. |
| `luckPerStep` | `2` | 1 to 1000 | Luck points needed for each step of extra rolls (after the luck offset). |
| `rollsPerStep` | `1` | 0 to 1000 | Extra rolls of the loot table gained per step. |
| `rollChance` | `0.25` | 0.0 to 1.0 | Chance (0-1) that each extra roll actually happens. |
| `saturation` | `8` | 0 to 1000 | Above this many stacks, duplicate unstackable items start being thinned out so one item cannot fill the whole container. 0 turns the thinning off. |

### `[loot.spawners]`

Rewards a trial spawner throws out when you beat it, in vanilla trial chambers or any mod's. Each player's reward uses that player's luck. Extra rolls never add trial keys or ominous trial keys.

| Setting | Default | Range | What it does |
|---|---|---|---|
| `enabled` | `true` |  | Give extra loot rolls here at all. |
| `luckPerStep` | `2` | 1 to 1000 | Luck points needed for each step of extra rolls (after the luck offset). |
| `rollsPerStep` | `1` | 0 to 1000 | Extra rolls of the loot table gained per step. |
| `rollChance` | `0.5` | 0.0 to 1.0 | Chance (0-1) that each extra roll actually happens. |
| `saturation` | `8` | 0 to 1000 | Above this many stacks, duplicate unstackable items start being thinned out so one item cannot fill the whole container. 0 turns the thinning off. |

### `[loot.bartering]`

Bartering with piglins and Alex's Caves' Deep Ones, with the luck of whoever paid. Gold from dispensers and hoppers barters as usual.

| Setting | Default | Range | What it does |
|---|---|---|---|
| `enabled` | `true` |  | Give extra loot rolls here at all. |
| `luckPerStep` | `2` | 1 to 1000 | Luck points needed for each step of extra rolls (after the luck offset). |
| `rollsPerStep` | `1` | 0 to 1000 | Extra rolls of the loot table gained per step. |
| `rollChance` | `0.1` | 0.0 to 1.0 | Chance (0-1) that each extra roll actually happens. |
| `saturation` | `8` | 0 to 1000 | Above this many stacks, duplicate unstackable items start being thinned out so one item cannot fill the whole container. 0 turns the thinning off. |

### `[loot.boxes]`

Loot boxes you open by hand and treasure balloons: Aquaculture's box, lockbox, treasure chest and fished-up Neptune's Bounty, and the Treasure Balloons mod.

| Setting | Default | Range | What it does |
|---|---|---|---|
| `enabled` | `true` |  | Give extra loot rolls here at all. |
| `luckPerStep` | `2` | 1 to 1000 | Luck points needed for each step of extra rolls (after the luck offset). |
| `rollsPerStep` | `1` | 0 to 1000 | Extra rolls of the loot table gained per step. |
| `rollChance` | `0.5` | 0.0 to 1.0 | Chance (0-1) that each extra roll actually happens. |
| `saturation` | `8` | 0 to 1000 | Above this many stacks, duplicate unstackable items start being thinned out so one item cannot fill the whole container. 0 turns the thinning off. |

### `[loot.pots]`

Modded pots a player breaks for the loot inside: Supplementaries urns, Better Archeology's loot vases and The Beyond's amphoras. Never with Silk Touch. Vanilla decorated pots use the chests settings.

| Setting | Default | Range | What it does |
|---|---|---|---|
| `enabled` | `true` |  | Give extra loot rolls here at all. |
| `luckPerStep` | `2` | 1 to 1000 | Luck points needed for each step of extra rolls (after the luck offset). |
| `rollsPerStep` | `1` | 0 to 1000 | Extra rolls of the loot table gained per step. |
| `rollChance` | `0.5` | 0.0 to 1.0 | Chance (0-1) that each extra roll actually happens. |
| `saturation` | `4` | 0 to 1000 | Above this many stacks, duplicate unstackable items start being thinned out so one item cannot fill the whole container. 0 turns the thinning off. |

### `[loot.enchantUpgrade]`

Luck can raise one enchantment on enchanted loot by a level.

| Setting | Default | Range | What it does |
|---|---|---|---|
| `enabled` | `false` |  | Apply to all enchanted loot (Locks Reforged loot has its own switch below). |
| `chancePerLuck` | `0.02` | 0.0 to 1.0 | Chance per luck point for each enchanted item. |
| `maxChance` | `0.25` | 0.0 to 1.0 | Highest chance. |
| `overMax` | `true` |  | A separate roll: luck may take an enchantment that is at its max level past it (Sharpness V to VI), up to maxLevelsPastMax. Never curses or one-level enchantments like Mending. Also used for Locks Reforged loot. |
| `overMaxChancePerLuck` | `0.01` | 0.0 to 1.0 | Chance per luck point of going one level past the max. |
| `overMaxChanceMax` | `0.1` | 0.0 to 1.0 | Highest chance of going one level past the max. |
| `maxLevelsPastMax` | `1` | 1 to 10 | How many levels past the max an enchantment can go. Above 1, each success rolls the same chance again for another level, so every further level is rarer (at a 10% chance: +1 is 1 in 10, +2 is 1 in 100). |

### `[overgeared]`

Overgeared compat. Only does anything when Overgeared is installed.

| Setting | Default | Range | What it does |
|---|---|---|---|
| `enabled` | `true` |  | Turn this section on or off. |
| `forgingZones` | `true` |  | Luck widens the forging minigame zones. |
| `perfectZonePerLuck` | `0.5` | 0.0 to 100.0 | Forging minigame: extra width of the perfect zone per luck point (the bar is 100 wide). |
| `perfectZoneMax` | `4.0` | 0.0 to 100.0 | Most extra perfect-zone width. |
| `goodZonePerLuck` | `1.0` | 0.0 to 100.0 | Forging minigame: extra width of the good zone per luck point. |
| `goodZoneMax` | `8.0` | 0.0 to 100.0 | Most extra good-zone width. |
| `forgingQualityBump` | `true` |  | Luck may raise the quality of forged items. |
| `qualityBumpPerLuck` | `0.02` | 0.0 to 1.0 | Chance per luck point that a forged item comes out one quality tier higher. |
| `qualityBumpMax` | `0.2` | 0.0 to 1.0 | Highest quality-bump chance. |
| `bumpToMasterwork` | `false` |  | Allow luck to bump Perfect to Masterwork (Overgeared has its own Masterwork chance). |
| `breakSave` | `true` |  | Luck may stop gear from really breaking. |
| `breakSavePerLuck` | `0.03` | 0.0 to 1.0 | Chance per luck point that an item which would really break survives as Broken instead (only when Overgeared's quality break system is on). |
| `breakSaveMax` | `0.5` | 0.0 to 1.0 | Highest break-save chance. |
| `lootQualityBump` | `true` |  | Luck may raise the quality of looted Overgeared gear. |
| `lootQualityBumpPerLuck` | `0.03` | 0.0 to 1.0 | Chance per luck point that looted Overgeared gear rolls one quality tier higher. |
| `lootQualityBumpMax` | `0.3` | 0.0 to 1.0 | Highest loot quality-bump chance. |

### `[locks]`

Locks Reforged compat. Only does anything when Locks Reforged is installed.

| Setting | Default | Range | What it does |
|---|---|---|---|
| `enabled` | `true` |  | Turn this section on or off. |
| `freeWrongPin` | `true` |  | Luck may make a wrong pin cost no durability. |
| `freeWrongPinPerLuck` | `0.03` | 0.0 to 1.0 | Chance per luck point that a wrong pin costs the lock pick no durability. |
| `freeWrongPinMax` | `0.4` | 0.0 to 1.0 | Highest free-wrong-pin chance. |
| `pickBreakSave` | `true` |  | Luck may stop a lock pick from breaking. |
| `pickBreakSavePerLuck` | `0.05` | 0.0 to 1.0 | Chance per luck point that a wrong pin which would break the pick is forgiven. |
| `pickBreakSaveMax` | `0.5` | 0.0 to 1.0 | Highest pick-break-save chance. |
| `keepProgress` | `true` |  | Luck may keep empty-hand picking progress after a wrong pin. |
| `keepProgressPerLuck` | `0.04` | 0.0 to 1.0 | Picking with an empty hand: chance per luck point that a wrong pin does not reset progress. |
| `keepProgressMax` | `0.4` | 0.0 to 1.0 | Highest keep-progress chance. |
| `lootEnchantUpgrade` | `true` |  | Luck can raise an enchantment on locks and lock picks found in loot. |
| `lootEnchantPerLuck` | `0.05` | 0.0 to 1.0 | Chance per luck point for each enchanted lock or pick in loot. |
| `lootEnchantMax` | `0.5` | 0.0 to 1.0 | Highest chance. |

### `[minevegas]`

MineVegas Casino compat. Only does anything when MineVegas Casino is installed. Luck leans each game toward the player: outcomes that are good for them become more likely than outcomes that aren't. A win, a winning pocket or duck, or a card that helps their hand more than an average card would. In a solo game the player who starts it is the one whose luck counts. In a group round everyone's luck counts: see groupRounds. Card games need MineVegas 1.1; the other games work with 1.0 too.

| Setting | Default | Range | What it does |
|---|---|---|---|
| `enabled` | `true` |  | Turn this section on or off. |
| `roulette` | `true` |  | Luck at roulette. |
| `slotMachine` | `true` |  | Luck at the slot machine. |
| `fortuneWheel` | `true` |  | Luck at the fortune wheel. |
| `plinko` | `true` |  | Luck at plinko. |
| `duckDerby` | `true` |  | Luck at duck derby. |
| `blackjack` | `true` |  | Luck at blackjack. |
| `baccarat` | `true` |  | Luck at baccarat. |
| `poker` | `true` |  | Luck at poker. |
| `leanPerLuck` | `0.1` | 0.0 to 10.0 | How much each luck point leans the game. 0.1 means each point makes good outcomes 10% more likely compared with the rest, so at luck 10 they're twice as likely. |
| `leanMax` | `2.0` | 1.0 to 10.0 | The most lean: 2.0 means good outcomes are at most twice as likely. Bad luck leans the other way, down to half as likely at 2.0. |
| `applyToUnsetOdds` | `true` |  | Machines with no win chance set by the server play pure random. If true, luck still applies there: the game's natural odds get the lean. If false, luck only works where odds are set. Group roulette and group duck races always play at natural odds, so they follow this too. |
| `groupRounds` | `true` |  | Luck also counts in group rounds (blackjack, baccarat and poker at a shared table, group roulette and group duck races), with the same lean for each player. A card dealt to one player's hand leans by their luck; a shared card or result leans by everyone's, so players backing different outcomes pull against each other. |

### `[holdem]`

Texas Hold'em from Everflame Core (played on MineVegas poker tables). Only does anything when Everflame Core is installed. Players play against each other, so only luck above the lowest luck among the players in the hand counts. It leans the deal: stronger starting pairs are more likely, and each flop, turn and river card that would put the player ahead of everyone else is more likely.

| Setting | Default | Range | What it does |
|---|---|---|---|
| `enabled` | `true` |  | Turn this section on or off. |
| `leanPerLuck` | `0.1` | 0.0 to 10.0 | Lean per luck point above the lowest in the hand. 0.1 means twice as likely at 10 above. |
| `leanMax` | `2.0` | 1.0 to 10.0 | The most lean: 2.0 means the best starting pairs and the cards that put you ahead are at most twice as likely. |

### `[enchanting]`

Enchanting table: luck may raise one enchantment on the item you just enchanted by a level.

| Setting | Default | Range | What it does |
|---|---|---|---|
| `enabled` | `true` |  | Turn this section on or off. |
| `upgradeChancePerLuck` | `0.03` | 0.0 to 1.0 | Chance per luck point. |
| `upgradeChanceMax` | `0.3` | 0.0 to 1.0 | Highest chance. |
| `overMax` | `true` |  | A separate roll: luck may take an enchantment that came out at its max level past it (Sharpness V to VI), up to maxLevelsPastMax. Never curses or one-level enchantments like Mending. |
| `overMaxChancePerLuck` | `0.01` | 0.0 to 1.0 | Chance per luck point of going one level past the max. |
| `overMaxChanceMax` | `0.1` | 0.0 to 1.0 | Highest chance of going one level past the max. |
| `maxLevelsPastMax` | `1` | 1 to 10 | How many levels past the max an enchantment can go. Above 1, each success rolls the same chance again for another level, so every further level is rarer (at a 10% chance: +1 is 1 in 10, +2 is 1 in 100). |

### `[archaeology]`

Archaeology: when you finish brushing suspicious sand, gravel or a modded brushable block, luck may turn up a second find from the same loot table.

| Setting | Default | Range | What it does |
|---|---|---|---|
| `enabled` | `true` |  | Turn this section on or off. |
| `bonusFindPerLuck` | `0.04` | 0.0 to 1.0 | Chance per luck point of a second find. |
| `bonusFindMax` | `0.4` | 0.0 to 1.0 | Highest chance. |

### `[cobblemon]`

Cobblemon compat. Only does anything when Cobblemon is installed.

| Setting | Default | Range | What it does |
|---|---|---|---|
| `enabled` | `true` |  | Turn this section on or off. |
| `shinyBoost` | `true` |  | Luck raises shiny odds. |
| `shinyBoostPerLuck` | `0.1` | 0.0 to 100.0 | Shiny odds boost per luck point for Pokemon spawned near you. 0.1 means each luck point makes a shiny 10% more likely (1 in 8192 becomes 1 in 4096 at luck 10). Bad luck makes shinies rarer the same way. |
| `shinyBoostMax` | `1.0` | 0.0 to 100.0 | Largest boost: 1.0 means shinies at most twice as likely (or half as likely with bad luck). |
| `extraDrops` | `true` |  | Luck may give defeated Pokemon an extra drop roll. |
| `extraDropRollPerLuck` | `0.05` | 0.0 to 1.0 | Chance per luck point that a defeated Pokemon rolls its drop table one extra time. |
| `extraDropRollMax` | `0.5` | 0.0 to 1.0 | Highest extra drop roll chance. |

### `[farmersdelight]`

Farmer's Delight compat. Only does anything when Farmer's Delight is installed.

| Setting | Default | Range | What it does |
|---|---|---|---|
| `enabled` | `true` |  | Turn this section on or off. |
| `cuttingBonusPerLuck` | `0.02` | 0.0 to 1.0 | Cutting board: added chance per luck point for each chance-based output (works like Fortune on the knife). |
| `cuttingBonusMax` | `0.2` | 0.0 to 1.0 | Most added chance. |

### `[accessories]`

Curios and Accessories compat: a vanilla Rabbit's Foot can be worn in the charm slot for luck. Luck from any worn accessory already counts everywhere in Better Luck.

| Setting | Default | Range | What it does |
|---|---|---|---|
| `rabbitFootCharm` | `true` |  | Let a Rabbit's Foot be worn in the charm slot for luck. |
| `rabbitFootLuck` | `1.0` | 0.0 to 1024.0 | Luck the worn Rabbit's Foot gives. Takes effect when it is next put on. |

### `[bountiful]`

Bountiful compat. Only does anything when Bountiful is installed. Bounties are made for the whole board before anyone looks at them, so luck works when you cash one in.

| Setting | Default | Range | What it does |
|---|---|---|---|
| `enabled` | `true` |  | Turn this section on or off. |
| `rewardBonusPerLuck` | `0.05` | 0.0 to 10.0 | Extra item rewards per luck point, as a share of the reward (0.05 = 5% more). |
| `rewardBonusMax` | `0.5` | 0.0 to 10.0 | Most extra (0.5 = up to 50% more items). |

### `[relics]`

Relics compat. Only does anything when Relics is installed. Rerolling a relic's ability stats uses the relic's own relic luck (0-100); for that reroll your luck counts as extra relic luck.

| Setting | Default | Range | What it does |
|---|---|---|---|
| `enabled` | `true` |  | Turn this section on or off. |
| `relicLuckPerLuck` | `2.0` | 0.0 to 100.0 | Relic luck added per luck point while rerolling. |
| `relicLuckMax` | `20.0` | 0.0 to 100.0 | Most relic luck your luck can add. |

### `[villagers]`

Villager trades. Luck takes a share off each trade's price while you trade, like a smaller Hero of the Village. Bad luck raises prices when negativeLuckPenalties is on.

| Setting | Default | Range | What it does |
|---|---|---|---|
| `enabled` | `true` |  | Turn this section on or off. |
| `wanderingTraders` | `true` |  | Also wandering traders and Visiting Villagers' visitors. Their prices go back to normal when you stop trading. |
| `discountPerLuck` | `0.02` | 0.0 to 1.0 | Discount per luck point, as a share of the price (0.02 = 2%). |
| `discountMax` | `0.2` | 0.0 to 1.0 | Most discount (0.2 = 20%). |

### `[ironsspellbooks]`

Iron's Spells 'n Spellbooks compat. Only does anything when it is installed. Scrolls from loot (and spellbooks or weapons that come with a spell) roll a quality from 0 to 1 that sets the spell's level; luck raises it.

| Setting | Default | Range | What it does |
|---|---|---|---|
| `enabled` | `true` |  | Turn this section on or off. |
| `spellQualityPerLuck` | `0.02` | 0.0 to 1.0 | Quality added per luck point (0.02 = +2%). Never goes past the spell's max level. |
| `spellQualityMax` | `0.2` | 0.0 to 1.0 | Most quality luck can add (0.2 = +20%). |

### `[tensura]`

Tensura: Reincarnated compat. Only does anything when Tensura is installed. Each part uses the luck of the player doing it; bad luck works against them when negativeLuckPenalties is on.

| Setting | Default | Range | What it does |
|---|---|---|---|
| `enabled` | `true` |  | Turn this section on or off. |
| `engravings` | `true` |  | Engravings your gear gains from EP: luck may raise the engraving's rarity a step and lowers the curse chance. |
| `engravingUpgradePerLuck` | `0.03` | 0.0 to 1.0 | Chance per luck point that a new engraving's rarity goes up a step (common > uncommon > rare > epic). |
| `engravingUpgradeMax` | `0.3` | 0.0 to 1.0 | Highest rarity upgrade chance. |
| `curseReductionPerLuck` | `0.05` | 0.0 to 1.0 | Share of the curse chance that luck takes away per luck point (0.05 = 5% of it). |
| `curseReductionMax` | `0.5` | 0.0 to 1.0 | Most of the curse chance luck can take away (0.5 = half). |
| `skillChances` | `true` |  | Skill chances: gaining a skill by predation (Predator, Gluttony) and copying one (Great Sage, Pride). |
| `skillChancePerLuck` | `1.0` | 0.0 to 100.0 | Percentage points added to those chances per luck point. |
| `skillChanceMax` | `10.0` | 0.0 to 100.0 | Most percentage points luck can add. |
| `learning` | `true` |  | Learning: luck may roll learning progress twice and keep the better roll, and lowers the chance of the penalty after a failed attempt. |
| `learningPerLuck` | `0.05` | 0.0 to 1.0 | Per luck point: the chance of the better-of-two roll, and the share of the penalty chance taken away. |
| `learningMax` | `0.5` | 0.0 to 1.0 | Highest value of both. |
| `summoning` | `true` |  | Summoning: Summon Daemon brings greater and arch daemons more often, Summon Otherworlder fails less. |
| `summonPerLuck` | `1.0` | 0.0 to 100.0 | Percentage points per luck point, added to the greater and arch daemon chances and taken off the otherworlder fail chance. |
| `summonMax` | `10.0` | 0.0 to 100.0 | Most percentage points luck can move. |
| `reincarnation` | `true` |  | Reincarnation: luck adds to the chance of a bonus unique skill. |
| `bonusUniquePerLuck` | `2.0` | 0.0 to 100.0 | Percentage points added to the bonus unique skill chance per luck point. |
| `bonusUniqueMax` | `20.0` | 0.0 to 100.0 | Most percentage points luck can add. |
| `prayingPath` | `true` |  | Praying Path: luck makes higher elemental spirit levels likelier. |
| `spiritRollPerLuck` | `0.02` | 0.0 to 1.0 | Per luck point, how much the spirit roll is lowered (0.02 = 2%); a lower roll means a higher spirit. |
| `spiritRollMax` | `0.2` | 0.0 to 1.0 | Most the roll can be lowered. |
| `luckyCrits` | `false` |  | Luck adds to the critical hit chance from ManasCore (which Tensura uses). Off by default: it changes all combat, not just Tensura's. Works with any mod built on ManasCore. |
| `critChancePerLuck` | `0.01` | 0.0 to 1.0 | Critical hit chance added per luck point (0.01 = +1%). |
| `critChanceMax` | `0.1` | 0.0 to 1.0 | Most crit chance luck can add. |

### `[iceandfire]`

Ice and Fire compat. Only does anything when Ice and Fire is installed. Its structure chests (in its chest/ folder) get chest luck through the loot rules.

| Setting | Default | Range | What it does |
|---|---|---|---|
| `enabled` | `true` |  | Turn this section on or off. |
| `dragonHarvest` | `true` |  | Harvesting a dead dragon: luck may give a second drop. Never a second egg or other unstackable item. |
| `dragonHarvestPerLuck` | `0.05` | 0.0 to 1.0 | Chance per luck point of a second drop from each harvest. |
| `dragonHarvestMax` | `0.5` | 0.0 to 1.0 | Highest second drop chance. |
| `trollWeapon` | `true` |  | A troll you kill drops its weapon more often (normally 1 in 3). |
| `hippocampusTaming` | `true` |  | Taming a hippocampus with kelp works more often (normally 1 in 3). |
| `cockatriceEggs` | `true` |  | A rotten egg you throw hatches a cockatrice more often (normally 1 in 4). |
| `pixies` | `true` |  | Hitting a pixie makes it drop what it stole more often (normally 1 in 3). |
| `rollPerLuck` | `0.03` | 0.0 to 1.0 | For the troll, hippocampus, cockatrice egg and pixie rolls: chance per luck point that a miss counts as a hit. Bad luck makes a hit count as a miss instead. |
| `rollMax` | `0.3` | 0.0 to 1.0 | Highest chance. |

### `[exdeorum]`

Ex Deorum compat. Only does anything when Ex Deorum is installed. Only players count: mechanical sieves and hammers, and fake players such as deployers, get no luck. Luck adds to Fortune, never replaces it.

| Setting | Default | Range | What it does |
|---|---|---|---|
| `enabled` | `true` |  | Turn this section on or off. |
| `sieving` | `true` |  | Sieving by hand: each result may be rolled a second time, like a Fortune level on the mesh does. |
| `sievePerLuck` | `0.03` | 0.0 to 1.0 | Chance per luck point of a second roll of each sieve result (one Fortune level on a mesh is 0.3). |
| `sieveMax` | `0.3` | 0.0 to 1.0 | Highest second roll chance. |
| `hammering` | `true` |  | Hammering: a chance of one more of the hammer's result. |
| `hammerPerLuck` | `0.02` | 0.0 to 1.0 | Chance per luck point of one more result from a hammered block. |
| `hammerMax` | `0.2` | 0.0 to 1.0 | Highest chance. |
| `crooking` | `true` |  | Crooking leaves: the chances of silkworms, string and the other crook drops go up. |
| `crookPerLuck` | `0.05` | 0.0 to 10.0 | How much more likely each crook drop gets per luck point (0.05 = 5% more likely). |
| `crookMax` | `0.5` | 0.0 to 10.0 | Most luck can add (0.5 = half again as likely). |

### `[aether]`

The Aether compat. Only does anything when The Aether is installed. Its dungeon chests get chest luck, its bosses count as bosses, and its dungeon keys and Life Shards are on the item blacklist.

| Setting | Default | Range | What it does |
|---|---|---|---|
| `enabled` | `true` |  | Turn this section on or off. |
| `holystone` | `true` |  | Holystone tools and weapons: luck may give another try at the ambrosium shard they sometimes drop. |
| `ambrosiumPerLuck` | `0.1` | 0.0 to 1.0 | Chance per luck point of another ambrosium try (1.0 = always, which doubles the chance). |
| `ambrosiumMax` | `1.0` | 0.0 to 1.0 | Highest chance. |
| `candyCane` | `true` |  | The Candy Cane Sword drops a candy cane more often (normally 1 in 2). |
| `pigSlayer` | `true` |  | The Pig Slayer doubles pig drops more often (normally 1 in 4). |
| `rollPerLuck` | `0.03` | 0.0 to 1.0 | For the Candy Cane Sword and Pig Slayer rolls: chance per luck point that a miss counts as a hit. Bad luck makes a hit count as a miss instead. |
| `rollMax` | `0.3` | 0.0 to 1.0 | Highest chance. |
| `sheepuffWool` | `true` |  | Shearing a Sheepuff with shears: luck may roll the wool count twice and keep the better roll (bad luck keeps the worse). |
| `woolPerLuck` | `0.05` | 0.0 to 1.0 | Chance per luck point of the second roll. |
| `woolMax` | `0.5` | 0.0 to 1.0 | Highest chance. |
| `goldenAmber` | `true` |  | Stripping Golden Oak with an axe: luck may give a second roll of golden amber. |
| `amberPerLuck` | `0.05` | 0.0 to 1.0 | Chance per luck point of the second roll. |
| `amberMax` | `0.5` | 0.0 to 1.0 | Highest chance. |

### `[frozenDominion]`

The Frozen Dominion compat. Only does anything when it is installed. Extra rolls never add the citadel's keys (they open its gates, chambers and Chained Coffers one at a time), and extra rolls on its bosses and other citadel mobs keep to bossUniqueLimit, as with any boss.

| Setting | Default | Range | What it does |
|---|---|---|---|
| `enabled` | `true` |  | Turn this section on or off. |
| `weddingWell` | `true` |  | The Wedding Well: luck may draw your prize twice and keep the rarer one (bad luck keeps the commoner one). Each prize still comes only once. |
| `wellPerLuck` | `0.05` | 0.0 to 1.0 | Chance per luck point of the second draw. |
| `wellMax` | `0.5` | 0.0 to 1.0 | Highest chance. |
| `everfrostArmour` | `true` |  | Everfrost armour drops from Frostbound Sentinels more often. |
| `everfrostPerLuck` | `0.1` | 0.0 to 10.0 | How much more likely it gets per luck point (0.1 = 10% more likely). |
| `everfrostMax` | `1.0` | 0.0 to 10.0 | Most luck can add (1.0 = twice as likely). |

### `[echoesOfHorizon]`

The Echoes of Horizon compat. Only does anything when it is installed. Karkinos, Heracorn and The Burning One count as bosses, and extra rolls never add Void Keys or boss eggs.

| Setting | Default | Range | What it does |
|---|---|---|---|
| `enabled` | `true` |  | Turn this section on or off. |
| `crabTrap` | `true` |  | Emptying a crab trap brings up a Triton more often. |
| `tritonPerLuck` | `0.1` | 0.0 to 1.0 | Chance per luck point of another try at the Triton. |
| `tritonMax` | `1.0` | 0.0 to 1.0 | Highest chance (1.0 = always another try, so about twice as many Tritons). |

### `[recased]`

The Re-Cased compat. Only does anything when Re-Cased is installed. Each item on a loot case's reel may be rolled twice, keeping the rarer one (bad luck keeps the commoner one).

| Setting | Default | Range | What it does |
|---|---|---|---|
| `enabled` | `true` |  | Turn this section on or off. |
| `reelPerLuck` | `0.05` | 0.0 to 1.0 | Chance per luck point of the second roll. |
| `reelMax` | `0.5` | 0.0 to 1.0 | Highest chance. |

### `[arkaneDomains]`

Arkane Domains compat. Only does anything when it is installed. Its bosses and jars roll each drop by a set chance; luck makes each one likelier but never adds a second copy.

| Setting | Default | Range | What it does |
|---|---|---|---|
| `enabled` | `true` |  | Turn this section on or off. |
| `bossRelics` | `true` |  | The Cursed Pharaoh, Dark Shaman, Savage Druid and Warlock, when a player gets the kill. |
| `jars` | `true` |  | Ancient jars, seed jars and ancient amphoras you break. |
| `dropPerLuck` | `0.05` | 0.0 to 10.0 | How much more likely each drop gets per luck point (0.05 = 5% more likely). |
| `dropMax` | `0.5` | 0.0 to 10.0 | Most luck can add (0.5 = half again as likely). |

### `[theSift]`

The Sift compat. Only does anything when it is installed. Bartering with a Singer for a Soul Block can give extra rewards, with the same odds as piglins ([loot.bartering]).

| Setting | Default | Range | What it does |
|---|---|---|---|
| `enabled` | `true` |  | Turn this section on or off. |

### `[wanAncientBeasts]`

Wan's Ancient Beasts compat. Only does anything when it is installed. Brushing suspicious ice can turn up a second find, with the [archaeology] odds.

| Setting | Default | Range | What it does |
|---|---|---|---|
| `enabled` | `true` |  | Turn this section on or off. |

### `[dwarfsTyranny]`

Dwarf's Tyranny compat. Only does anything when it is installed. Cracking a Resonant Geode gives an epic gem 10% of the time and a rare one 30%; luck makes both likelier.

| Setting | Default | Range | What it does |
|---|---|---|---|
| `enabled` | `true` |  | Turn this section on or off. |
| `gemPerLuck` | `0.05` | 0.0 to 10.0 | How much more likely the better gems get per luck point (0.05 = 5% more likely). |
| `gemMax` | `0.5` | 0.0 to 10.0 | Most luck can add (0.5 = half again as likely). |
| `gemRequests` | `true` |  | Luck also counts when you bring a dwarf the gem it asked for: a chance of a reward meant for a better gem, and an amount closer to the highest. Bad luck does the opposite. |
| `requestPerLuck` | `0.05` | 0.0 to 1.0 | Per luck point: the chance of the better reward, and how far the amount moves (0.05 = 5%). |
| `requestMax` | `0.5` | 0.0 to 1.0 | The most that can reach. |

### `[netherExpansion]`

Jaden's Nether Expansion compat. Only does anything when it is installed. Loot that appears in a Brazier Chest when you light it gets chest luck.

| Setting | Default | Range | What it does |
|---|---|---|---|
| `enabled` | `true` |  | Turn this section on or off. |

### `[gatewayOfDoom]`

Gateway of Doom compat. Only does anything when it is installed. The luck of the player who opened the gateway counts, if they are online when it pays out. Rewards stay within the limits set in the gateway's own config.

| Setting | Default | Range | What it does |
|---|---|---|---|
| `enabled` | `true` |  | Turn this section on or off. |
| `rewardPerLuck` | `0.05` | 0.0 to 1.0 | Per luck point: how much likelier a chance reward gets, and how far each amount moves towards its highest (0.05 = 5%). For gateways that draw random rewards: the chance of one more draw. |
| `rewardMax` | `0.5` | 0.0 to 1.0 | Highest value of each. |

### `[incursions]`

Incursions compat. Only does anything when it is installed. Victory loot gets extra rolls with the [loot.boxes] odds. When every player nearby gets a payout, each one uses that player's luck; a shared payout uses the luckiest player nearby.

| Setting | Default | Range | What it does |
|---|---|---|---|
| `enabled` | `true` |  | Turn this section on or off. |

### `[ancientRemnants]`

Ancient Remnants compat. Only does anything when it is installed. Mobs you fight drop Research Scraps more often (normally 1 in 500).

| Setting | Default | Range | What it does |
|---|---|---|---|
| `enabled` | `true` |  | Turn this section on or off. |
| `scrapPerLuck` | `0.1` | 0.0 to 10.0 | How much more likely a scrap gets per luck point (0.1 = 10% more likely). |
| `scrapMax` | `1.0` | 0.0 to 10.0 | Most luck can add (1.0 = twice as likely). |

### `[aquaculture]`

Aquaculture compat. Only does anything when it is installed. Its boxes use [loot.boxes].

| Setting | Default | Range | What it does |
|---|---|---|---|
| `doubleHook` | `true` |  | A rod with a double hook catches two at once more often. |
| `doubleHookPerLuck` | `0.05` | 0.0 to 10.0 | How much more likely a double catch gets per luck point (0.05 = 5% more likely). |
| `doubleHookMax` | `0.5` | 0.0 to 10.0 | Most luck can add (0.5 = half again as likely). |

### `[villagerRetaliation]`

Kingdoms: Villager Retaliation compat. Only does anything when it is installed. Its quest rewards use [loot.quests].

| Setting | Default | Range | What it does |
|---|---|---|---|
| `gifts` | `true` |  | Gifts from villagers who think highly of you get bigger. Single items like a shield or a sword stay single. |
| `giftPerLuck` | `0.05` | 0.0 to 10.0 | Share added to a gift per luck point (0.05 = 5% more). |
| `giftMax` | `0.5` | 0.0 to 10.0 | Most extra (0.5 = up to 50% more). |
| `rareTrades` | `true` |  | Rare skill trades turn up more often when a villager or wandering trader works out new trades. The luck of whoever is trading counts, or else of the nearest player within 16 blocks. |
| `tradePerLuck` | `0.05` | 0.0 to 1.0 | Chance per luck point of another try at each rare trade. |
| `tradeMax` | `0.5` | 0.0 to 1.0 | Highest chance. |

### `[taming]`

Taming pets from other mods. Each switch only does anything when its mod is installed.

| Setting | Default | Range | What it does |
|---|---|---|---|
| `courierOwls` | `true` |  | Courier Owls. |
| `glitterons` | `true` |  | Glitterons (Goblin's Tyranny). |
| `winterOwls` | `true` |  | Winter Owls (The Frozen Dominion). |
| `echoesPets` | `true` |  | Axol Whales, Dracopouiks and Rhoats (Echoes of Horizon). |
| `alexsCavesPets` | `true` |  | Candicorns, Raycats, Subterranodons, Tremorsauruses and Tremorzillas (Alex's Caves). |
| `blubs` | `true` |  | Blubs (The Sift). |
| `ancientBeasts` | `true` |  | Gliders and Soarers (Wan's Ancient Beasts). |
| `legendaryPets` | `true` |  | Skeloraptors, Guards and Knights (Legendary Monsters). |
| `reanimated` | `true` |  | Reanimated (Arkane Domains). |
| `fireFoxes` | `true` |  | Fire Foxes (Mutated Items). |
| `spiderSpirits` | `true` |  | Spider Spirits (Sweety's Archaeology). |
| `newts` | `true` |  | Newts (The Great Outdoors). |
| `tamingPerLuck` | `0.03` | 0.0 to 1.0 | Chance per luck point that a failed try works anyway. Bad luck makes a good try fail instead. |
| `tamingMax` | `0.3` | 0.0 to 1.0 | Highest chance. |

### `[apothicAttributes]`

Apothic Attributes compat (the Apotheosis mods). Only does anything when it is installed. Luck changes the rolls themselves, so it doesn't show on the attribute screen. Bad luck takes the same amount away.

| Setting | Default | Range | What it does |
|---|---|---|---|
| `luckyCrits` | `true` |  | Luck adds to your critical hit chance. |
| `critChancePerLuck` | `0.01` | 0.0 to 1.0 | Critical hit chance added per luck point (0.01 = +1%). |
| `critChanceMax` | `0.1` | 0.0 to 1.0 | Most crit chance luck can add. |
| `luckyDodges` | `true` |  | Luck adds to your dodge chance. |
| `dodgeChancePerLuck` | `0.005` | 0.0 to 1.0 | Dodge chance added per luck point (0.005 = +0.5%). |
| `dodgeChanceMax` | `0.05` | 0.0 to 1.0 | Most dodge chance luck can add. |

### `[debug]`

| Setting | Default | Range | What it does |
|---|---|---|---|
| `logLuckRolls` | `false` |  | Log every luck calculation at info level. For testing only. |

## Client settings

### `[hud]`

Shows your current luck on screen.

| Setting | Default | Range | What it does |
|---|---|---|---|
| `showLuck` | `false` |  | Off by default: turn it on to see your luck on screen. |
| `hideAtZero` | `true` |  | Hide it while your luck is 0. |
| `position` | `NEXT_TO_HOTBAR` |  | Where on the screen it goes. |
| `offsetX` | `0` | -1000 to 1000 | Move it right (or left, negative) by this many pixels. |
| `offsetY` | `0` | -1000 to 1000 | Move it down (or up, negative) by this many pixels. |
