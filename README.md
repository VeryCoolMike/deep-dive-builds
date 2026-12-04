# Deep Dive: playtest builds

Game builds for playtesters. No source code here, only the builds.

## How to play

1. Open the **[Launcher release](../../releases/tag/launcher)** and download the zip for your system:
   - Windows: `DeepDiveLauncher-windows.zip`
   - Linux: `DeepDiveLauncher-linux.zip`
2. Unzip it anywhere and run `DeepDiveLauncher`.
   Windows may show a "Windows protected your PC" box, because the launcher isn't signed. Click **More info**, then **Run anyway**.
3. Press **PLAY**. The first time, it downloads the game (a few hundred MB). After that it starts straight away and only downloads again when there's a new version.

The version box lets you pick an older build if a new one is broken. **Latest** always follows the newest release.
Everyone in a game together needs to be on the same version.

## Where things go

The launcher keeps the builds it downloads in:
- Windows: `%APPDATA%\DeepDiveLauncher\versions`
- Linux: `~/.local/share/DeepDiveLauncher/versions`

Delete a version folder to free space; the launcher downloads it again if you pick it.
