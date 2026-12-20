Every mod has its own file or folder in `config/`, usually under its own name: `config/quark.cfg`, `config/galacticresearch.cfg`. Each option has an explanation above it.

## Steps

1. Find the option and change only that. Don't save the whole file again with another program: line endings must stay as they were.
2. [[Check it in the game|Checking in the game]]. Most settings are read only at startup.
3. In the pull request give the old value, the new one and the reason.

## Be careful with

- **World generation** (Quark, Galacticraft, GalaxySpace, structures). A change affects only new chunks, and a visible seam may appear where they meet the old ones.
- **Dimension and planet numbers.** Never change them: existing worlds would break.
- **Rendering** (`nothirium.cfg`, `pulsar.cfg`, `fermiummixins.cfg`, `loliasm.cfg`). The values are chosen so that the mods don't conflict.
- **`enhancedvisuals-client.json`.** Players change it with the **Visual Effects...** button. A new version of this file resets everyone's choice.

When a file changes here, it is replaced completely for the players, along with any edits of their own in it.
