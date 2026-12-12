---
title: "Luck display"
description: "Your luck shown on screen, and how to move it or turn it off."
order: 5
---
Your current luck is shown next to the hotbar:

- **green** when it's good: `Luck: +3`;
- **red** when it's bad: `Luck: -2`;
- **hidden** when it's 0.

It shows your whole luck attribute: potions, gear, charms and everything else.

## Moving it or turning it off

The display has its own client config, `config/betterluck-client.toml`, so each player picks their own. In game it's
under Mods, Better Luck, Config, then Client.

| Setting | Default | What it does |
|---|---|---|
| `showLuck` | `true` | Show it at all. |
| `hideAtZero` | `true` | Hide it while your luck is 0. |
| `position` | `NEXT_TO_HOTBAR` | `TOP_LEFT`, `TOP_RIGHT`, `BOTTOM_LEFT`, `BOTTOM_RIGHT` or `NEXT_TO_HOTBAR`. |
| `offsetX`, `offsetY` | `0` | Move it by this many pixels. |

It hides with the rest of the interface when you press F1.
