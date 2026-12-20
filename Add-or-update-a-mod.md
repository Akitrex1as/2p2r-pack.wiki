## Suggesting a new mod

Open an [issue](https://github.com/Akitrex1as/2p2r-pack/issues/new/choose) with a link and say what the pack lacks without it. A mod is suitable if:

- it has a version for Minecraft 1.12.2 (Forge);
- it starts on Cleanroom with Java 25;
- the pack still fits into 4 GB of memory;
- it doesn't repeat something already in the pack;
- it is on CurseForge or Modrinth.

OptiFine is not suitable: the pack's renderer doesn't work with it. Shaders have [[their own page|Shaders]].

Before suggesting a mod, add it to a copy of the instance and check that the game starts.

## How a mod is recorded

Each mod is a small file, `mods/name.pw.toml`. It holds a link, a version and a checksum, not the mod itself. The game downloads the mod from CurseForge or Modrinth:

```
filename = 'antiqueatlas-1.12.2-4.6.3.jar'
name = 'Antique Atlas'
side = "both"

[download]
hash = '9531e665ad5d5aa7a84890147dddb6eaf86a5752'
hash-format = 'sha1'
mode = 'metadata:curseforge'

[update.curseforge]
file-id = 2823030
project-id = 227795
```

`side` says where the mod is needed: `both` is everywhere, `client` only for the player, `server` only on the server.

## Updates

The owner updates mod versions: the players and the server must have the same ones, or nobody can join. If you see an important update, open an issue with a link.
