# Updates and FAQ

## Automatic updates

OneForAll checks GitHub when the game starts. A new version downloads in the background and installs when you close Minecraft, so you have it the next time you play. The file keeps its old name. Turn this off under **General > Menu > Updates**, or press **Look for an update** to check yourself. The previous version is kept in `config/oneforall-update/previous.jar`.

## The rename from blueminingclues

If you had blueminingclues, the update brings OneForAll in for you:

1. The old mod's updater installs a small bridge file.
2. The next time you start the game, the bridge puts OneForAll in your mods folder.
3. The time after, OneForAll removes the old file and your settings carry over.

If you see a message that the old file is still there, close the game once and it's removed.

## Common problems

**The game won't start after installing.** Check you have Fabric API for 26.2 and Fabric Loader 0.20.1 or newer, and only one copy of OneForAll in your mods folder.

**A tracker doesn't show.** Check it's turned on, then check its **Only on mining islands** switch. Some need a tab list widget turned on with `/tablist` or `/widget` (the mod tells you which).

**A dungeon room isn't recognized, or a route is in the wrong place.** Stand in the room, use **Combat > Dungeons > Help me improve it > Save nearby names to a file**, and attach `config/oneforall/debug-dump.txt` to a bug report.

**Something shows twice.** Make sure the old blueminingclues jar is gone from your mods folder.

## Reporting a bug

Open an [issue](https://github.com/blueeeee12/OneForAll/issues). Say what you were doing and attach `.minecraft/logs/latest.log`.
