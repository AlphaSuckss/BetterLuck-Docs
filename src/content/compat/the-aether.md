---
title: "The Aether"
description: "Luck in The Aether: ambrosium, candy canes, Pig Slayer, Sheepuffs, golden amber and dungeons."
order: 14
---
## Dungeons and bosses

The Aether's dungeon chests are ordinary chest loot tables, so they get [extra rolls](/features/loot) as usual. Its
three bosses (Slider, Valkyrie Queen, Sun Spirit) count as bosses, so extra rolls never give them a second copy of an
unstackable drop.

Two items are on the item blacklist, so extra rolls never add them:

- **Dungeon keys.** A spare key would open another dungeon's reward chest without fighting its boss.
- **Life Shards.** Each one raises max health for good, and the gold dungeon's reward chest can hold one.

## Holystone tools and weapons

Holystone tools have a 1 in 50 chance per block, and the Holystone Sword a 1 in 25 chance per hit, of dropping an
ambrosium shard. Luck may give another try by the same rules:

| Setting | Default |
|---|---|
| Another try | 10% per luck, up to always |

At the cap, that doubles the chance.

## Candy Cane Sword and Pig Slayer

A full-strength hit with the Candy Cane Sword drops a candy cane on a coin flip. The Pig Slayer doubles a pig's drops
on a 1 in 4 roll. Luck can turn a miss into a hit:

| Setting | Default |
|---|---|
| Miss turned into a hit | 3% per luck, up to 30% |

With bad luck (and `negativeLuckPenalties` on), a hit can turn into a miss instead.

## Sheepuff wool

A sheared Sheepuff drops 1 wool (2 when puffed) plus a random 0 to 2. When you shear one with shears, luck may roll
the random part twice and keep the better roll; bad luck keeps the worse:

| Setting | Default |
|---|---|
| Second roll | 5% per luck, up to 50% |

## Golden amber

Stripping a Golden Oak log with a Zanite, Gravitite or Valkyrie axe drops golden amber. That roll has no player in it,
so the usual extra loot rolls can't reach it. Luck may roll it a second time:

| Setting | Default |
|---|---|
| Second roll | 5% per luck, up to 50% |

The settings are in `[aether]` in the [config](/config). `aether = false` in `betterluck-startup.toml` removes the
hooks altogether.
