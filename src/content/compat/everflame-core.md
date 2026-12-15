---
title: "Everflame Core"
description: "Luck in Everflame Core's Texas Hold'em."
order: 15
---
Everflame Core adds Texas Hold'em to [MineVegas Casino](/compat/minevegas-casino)'s poker tables. Players play against
each other there, not the house, so luck can't simply help everyone. Instead, only luck above the lowest luck at the
table counts.

## The second deal

For each point of luck above the lowest at the table, there's a 3% chance your two hole cards are dealt twice, up to
30% at 10 luck above. You keep whichever pair is stronger (judged by the Chen formula, a standard way to rank starting
hands). The pair you didn't keep goes back into the deck.

The flop, turn and river stay random, and if everyone at the table has the same luck, nothing changes. A player who
isn't online counts as luck 0.

The settings are in `[holdem]` in the [config](/config). Restart with `everflamecore = false` in the startup config to
leave Everflame Core alone completely.
