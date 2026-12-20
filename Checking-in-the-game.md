## Preparation (once)

1. Install the pack as described in the [README](https://github.com/Akitrex1as/2p2r-pack#readme).
2. In Prism Launcher copy the 2P2R instance and name the copy, for example, "2P2R test".
3. In the copy turn off the pre-launch command: edit the instance → **Settings** → **Custom commands**. Otherwise the pack brings the old files back at startup.

## Checking

1. Close the game.
2. Copy the changed files into the test instance's `minecraft` folder. The paths are the same: `scripts/recipes.zs` → `minecraft/scripts/recipes.zs`.
3. Start the game and create a new single-player world in creative mode.
4. Check the change. Recipes are easy to look up in JEI (the item list on the right).

## Where to look if something is wrong

| File in the `minecraft` folder | What it holds |
|---|---|
| `crafttweaker.log` | errors in scripts |
| `logs/latest.log` | everything the game did |
| `crash-reports/` | the reason for a crash |

Don't test changes on the shared server.
