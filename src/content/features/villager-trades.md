---
title: "Villager trades"
description: "Luck takes a share off villager prices while you trade."
order: 4
---
While you trade with a villager, luck takes a share off each trade's price, like a smaller Hero of the Village:

| Setting | Default |
|---|---|
| Discount | 2% per luck, up to 20% |

It adds on top of Hero of the Village, the villager's opinion of you (curing it, trading with it) and items that change
that, such as Artifacts' Villager Hat. Prices go back to normal when you stop trading, as usual. A trade can't go below
one item. On cheap trades a small discount rounds down to nothing.

Bad luck raises prices instead, when `negativeLuckPenalties` is on.

Wandering traders have no per-player prices, so they aren't affected.

The settings are in `[villagers]` in the [config](/config). `villagerDiscount = false` in `betterluck-startup.toml`
removes the hook altogether.
