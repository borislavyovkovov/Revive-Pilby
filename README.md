# Revive-Pilby
A BepInEx mod for **Hollow Knight: Silksong** that revives Pilby after he dies.

Pilby is a harmless pilgrim who rests near the bench at Bone Bottom. After Pilby is killed by the Skull Tyrant, a funeral is held near the entrance to Moss Grotto. **Revive-Pilby** clears the game booleans/flags associated with Pilby's death and restores him to his normal state.

> [!WARNING]
> This mod restores event and save-state flags in an active Silksong save. Back up your save before installing or enabling it.

## Features

- Restores Pilby after entering or loading a scene.
- Restores Pilby's resident object if it is missing.
- Includes an optional configuration setting to mark Pilby's name as learned.

## Requirements

- Hollow Knight: Silksong
- BepInEx

## Installation

1. Install and run BepInEx for Silksong once so that it creates the `BepInEx` directory structure.
2. Copy `RevivePilby.dll` into:

   ```text
   <Silksong game directory>/BepInEx/plugins/Revive-Pilby/
   ```

3. Start the game. The mod loads automatically when BepInEx initializes.

To remove the mod, delete `RevivePilby.dll` and the mod's plugin folder.

## Configuration

The plugin exposes a BepInEx configuration entry named `learnName`.

When enabled, the mod marks Pilby's name as learned, so the name card can display `Pilby` instead of `Little Pilgrim`.

Configuration details are saved to BepInEx's generated config file after the plugin runs for the first time. Restart the game after changing the setting.


## Building

The repository release contains `RevivePilby.dll`. The source project is not currently included in this repository, so there are no source build instructions or build dependencies at this time.



## License

No license file is currently included. All rights are reserved by the repository owner unless a license is added.

## :(

You can't get her to go to act 2 as far as I know.
