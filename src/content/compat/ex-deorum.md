---
title: "Ex Deorum"
description: "Luck in Ex Deorum: sieving, hammering and crooking."
order: 13
---
[Ex Deorum](https://modrinth.com/mod/ex-deorum)'s sieves, hammers and crooks roll their results from recipes, not loot
tables, so the usual extra loot rolls don't reach them. Better Luck adds luck to each of them.

Only players working by hand count. Mechanical sieves and hammers run without a player, and fake players (deployers
and the like) are left out too. Luck adds to Fortune on meshes, hammers and crooks; it doesn't replace it.

## Sieving

Each sieve result rolls its amount once, then once more for each Fortune level on the mesh, 30% of the time each.
When you sieve by hand, luck may add one more roll of each result:

| Setting | Default |
|---|---|
| Second roll of each result | 3% per luck, up to 30% |

So at the cap, luck is worth one more Fortune level on the mesh. Simultaneous sieving (using one sieve sifts the ones
next to it) counts too.

## Hammering

A hammer turns a block into its recipe's result. Luck may add one more:

| Setting | Default |
|---|---|
| One more result | 2% per luck, up to 20% |

The compressed hammers work the same way.

## Crooking

A crook on leaves has small chances of silkworms, and on infested leaves of string. Luck makes each of those chances
more likely:

| Setting | Default |
|---|---|
| Crook drop chances | 5% more likely per luck, up to half again as likely |

So a 1% silkworm chance becomes 1.5% at the cap. Recipes changed by a pack are boosted the same way.

Bad luck doesn't change any of these: it never takes loot away.

The settings are in `[exdeorum]` in the [config](/config). `exdeorum = false` in `betterluck-startup.toml` removes the
hooks altogether.
