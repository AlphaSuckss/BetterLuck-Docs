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

## Wandering traders and visitors

Wandering traders and Visiting Villagers' visitors get the same discount while you trade with them. They have no
per-player prices of their own, so Better Luck lowers their prices when you open the trade screen and puts them back
when you close it. `wanderingTraders = false` in `[villagers]` leaves them alone.

## Other trading mods

- **Villager Overhaul** sets villager prices again while you trade (its generosity system). Better Luck takes the
  discount off while it does that and puts it back after, so the discount comes on top of Villager Overhaul's prices.
- **Trading Post** uses the villagers' own prices, so its trades get the discount as usual.

The settings are in `[villagers]` in the [config](/config). `villagerDiscount = false` in `betterluck-startup.toml`
removes the hook altogether.
