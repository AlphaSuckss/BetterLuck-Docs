---
title: "Re-Cased"
description: "Luck in Re-Cased: rarer items on a loot case's reel."
order: 16
---
When you open a loot case, each item on the reel may be rolled twice, keeping the rarer one. The chance is 5% per luck
point, up to 50% at luck 10. Bad luck works the other way and keeps the commoner one.

These are the odds for a case with Re-Cased's normal rarities, worked out from its 60/25/10/5 split:

| Rarity | Luck 0 | Luck 10 | Luck -10 |
|---|---|---|---|
| Common | 60% | 48% | 72% |
| Rare | 25% | 30.6% | 19.4% |
| Epic | 10% | 14% | 6% |
| Legendary | 5% | 7.4% | 2.6% |

Cases where each item has its own drop chance, like the Special Loot Case and any custom ones, work the same way: the
second roll uses the same chances, and the rarer item wins.

The whole reel uses these odds, so the items that roll past are ones you could really get. Re-Cased picks the reel on the
player's own computer, so every player needs Better Luck installed, which they need to join anyway.

## Settings

`[recased]` in the [config](/config):

- **`enabled`** turns it off.
- **`reelPerLuck`** is the chance per luck point of a second roll (0.05).
- **`reelMax`** is the highest chance (0.5).
