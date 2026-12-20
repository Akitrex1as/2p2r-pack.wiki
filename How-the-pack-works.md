The repository is what every player's game downloads at startup. This works through [packwiz](https://packwiz.infra.link/).

## Folders

| Where | What |
|---|---|
| `mods/` | links to mods (`*.pw.toml`) and `2P2Rcompat-1.0.0.jar` itself |
| `config/` | mod settings |
| `config/triumph/script/` | advancements |
| `scripts/` | recipes, loot, progression stages (CraftTweaker) |
| `resources/` | the pack's own items, textures, translations |
| `patchouli_books/` | the in-game instruction book |
| `resourcepacks/` | the resource pack that comes with the pack |
| `launcher/` | the Cleanroom version for Prism Launcher |
| `tools/` | a script for people who change the pack; players don't get it |

## Checksums

`index.toml` lists all the files with their checksums. `pack.toml` holds the checksum of that list. The game compares every file, and if a single sum differs, **the update fails for every player**.

So after any change run:

```
python tools/refresh.py
```

It recalculates the sums, adds new files and removes deleted ones. GitHub checks this by itself for every proposed change.

## Two editions

The pack has a standard and a [[shaders|Shaders]] edition. `pack.toml` + `index.toml` are the standard one, `pack-shaders.toml` + `index-shaders.toml` the shaders one. `tools/refresh.py` writes both lists from the same files:

- Nothirium, Naughthirium, RenderLib, EntityCulling and their configs go only to the standard edition.
- Demonica, `shaderpacks/`, `config/shaders.properties`, `config/embeddium-options.json` and the translations of the shader menus go only to the shaders edition.
- A file that must differ between them lives in `shaders-edition/` with the same path. Right now that is one setting, "Frustum Culling" off in `config/Universal Tweaks - Bugfixes.cfg`; `refresh.py` makes that copy itself.

Everything else is shared, so a change reaches both editions.

## When a change reaches the players

As soon as it is in the `main` branch: on the next launch of the game. The owner updates the same files on the server separately.
