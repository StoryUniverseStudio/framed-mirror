# Framed mirror

An adjustable framed mirror for Blender, to hang over a door, screw to a wall or lean somewhere.

![A white mirror hanging on a door, an oak one with bevelled glass and an old one with dark edges](images/preview.jpg)

- **Three ways to hang:** hooks over a door, screws, or nothing
- **Clean or old glass,** with a plain or bevelled edge
- **Mitred corners,** and eight finishes
- **Every piece is separate:** glass, backing board, four frame strips, hooks and screws
- **Three detail levels:** for 4K close-ups, normal shots and backgrounds, built when you need them
- **CC0:** free for anything, with no credit needed

## Quick start

The parts and materials come from other repositories, so those folders have to sit beside this one. This gets everything, at the right versions:

```
git clone https://github.com/StoryUniverseStudio/asset-format
git clone https://github.com/StoryUniverseStudio/framed-mirror
python3 asset-format/asset_tool.py fetch framed-mirror
```

Then link or append the **Framed mirror** collection from `Framed mirror.blend`. It has no scripts inside.

It's 35.6 cm wide and 127 cm high (14 × 50 in), with hooks. Move or turn it with the **Framed mirror** empty, which is in the middle of the back.

![Hooks over the top of a door](images/hooks.jpg)

 Made and tested in Blender 5.3. Older versions haven't been tested.

## Changing it

Open `Framed mirror.blend`, select the **Framed mirror** empty and change its custom properties:

| Setting | What it does | Range |
|---|---|---|
| Width, Height | The size of the whole frame | 0.15 to 1.50 m, 0.15 to 2.20 m |
| Frame width, Frame depth | The size of its strips | 12 to 100 mm, 12 to 50 mm |
| Finish | Plastic, laminate or oak | 0 white, 1 black, 2 silver, 3 light oak laminate, 4 brown oak laminate, 5 light oak, 6 honey oak, 7 brown oak |
| Bevel | The slope round the edge of the glass | 0 to 40 mm |
| Glass | Clean, or gone dark at the edges | 0 clean, 1 old and spotted |
| Hung with | What holds it up | 0 hooks over a door, 1 screws, 2 nothing |
| Hook drop | From the top of the door down to the frame | 20 to 600 mm |
| Door thickness | What the hooks go over | 20 to 80 mm |
| Wear | Rubbed edges and knocks on the frame | 0 to 1 |

- **To hang it on a door,** put the empty on the door's face, below its top by Hook drop and half of Height. Parent it to the door, so that it swings too.
- **On hooks, it stands 1.3 mm away from the door,** to leave room for them.

![Old glass with dark edges, in a worn oak frame](images/old.jpg)

## Where the design comes from

Mirrors sold for hanging on doors are commonly about 14 × 50 in, 12 mm deep, with 12 × 48 in of glass. The strips, hooks and screws are estimates, and it isn't a copy of any maker's mirror.

## What it's made from

| Part | Repository |
|---|---|
| Glass | [Mirror pane](https://github.com/StoryUniverseStudio/mirror-pane) |
| Frame strips and backing board | [Sawn board](https://github.com/StoryUniverseStudio/sawn-board) |
| Hooks | [Metal strap](https://github.com/StoryUniverseStudio/metal-strap) |
| Screws | [Metal fastener](https://github.com/StoryUniverseStudio/metal-fastener) |
| Mirror, glass edge and backing paint | [Mirror glass](https://github.com/StoryUniverseStudio/mirror-glass) |
| Frame finishes | [Plastic](https://github.com/StoryUniverseStudio/plastic), [Laminate](https://github.com/StoryUniverseStudio/laminate) and [Varnished oak](https://github.com/StoryUniverseStudio/wood-oak-varnished) |
| Coating on the hooks | [Powder coat](https://github.com/StoryUniverseStudio/powder-coat) |
| Metal of the screws | [Zinc-plated steel](https://github.com/StoryUniverseStudio/zinc-plated-steel) |

## Rebuilding it

You only need this if you change the design. Everything is described in one file, `Framed mirror.json`, which lists its settings, its parts and where each piece goes. There are no scripts here. The shared compiler in [asset-format](https://github.com/StoryUniverseStudio/asset-format) builds the Blender files from it:

```
python3 asset-format/asset_tool.py fetch framed-mirror --build
blender -b --factory-startup --python-exit-code 1 -P asset-format/compile.py -- "framed-mirror/Framed mirror.json" --make adjustable
```

## Ready-made versions

These are plain meshes that can't be adjusted, for finished scenes. They aren't stored here. Build one with `--make`, such as `--make "Framed mirror:Standard"`, or leave out `--make` to build everything.

| Object | What's different | Faces: Hero, Standard, Background |
|---|---|---|
| Door mirror | White, 35.6 × 127 cm, with hooks | 93,000, 6,700, 150 |
| Wall mirror small | Brown oak laminate, 30 × 40 cm, with screws | 58,000 at Hero |
| Wall mirror bevelled | Honey oak, 61 × 91 cm, with screws | 112,000 at Hero |
| Old mirror | Worn brown oak, 41 × 56 cm, old glass | 41,000 at Hero |

How recipes work is explained in [RECIPES.md](https://github.com/StoryUniverseStudio/asset-format/blob/main/RECIPES.md).

Notes for AI agents are in [AGENTS.md](AGENTS.md). The version and other details are in [asset.json](asset.json), in a [format](https://github.com/StoryUniverseStudio/asset-format) that programs can read.

## Textures

None. Nothing here uses any image files.

The door in the pictures is [Flush door](https://github.com/StoryUniverseStudio/flush-door), and the furniture in the reflection is [Bookcase](https://github.com/StoryUniverseStudio/bookcase).

## Made with AI assistance

This was made with AI assistance, using **Claude Opus 5.6** by [Anthropic](https://www.anthropic.com/) (model ID `claude-opus-5-6`) in [Claude Code](https://claude.com/claude-code).

- **What the AI did:** wrote the recipe and the program that builds it, rendered the previews and wrote this readme.
- **What a person did:** directed the work, set the quality target and reviewed the results.

## Licence

[CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/). You can copy, change and use this for anything, including commercial work, without asking or giving credit. The full text is in [LICENSE](LICENSE).

## Versions

- **1.0.0:** first version
