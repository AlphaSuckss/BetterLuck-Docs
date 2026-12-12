---
title: "Tensura: Reincarnated"
description: "Luck in Tensura: Reincarnated: engravings, skills, learning, summoning and more."
order: 11
---
[Tensura: Reincarnated](https://www.curseforge.com/minecraft/mc-mods/tensura-reincarnated) has many chance rolls of
its own. Better Luck moves these with the luck of the player they belong to. Each part has its own switch in
`[tensura]`.

## Engravings

When gear gains an engraving, Tensura rolls its rarity. Luck may raise it a step: common to uncommon, uncommon to
rare, rare to epic. Luck also takes a share off the chance that a curse comes with it.

| Setting | Default |
|---|---|
| Rarity step up | 3% per luck, up to 30% |
| Curse chance taken off | 5% per luck, up to 50% |

## Skill chances

Predator and Gluttony can take a skill from what they devour. Great Sage can copy a skill it analyses, and Pride a
skill used on its owner. Each of these chances gets more points:

| Setting | Default |
|---|---|
| Skill chance | +1 percentage point per luck, up to +10 |

## Learning

Each attempt at learning a skill adds a random amount. Luck may roll it twice and keep the better roll. After a failed
attempt there's a chance of a penalty, and luck takes the same share off it.

| Setting | Default |
|---|---|
| Better of two rolls, and penalty chance taken off | 5% per luck, up to 50% |

## Summoning

Summon Daemon's chances of a greater or an arch daemon go up, and Summon Otherworlder's chance to fail goes down:

| Setting | Default |
|---|---|
| Summoning chance | 1 percentage point per luck, up to 10 |

## Reincarnation

A reincarnating player with bonus slots may get an extra unique skill in each. Luck adds to that chance:

| Setting | Default |
|---|---|
| Bonus unique skill chance | +2 percentage points per luck, up to +20 |

Tensura sets this chance to 100% by default, so it only matters in packs that lower it.

## Praying Path

The Praying Path rolls which spirit level answers. Luck leans the roll towards higher levels:

| Setting | Default |
|---|---|
| Spirit roll | 2% per luck towards a higher level, up to 20% |

## Lucky crits

Off by default, since it changes all combat. ManasCore, which Tensura is built on, rolls its own crit chance for hits
that aren't already crits. With `luckyCrits` on, luck adds to it:

| Setting | Default |
|---|---|
| Crit chance | +1% per luck, up to +10% |

## Loot

Tensura's chests, mob drops and archaeology already get the usual [extra rolls](/features/loot), and its bosses are
treated as bosses. Bad luck works against you in all of the above when `negativeLuckPenalties` is on.

The settings are in `[tensura]` in the [config](/config). `tensura = false` in `betterluck-startup.toml` removes the
hooks altogether.
