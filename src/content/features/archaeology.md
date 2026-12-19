---
title: "Archaeology"
description: "Luck may turn up a second find when you brush suspicious sand or gravel."
order: 2
---
Brushing only ever gives one item, so extra loot rolls would be lost there. Instead, when you finish brushing
suspicious sand, suspicious gravel or a brushable block from another mod, luck may turn up a second find from the same
loot table. It drops next to the first one.

| Setting | Default |
|---|---|
| Chance of a second find | 4% per luck, up to 40% |

Bad luck does nothing here.

It works with mods that add brushable blocks or archaeology loot, as long as they use the vanilla brushing code. That
includes Better Archeology, Wan's Ancient Beasts (its archaeology enchantment still adds its own luck) and Sweety's
Archaeology. Wan's Ancient Beasts' suspicious ice, which you chisel instead of brushing, works the same way.

A bonus find is never a second copy of an unstackable find. Some structures hide a one-of-a-kind item in a block whose
table holds only that item, such as the necklace in L_Ender's Cataclysm's Cursed Pyramid, and luck doesn't double it.

With Lootr, each player brushes their own copy of a suspicious block. Each player's find can come with its own bonus
find.

A bonus find is decided on the first brush stroke and saved with the block, so it isn't lost if you stop brushing
and come back later.

The settings are in `[archaeology]` in the [config](/config).
