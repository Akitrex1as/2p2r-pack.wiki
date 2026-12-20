**Shaders don't work in the normal 2P2R pack yet.** Its renderer, Nothirium, can't run them. They do work in a test copy with a different renderer, [Demonica](https://github.com/ndellagrotte/Demonica). Moving the whole pack to it has not been decided yet.

OptiFine is not an option: the game crashes with it.

## What works in the test copy

Tested in single-player with Demonica 0.9.1, **Complementary Reimagined r5.10.1** and an RTX 3050.

- **Skies and light:** worlds without air have a black sky. Venus, Titan and Proxima b keep their own sky colours. On Mars, Phobos and Deimos keep theirs.
- **Clouds:** volumetric, different on each planet.
- **Fog:** the game's own fog in rain everywhere, haze on Proxima b, dust storms on Mars.
- **Glow:** ores, redstone torches and other glowing textures shine in the dark.

2P2Rcompat does this by making an adapted copy of the shader pack on your computer. The original file is not changed. Other shader packs get no such changes, and neither do other versions of Complementary Reimagined.

## Try it yourself

Do this only in a copy of the instance. The copy no longer updates itself, so it may stop matching the server: use it for single-player.

1. In Prism Launcher copy the 2P2R instance. In the copy turn off the pre-launch command: edit the instance → **Settings** → **Custom commands**. Otherwise the pack brings the old renderer back.
2. In the copy's `minecraft/mods` delete Nothirium, Naughthirium, RenderLib and EntityCulling.
3. Put [Demonica 0.9.1](https://github.com/ndellagrotte/Demonica/releases) there.
4. Replace `2P2Rcompat-1.0.0.jar` with a build from 20 December 2026 or newer. [Build it](https://github.com/Akitrex1as/2p2rcompat#build), or take it from the latest run in [Actions](https://github.com/Akitrex1as/2p2rcompat/actions) → **Artifacts** (you need to be signed in to GitHub).
5. In `config/Universal Tweaks - Bugfixes.cfg` set `B:"Frustum Culling"=false`.
6. Put the Complementary Reimagined r5.10.1 archive, still zipped, into `minecraft/shaderpacks`.
7. Start the game and choose it in the video settings, under **Shader Packs...**.
8. If there are dark squares on grass and water, close the game and set `"legacy_biome_blend_radius": 1` in `config/embeddium-options.json`.

On a laptop with two graphics cards, choose the faster one for `javaw.exe` in the Windows graphics settings.

## Good to know

- With shaders, entering a world takes about 5 seconds longer. The first visit to each planet after starting the game adds about as much.
- The first launch after a 2P2Rcompat update can be slower still, while the graphics driver rebuilds the shaders. The next one is normal.
- Space ores don't glow in the hand, only when placed.

Something looks wrong? Open an [issue](https://github.com/Akitrex1as/2p2r-pack/issues/new/choose) with a screenshot and the name of the planet.
