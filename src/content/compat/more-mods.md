---
title: "More mods"
description: "Smaller luck features for a dozen other mods."
order: 18
---
Each of these turns itself on when its mod is installed, and has its own switch and numbers in the [config](/config).
Unless it says otherwise, bad luck works the other way and makes the good result rarer.

## Arkane Domains

The Cursed Pharaoh, Dark Shaman, Savage Druid and Warlock drop their relics more often when a player gets the kill, and so
do the ancient jars, seed jars and ancient amphoras you break. Each drop gets 5% more likely per luck, up to 50% more. Nothing is copied: luck
only helps the rolls the mod already makes. Settings: `[arkaneDomains]`.

## The Frozen Dominion

- **The Wedding Well** may draw your prize twice and keep the rarer one: 5% per luck, up to 50%. Each prize still comes
  only once.
- **Everfrost armour** drops from Frostbound Sentinels 10% more often per luck, up to twice as often.

Settings: `[frozenDominion]`.

## Ancient Remnants

Mobs you fight drop Research Scraps more often: 10% more likely per luck, up to twice as likely. That's 1 in 500 normally
and 1 in 250 at luck 10. As always in that mod, they only drop in biomes where one of its structures can be found.
Settings: `[ancientRemnants]`.

## Dwarf's Tyranny

Cracking a Resonant Geode gives an epic gem 10% of the time and a rare one 30%. Each gets 5% more likely per luck, up to
50% more, so 15% and 45% at luck 10. The luck of whoever strikes first counts.

When you bring a dwarf the gem it asked for, luck makes the reward better: 5% per luck, up to 50%. That's the chance it
pays from the list for the next rarity of gem, and how far the amount moves toward the most it can give.

Settings: `[dwarfsTyranny]`.

## Gateway of Doom

When a gateway pays out, the luck of whoever opened it counts, as long as they're online. Per luck point, up to 50%:

- rewards with a chance get 5% likelier;
- amounts move 5% closer to the highest the gateway allows;
- gateways that draw random rewards have a 5% chance of one more, different reward.

Rewards never go past the limits in the gateway's own config. Settings: `[gatewayOfDoom]`.

## Incursions

Victory loot gets extra rolls with the [loot box](/features/loot#loot-boxes-and-balloons) odds. Bad luck does nothing here.
`[incursions]` `enabled` turns it off.

## The Sift

Trading a Soul Block with a Singer can give extra rewards, with the same odds as [piglins](/features/loot#bartering). Bad
luck does nothing here. `[theSift]` `enabled` turns it off.

## Wan's Ancient Beasts

Chiselling suspicious ice can turn up a second find, with the [archaeology](/features/archaeology) odds. Bad luck does
nothing here. `[wanAncientBeasts]` `enabled` turns it off.

## Jaden's Nether Expansion

Loot that appears in a Brazier Chest when you light it gets [chest luck](/features/loot#which-chests-count). Bad luck does
nothing here. `[netherExpansion]` `enabled` turns it off.

## Echoes of Horizon

When you empty a crab trap that didn't bring up a Triton, luck may try once more for one: 10% per luck, up to always at
luck 10. That's about 5% of traps normally and about 10% at luck 10. Settings: `[echoesOfHorizon]`.

## Aquaculture

A rod with a double hook catches two at once more often: 5% more likely per luck, up to 50% more. With the normal 10%
chance, that's 15% at luck 10. Settings: `[aquaculture]`. Its boxes are under
[Extra loot](/features/loot#loot-boxes-and-balloons).

## Taming

Luck can make a failed try at taming a pet work anyway: 3% per luck, up to 30%. Most of these pets tame about 1 time in 3,
so that becomes about 1 in 2 at luck 10. Bad luck makes a good try fail instead.

| Mod | Pets |
|---|---|
| Alex's Caves | Candicorn, Raycat, Subterranodon, Tremorsaurus, Tremorzilla |
| Arkane Domains | Reanimated |
| Courier Owls | Owls |
| Echoes of Horizon | Axol Whale, Dracopouik, Rhoat |
| The Frozen Dominion | Winter Owl |
| Goblin's Tyranny | Glitteron |
| The Great Outdoors | Newt |
| Legendary Monsters | Skeloraptor, Guard, Knight |
| Mutated Items | Fire Fox |
| The Sift | Blub |
| Sweety's Archaeology | Spider Spirit |
| Wan's Ancient Beasts | Glider, Soarer |

If a pet always needs a few tries first, like a Tremorsaurus or a Tremorzilla, it still does. Each mod has its own switch
in `[taming]`. [Ice and Fire](/compat/ice-and-fire)'s hippocampus has its own setting.
