---
title: "MineVegas Casino"
description: "Luck in all eight MineVegas Casino games."
order: 3
---
[MineVegas Casino](https://www.curseforge.com/minecraft/mc-mods/minevegas-casino) adds casino games you bet items
on. Better Luck covers all eight.

## Roulette, slot machine, fortune wheel, plinko and duck derby

Luck raises your win chance: +1 percentage point per luck, up to +10.

If the server never set a machine's odds, MineVegas plays it at plain random. Better Luck then starts from the game's
natural odds and adds your luck to them:

| Game | Natural odds |
|---|---|
| Roulette | 18 in 37 |
| Duck derby | 1 in 4 |
| Slot machine, fortune wheel, plinko | the share of outcomes that pay more than the bet, read from MineVegas |

Turn `applyToUnsetOdds` off and luck only counts on machines whose odds are set.

## Blackjack, baccarat and poker

These are card games, so there's no win chance to change. MineVegas has a "bias" setting for card tables instead,
from -100 to 100, which makes the deal favour the player or the dealer. Luck adds to it: +4 per luck, up to +30. In
baccarat, the bias favours the hand you bet on.

## Solo rounds

Luck counts for the player who starts a solo round.

## Group rounds

Luck counts in group rounds too. Each player gets the same bias they would have alone (+4 per luck, up to +30), and a
card or result may be drawn twice, keeping the one that's better for the players. The chance of a second draw is the
strongest player's bias, so at +30 it's 30%.

| Game | Whose luck counts |
|---|---|
| Blackjack, poker | A card dealt to your hand: yours. The dealer's cards and poker's shared board: everyone's. |
| Baccarat | One shared hand, so every card weighs everyone's luck toward the bet they made. |
| Group roulette | Everyone's: each player's luck pulls toward the colour they bet on. |
| Group duck race | Everyone's: each player's luck pulls toward the duck they backed. |

When a card or result is shared, players backing different outcomes pull against each other, so equal luck on both
sides cancels out. MineVegas only runs group roulette and group races at natural odds, so those two follow
`applyToUnsetOdds`. `groupRounds = false` leaves group rounds as MineVegas deals them.

For Texas Hold'em, where players play each other, see [Everflame Core](/compat/everflame-core).

With bad luck, the odds and the deal go against you.

## Versions

Better Luck works with MineVegas 1.0 and 1.1. Poker and baccarat came with MineVegas 1.1.

The settings are in `[minevegas]` in the [config](/config). Each game has its own switch.
