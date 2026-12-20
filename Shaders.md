The pack comes in two editions with the same content:

- **standard**: the Nothirium renderer, no shaders. This is what the 2P2R archive installs.
- **shaders**: the [Demonica](https://github.com/ndellagrotte/Demonica) renderer and the **Complementary Reimagined r5.10.1** shader pack.

Both play on the same server. OptiFine is not an option: the game crashes with it.

## Switch to the shaders edition

You need a graphics card with **OpenGL 3.3**. On a laptop with two graphics cards, choose the faster one for `javaw.exe` in the Windows graphics settings.

1. In Prism Launcher select 2P2R and click **Edit** → **Settings** → **Custom commands**.
2. At the end of the **Pre-launch command** change `pack.toml` to `pack-shaders.toml`:
   ```
   "$INST_JAVA" -Xss16m -jar packwiz-installer-bootstrap.jar https://raw.githubusercontent.com/Akitrex1as/2p2r-pack/main/pack-shaders.toml
   ```
3. Start the game. The update window swaps the renderer and downloads the shader pack.
4. In the game press **P** to turn shaders on. **Shift+P** opens the list of shader packs.

To go back, change `pack-shaders.toml` to `pack.toml` again. After every switch shaders start turned off.

## What you get

- **Skies and light:** worlds without air have a black sky. Venus, Titan and Proxima b keep their own sky colours. On Mars, Phobos and Deimos keep theirs.
- **Clouds:** volumetric, different on each planet.
- **Fog:** the game's own fog in rain everywhere, haze on Proxima b, dust storms on Mars.
- **Glow:** ores, redstone torches and other glowing textures shine in the dark.

2P2Rcompat does this by making an adapted copy of the shader pack on your computer. The original file is not changed. Other shader packs get no such changes, and neither do other versions of Complementary Reimagined.

## Good to know

- With shaders, entering a world takes about 5 seconds longer. The first visit to each planet after starting the game adds about as much.
- The first launch after a 2P2Rcompat update can be slower still, while the graphics driver rebuilds the shaders. The next one is normal.
- Space ores don't glow in the hand, only when placed.
- Without shaders turned on, the shaders edition looks like the standard one.

Something looks wrong? Open an [issue](https://github.com/Akitrex1as/2p2r-pack/issues/new/choose) with a screenshot and the name of the planet.
