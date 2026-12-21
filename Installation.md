# Installation

## Requirements
- Colony Survival **0.18.0** on Windows.
- About 60 MB of disk space.

## Steps
1. **Close the game and any server.** Files that are in use cannot be replaced.
2. Download `AmbryColonists.zip` from the [latest release](https://github.com/kubaam/colony-survival-ambry-overhaul-mod/releases/latest).
3. Unzip it so you get `Colony Survival/gamedata/mods/AmbryColonists/`. The folder must contain `modInfo.json` directly, not inside another folder.
4. **Optional:** run `ZAPNOUT-LEPSI-OBRAZ.cmd` in that folder to enable the [Better Picture](Better-Picture) add-on.
5. Start the game and load any world.

Existing worlds work. The industrial era starts after research you already have, so you never need a new map.

## Updating
1. Close the game and the server.
2. **Back up your world** (`gamedata/savegames/<world>`).
3. Delete the old `gamedata/mods/AmbryColonists` folder.
4. Unzip the new version in its place.
5. If you use the Better Picture add-on, run `ZAPNOUT-LEPSI-OBRAZ.cmd` again.

## Uninstalling
1. Close the game.
2. **Back up your world.** Blocks of the industrial era stop working without the mod.
3. Run `VYPNOUT-LEPSI-OBRAZ.cmd` to restore the original client files.
4. Delete the `AmbryColonists` folder.

> A game update or Steam's *Verify integrity of game files* can undo the Better Picture registration. Run `ZAPNOUT-LEPSI-OBRAZ.cmd` again after that.
