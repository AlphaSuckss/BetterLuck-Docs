---
title: "Questions"
nav_title: "Questions"
description: "Common questions about Better Luck."
order: 4
---
## Can I use it with Useful Luck?

No. Better Luck already includes everything Useful Luck does, and running both would give extra loot twice. The game
won't start with both installed.

## I can't change the config in game

On a dedicated server, NeoForge only lets you look at the server config. Edit `config/betterluck-server.toml` on the
server instead; it's picked up while the server runs.

## I can't see the charm slot in Accessories

Accessories hides slots it thinks nothing uses. Press the eye button at the top right of the accessories screen to
show every slot, then put the Rabbit's Foot in the charm slot.

## Does luck count in a group game at the casino?

Yes. In a MineVegas group round each player's luck leans their own cards, and shared cards and results lean by
everyone's luck. See [MineVegas Casino](/compat/minevegas-casino#group-rounds). `[minevegas]` `groupRounds = false`
leaves group rounds as MineVegas deals them.

## How do I turn off lucky crits and dodges?

They need [Apothic Attributes](/compat/apothic-attributes). Set `luckyCrits` and `luckyDodges` to `false` in
`[apothicAttributes]`.

## Can a boss drop the same weapon twice?

With enough luck, yes, but never more than 2. `bossUniqueLimit` in `[loot.entities]` changes that, and 1 means luck never
adds a second one. See [Bosses](/features/loot#bosses).

## Why doesn't luck make Bountiful bounties rarer?

Bountiful makes bounties for the whole board before anyone looks at them, so there's no player yet. Luck works when
you cash a bounty in instead: you get more of each item reward.

## Why doesn't luck improve Overgeared villager trades?

Overgeared picks the quality of traded gear when the villager's offers are made, before any player is there.

## How do I check what luck is doing?

Turn on `debug.logLuckRolls`. Every luck calculation is then written to the log, with the luck it used and what
changed.
