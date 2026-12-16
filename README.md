# ASE-ModifiedSpawnLevelDistribution

Based on the MIT-licensed **ArkModifiedSpawnLevelDistribution** by Tobias Sebring: https://github.com/ark-mod/ArkModifiedSpawnLevelDistribution (see `LICENSE`).

Raises the chance of higher-level wild creature spawns using temporary, Aquatica-safe level-distribution overrides. FixedSpawnLevels can also force a specific species to always spawn at one exact level (e.g. Strider only ever spawns at 150).

For ARK: Survival Evolved (ArkApi 3.56). Private backup of the confirmed-working build.

- [`release`](release): the DLL and configs as running on the servers (webhooks, passwords and tokens blanked).

## How it works
**Main settings** (all in `config.json`, explained in `config-commented.jsonc`)
- `Difficult`: Server difficulty value, used to scale wild dino level caps the same way ARK's own DifficultyOffset does when AlignedToDifficulty is true, and to convert FixedSpawnLevels' values down to base-level units too.
- `LogToFile`: Logs a running count to the plugin's log file every 1000 wild spawn level calculations this plugin has adjusted.
- `RagnarokStyle`: true replaces a map's native 4-band wild level weighting with Ragnarok's own (a commonly-cited better distribution) whenever that map's bands match one of the two recognised native patterns (standard, or Scorched...
- `Min`: Both present and > 0 - rescale Ragnarok's shape onto this range instead of its own fixed 3-30 (or 3-38 for wyverns) base-level span. Omit both to use that fixed span exactly as-is.
- `ExcludedDinoBPs`: Dino classes (substring match) that are never touched by this plugin - they keep their native spawn-level behavior untouched.
- `FixedSpawnLevels`: Species (substring match against the dino's full class name) forced to spawn at exactly this FINAL level every time, bypassing the whole band/weight system above entirely - checked first, before ExcludedDinoBPs and...

## Install
Copy the files in [`release`](release) into `ShooterGame/Binaries/Win64/ArkApi/Plugins/ModifiedSpawnLevelDistribution/` and run `plugins.load ModifiedSpawnLevelDistribution` (or restart the server).

## Source code

The source code is kept private. This repo holds the release only.
