---
title: "Luck display"
description: "Your luck shown on screen, and how to turn it on and move it."
order: 5
---
Better Luck can show your current luck next to the hotbar. It's off by default; see below to turn it on. When it's on,
it's:

- **green** when it's good: `Luck: +3`;
- **red** when it's bad: `Luck: -2`;
- **hidden** when it's 0.

It shows your whole luck attribute: potions, gear, charms and everything else.

## Turning it on and moving it

The display has its own client config, `config/betterluck-client.toml`, so each player picks their own. In game it's
under Mods, Better Luck, Config, then Client.

| Setting | Default | What it does |
|---|---|---|
| `showLuck` | `false` | Show it at all. Turn this on to see it. |
| `hideAtZero` | `true` | Hide it while your luck is 0. |
| `position` | `NEXT_TO_HOTBAR` | `TOP_LEFT`, `TOP_RIGHT`, `BOTTOM_LEFT`, `BOTTOM_RIGHT` or `NEXT_TO_HOTBAR`. |
| `offsetX`, `offsetY` | `0` | Move it by this many pixels. |

It hides with the rest of the interface when you press F1.
