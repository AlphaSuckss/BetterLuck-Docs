---
title: "Apothic Attributes"
description: "Luck adds to your crit and dodge chance."
order: 17
---
Apothic Attributes is the part of the Apotheosis mods that adds crit and dodge chances. Luck adds to both:

| Feature | Default | Switch |
|---|---|---|
| Critical hit chance | +1% per luck, up to +10% | `luckyCrits` |
| Dodge chance | +0.5% per luck, up to +5% | `luckyDodges` |

Apothic Attributes starts everyone at 5% crit chance and no dodge chance. So at luck 10 that's 15% and 5%. Bad luck takes
the same amount away, down to nothing.

Luck changes the rolls themselves, so it doesn't show on the attribute screen. Dodging works as Apothic Attributes
has it: only against melee hits from mobs or players in reach, and projectiles.

> [!NOTE]
> This is on by default and it changes combat. To leave fights alone, set `luckyCrits` and `luckyDodges` to `false` in
> `[apothicAttributes]` in the [config](/config).
