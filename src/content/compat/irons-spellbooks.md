---
title: "Iron's Spells 'n Spellbooks"
description: "Luck in Iron's Spells 'n Spellbooks: spell levels from loot."
order: 9
---
Scrolls from loot, and spellbooks or weapons that come with a spell, roll a quality between a low and a high value
that the loot table sets: 0 to 0.3 in ordinary chests, up to 0.4 to 1.0 in End Cities. The quality sets the spell's
level. Luck raises it:

| Setting | Default |
|---|---|
| Quality bonus | +2% per luck, up to +20% |

The level never goes past the spell's max level. Bad luck lowers the quality instead, when `negativeLuckPenalties` is
on.

Iron's adds scrolls, inks and other loot to vanilla chests and trial spawners by rolling a table of its own on top.
That loot comes again with each of the chest's [extra rolls](/features/loot), so it grows with your luck like the
rest of the chest. It doesn't also get extra rolls of its own.

Extra rolls never add a Decrepit Key. The fire boss drops one for each player who fought, and it opens a Citadel
vault, so spare keys would open other Citadels' vaults without the fight. It's on the item blacklist, so you can take
it off.

The settings are in `[ironsspellbooks]` in the [config](/config). `ironsspellbooks = false` in
`betterluck-startup.toml` removes the hook altogether.
