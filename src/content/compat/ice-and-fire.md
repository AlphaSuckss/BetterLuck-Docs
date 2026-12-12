---
title: "Ice and Fire"
description: "Luck in Ice and Fire: dragon harvests, trolls, hippocampi, cockatrices and pixies."
order: 12
---
## Dragon harvests

A dead dragon drops nothing at first: you harvest the corpse by right-clicking it, one roll of its loot table each
time. Luck may give a click a second drop:

| Setting | Default |
|---|---|
| Second drop | 5% per luck, up to 50% |

Only items that stack can come as a second drop, so there's never a second egg. Items on the item blacklist are
skipped too.

## Chance rolls

Several of Ice and Fire's rolls are 1 in 3 or 1 in 4. Luck can turn a miss into a hit:

- a dead troll dropping its weapon;
- kelp taming a wild hippocampus;
- a thrown rotten egg hatching a cockatrice;
- a hit pixie dropping what it stole.

| Setting | Default |
|---|---|
| Miss turned into a hit | 3% per luck, up to 30% |

With bad luck (and `negativeLuckPenalties` on), a hit can turn into a miss instead. Dragon harvests aren't changed by
bad luck, since bad luck never takes loot away.

## Chests

Ice and Fire's structure chests (dragon caves and roosts, the hydra and cyclops caves, graveyards, mausoleums and
village scribes) get chest luck. Extra rolls never add a Gorgon Head, Hydra Heart or Hydra Skull: they're on the item
blacklist.

The settings are in `[iceandfire]` in the [config](/config). `iceandfire = false` in `betterluck-startup.toml`
removes the hooks altogether.
