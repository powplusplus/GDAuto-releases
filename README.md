# GDAuto Bruteforce

GDAuto searches for a route, checks it by replaying the level from the start, and saves the macro. Bot runs leave your Geometry Dash stats and completions unchanged.

## Start a search

A short guide opens the first time you reach the main menu. The **i** button in the GD AUTO menu opens it again.

1. Open a downloaded level or one of your own levels.
2. Select **AUTO**, then **Start**. **Stop** or Escape ends the search.
3. When a route finishes, **Watch** replays it and **Export** writes a separate replay file. Verified routes go into **Macro Library** automatically. If that save fails, use **Export** before leaving.

## Macro Library

Open **GD AUTO** on the main menu or **AUTO** on a level, then choose **Library**.

**Saved** works offline and holds a separate entry for each successful run. Search by name or level ID. Type over a macro's name to rename it. Favourites save immediately.

Open an entry and choose **Watch** to play it in its level. The level is downloaded if needed. Editor levels and `.mhr` files have no level ID: open **Library** from the level itself. Imported and downloaded macros that do not finish are tried again one frame later and one frame earlier.

The import button accepts two kinds of files, up to 8 MiB and 50,000 inputs, recorded at a whole number of FPS from 1 to 6000:

- **GDR 2** (`.gdr2` or `.gdr`) without extensions or recorded deaths. Older GDR versions and JSON files do not import.
- **Mega Hack v8** (`.mhr`) with absolute timing and jump inputs only, without corrections.

Imported macros are marked as not verified. **Export** saves a file where you choose: **.gdr2** for every level type, **.mhr** for classic and two-player routes. Exported files survive deletion of the library entry.

## Community

Browse and download macros in the **Community** tab of **Macro Library**. Browsing needs no account. The submitter and original file author can be different people.

To share your own macro or one you have permission to share, log in to your Geometry Dash account, open a **Saved** entry and select **Share**. Confirm permission and choose **Share**. GDAuto then opens the level and plays the macro. If it finishes and the checks below pass, the macro is public right away. If the file has no level ID, as with `.mhr`, enter it yourself.

Sharing proves which Geometry Dash account you own through the **Argon** mod, which never sends your password to the library. To check your account, Argon may post a comment on a level and delete it again, or replace the custom field of your profile with a code and leave it there.

Each account can share 20 macros a day. The library also has a daily limit that everyone shares.

Before and after the replay, GDAuto checks the game it runs in. A debugger, injected code, changes to GDAuto itself or an unknown unsigned program file stop the upload, and the message says what was found. When it can, GDAuto also replays the macro in its own engine, and a macro that does not finish there is not shared. If anything other than a Geode mod changed the game's code, the macro has to pass this second replay. A macro for a classic level that finishes without any inputs can't be shared either. These checks can miss things. Turn off hacks such as a hitbox multiplier before you share: GDAuto can't always tell that a macro only works with them. The checks run on your computer, and nothing about your programs is sent.

From the first time you try to share, the library stores your account ID and username, the macros you share with the author credit from the file, how many you share each day, and when. Everyone can see your username on your macros, but not your account ID.

You can't delete a shared macro yourself. To have one removed, open an issue on the [issue tracker](https://github.com/powplusplus/GDAuto-releases/issues) with its name and level ID.

## Batch

On each level, open **AUTO**, then **Batch**, and press **+**. The play button starts the queue. It holds up to 50 levels until you close the game.

Select a level's time limit to edit it. The initial limit is 10 minutes. Your choice becomes the default for new entries. **Skip failures** continues after search errors or timeouts. A library save failure stops the batch so you can use **Export**. **Stop** keeps unstarted levels queued. The bin empties the queue. Saved macros stay in the library.

## Search and replay settings

- GDAuto takes the first route that completes its replay in Geometry Dash. It can click more than needed. Set a CPS cap for calmer inputs.
- **Input Timing FPS** sets the search and replay rate. Use the same rate in your replay bot. **Frame Offset** adjusts saved inputs if playback runs early or late.
- **GDAuto CPS Cap** in the level's options limits jump presses in any rolling second across both players. It defaults to 9 when enabled. Walking inputs are excluded.
- **IL Mode** (Impossible Level Mode) searches at 6000 FPS. It checks individual physics steps. Searches take longer and replay needs 6000 FPS physics.
- **Macro Replay Compatibility** is on by default. It makes random area, enter and some follow effects, random teleports and camera shake the same in every normal attempt, and works out custom hitbox offsets like the search does. Turn it off for standard game behaviour in those attempts. Random triggers are not covered: their seed is saved in `.gdr2` files, and your replay bot has to use it.
- **Cosmetics** changes the search HUD's theme, opacity, layout and optional badge. Changes apply to the next search.

## Other mods

- Turn off TPS bypass, physics bypass, frame steppers, auto kill and replay bots before a search. They change or stop the bot's runs.
- Searching, watching and sharing do not work while **zBot** is enabled, or with **Physics Bypass** on in Click Between Frames.
- Mods with their own stats, such as Death Tracker, BetterInfo, Playtime Tracker and AttemptPlayback, can record bot runs as yours.
- Disconnect from Globed first. Other players can see the bot play as you.

## Troubleshooting

Use Windows 64-bit, Geometry Dash 2.2091 and Geode 6.1.0 or newer. The Geode log records the error code and details. Include the level ID and log when reporting a repeat failure.

| Code | Problem | Recovery |
|---|---|---|
| GDA-101 | Level startup timed out | Close other heavy programs and retry. |
| GDA-102 | Search copy could not load | Retry, then restart the game if needed. |
| GDA-103 | Unsupported two-player or platformer state | Check the game version. |
| GDA-104 | Game stalled or level state could not be restored | Retry. For stalls, turn off frame steppers, physics bypass and mods that pause the level. |
| GDA-105 | Search interrupted | Check the error details. If memory ran out, close other programs and retry. |
| GDA-106 | Another mod changes the game's physics steps | Disable the mod or setting the message names. |
| GDA-201 | Search workers could not start | Restart the game. |
| GDA-202 | Level copy is incomplete | Retry and report repeat failures. |
| GDA-203 | Another mod controls level randomness | Older versions only. Now a warning in the log: if routes keep failing their replay, disable conflicting mods. |
| GDA-204 | Insufficient memory | Close other programs or increase the Windows page file. |
| GDA-205 | The native search reached a game function it cannot simulate yet | Older versions only. Now the search goes around it and names the function in the log: report it with the level ID. |
| GDA-206 | Every search worker kept failing | Report the level ID and log. |
| GDA-301, GDA-302, GDA-303 | Route differs on replay | Older versions only. Now the search looks for another way. If it keeps happening, disable physics-changing mods. |
| GDA-401 | Save dialog failed | Choose **Export** again. |
| GDA-402 | File could not be written | Choose **Export** and pick another folder. |

## Install

Requires 64-bit Windows, Geometry Dash 2.2091, Geode 6.1.0 or newer, and the **Argon** and **Node IDs** mods from the Geode index.

Download `pow.gdauto-bruteforce.geode` from the [latest release](https://github.com/powplusplus/GDAuto-releases/releases/latest) and put it in the `geode/mods` folder of the game. If you have v1.0.x, delete `aimas.gdauto-bruteforce.geode` from that folder: the mod has a new ID.

## Issues

Report bugs in the [issue tracker](https://github.com/powplusplus/GDAuto-releases/issues) with the level ID, the error code if there is one, and your Geode log.

This repository holds releases only. The source is not public.
