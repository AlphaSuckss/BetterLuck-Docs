---
title: "MineVegas Casino"
description: "Luck in all eight MineVegas Casino games."
order: 3
---
[MineVegas Casino](https://www.curseforge.com/minecraft/mc-mods/minevegas-casino) adds casino games you bet items
on. Better Luck covers all eight.

## The lean

Luck leans each game toward you: outcomes that are good for you become more likely than the rest. Each point of luck
adds 10%, so at luck 10 good outcomes are twice as likely. That's the most by default. Bad luck leans the other way,
down to half as likely at luck -10.

| Game | What's leaned | Normal | At luck 10 | At luck -10 |
|---|---|---|---|---|
| Roulette (red or black) | winning pockets | 48.6% | 65.4% | 32.1% |
| Duck derby | your duck | 25% | 40% | 14.3% |
| Slot machine | winning spins | 27.3% | 42.9% | 15.8% |
| Fortune wheel | winning segments | 43.8% | 60.9% | 28.0% |
| Plinko | winning pockets | 28.9% | 44.8% | 16.9% |
| Blackjack (hit below 17) | cards that help you | win 42% | win 68% | win 19% |
| Baccarat (betting on the player hand) | cards that help your bet | win 44% | win 66% | win 26% |
| Poker (Casino Hold'em, always calling) | cards that help you | win 54% | win 76% | win 29% |

For the slot machine, fortune wheel and plinko, a win is a result that pays more than the bet, at the machine's
natural odds; if the server sets a win chance, the lean starts from that instead. The card game numbers come from
10,000 to 20,000 test rounds each.

## Roulette, slot machine, fortune wheel, plinko and duck derby

The win chance gets the lean: every winning outcome counts twice at luck 10. A chance p becomes
2p ÷ (2p + 1 − p), so 48.6% becomes 65.4%.

If the server never set a machine's odds, MineVegas plays it at plain random. Better Luck then leans the game's
natural odds:

| Game | Natural odds |
|---|---|
| Roulette | 18 in 37 |
| Duck derby | 1 in 4 |
| Slot machine, fortune wheel, plinko | the share of outcomes that pay more than the bet, read from MineVegas |

Turn `applyToUnsetOdds` off and luck only counts on machines whose odds are set.

## Blackjack, baccarat and poker

Before each card is dealt, Better Luck picks which card comes off the shoe. A card that helps you more than an average
card from the shoe would is up to twice as likely. MineVegas's own card scoring decides what helps: for blackjack and
poker your chance of winning the hand, for baccarat the hand you bet on. Cards still come from the real shoe, so
nothing looks out of place. If the server set a bias for the table, it still works on top.

These need MineVegas 1.1. On MineVegas 1.0, only the other five games get luck.

## Solo rounds

Luck counts for the player who starts a solo round.

## Group rounds

Luck counts in group rounds too, with the same lean for each player.

| Game | Whose luck counts |
|---|---|
| Blackjack, poker | A card dealt to your hand: yours. The dealer's cards and poker's shared board: everyone's. |
| Baccarat | One shared hand, so every card leans toward the bet each player made. |
| Group roulette | Everyone's: each pocket leans by the luck of the players who bet on its colour. |
| Group duck race | Everyone's: each duck leans by the luck of the players who backed it. |

When a card or result is shared, players backing different outcomes pull against each other, so equal luck on both
sides cancels out. MineVegas only runs group roulette and group races at natural odds, so those two follow
`applyToUnsetOdds`. `groupRounds = false` leaves group rounds as MineVegas deals them.

For Texas Hold'em, where players play each other, see [Everflame Core](/compat/everflame-core).

## Versions

Better Luck works with MineVegas 1.0 and 1.1. Poker and baccarat came with MineVegas 1.1.

The settings are in `[minevegas]` in the [config](/config): `leanPerLuck` and `leanMax` for how strong the lean is,
and a switch for each game.
