---
title: "Everflame Core"
description: "Luck in Everflame Core's Texas Hold'em."
order: 15
---
Everflame Core adds Texas Hold'em to [MineVegas Casino](/compat/minevegas-casino)'s poker tables. Players play against
each other there, not the house, so luck can't simply help everyone. Instead, only your luck above the lowest luck
among the players in the hand counts.

## The lean

That luck leans the deal toward you, 10% per point above the rest, up to twice as likely at 10 above:

- **Hole cards:** stronger starting pairs are more likely, the best up to twice as likely as the worst. Pairs are
  ranked by the Chen formula, a standard way to rate starting hands.
- **Flop, turn and river:** each card that would put you ahead of everyone else still in the hand is up to twice as
  likely.

Cards still come from the deck in a normal way, so nobody can see it happen. If everyone has the same luck, nothing
changes. A player who isn't online counts as luck 0. If two players both have luck above the rest, they pull against
each other.

## How much it helps

How often you'd have the best hand at the showdown, from 5,000 to 10,000 test hands each:

| Players in the hand | Fair share | You at 5 above the rest | You at 10 or more above |
|---|---|---|---|
| 2 | 50% | 61% | 70% |
| 6 | 16.7% | 26% | 33% |

Folding and betting change the real numbers a bit, since a lucky player also gets better hands to bet on.

The settings are in `[holdem]` in the [config](/config). Restart with `everflamecore = false` in the startup config to
leave Everflame Core alone completely.
