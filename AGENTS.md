# Framed mirror: notes for AI agents

An assembly of separate objects that follow one control object. The pieces come from other repositories. `README.md` explains it to people.

**Read the [shared guide](https://github.com/StoryUniverseStudio/asset-format/blob/main/AGENT_GUIDE.md) first.** It covers getting, linking, changing and releasing any of our assets. This file covers only what is special about this one.

## Files

| File | What it is |
|---|---|
| `Framed mirror.json` | The recipe: every setting, part and position. **This is the master** |
| `Framed mirror.blend` | The adjustable assembly, built from the recipe. Don't edit it by hand |
| `asset.json` | The version, its settings, and which other repositories it needs |

## What to rely on

- **Origin:** the **Framed mirror** empty is in the middle of the back. The mirror faces -Y, so Y = 0 is the wall or door.
- **Collections:** `Framed mirror`. Ready-made versions are named after themselves, such as `Door mirror`. The empty inside is always `Framed mirror`.
- **On a door:** put the empty at the top of the door minus Hook drop minus half of Height, and parent it to the door.
- **Pieces:** `Framed mirror, <part>`, such as `Framed mirror, glass`.

## Known traps

- **The frame is flat, with no lip over the glass.** The glass sits 4 mm back, and 1 mm of it is inside the frame.
- **Frame width is capped** at 35% of the smaller side, so that the strips never meet.
- **The hooks don't find the door.** Set Door thickness to match it.
- **Ready-made versions aren't stored here.** Build them with `--make`, and don't commit them.
- **Unused pieces are hidden, not deleted.** In `Framed mirror.blend`, drivers set `hide_render` and `hide_viewport`.

## Change it

Edit `Framed mirror.json`, then follow the shared guide. Check all three ways of hanging, the smallest and largest sizes, a wide bevel, and all four corners close up.
