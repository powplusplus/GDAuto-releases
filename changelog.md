# Changelog

## v1.1.0

- The mod ID changed from `aimas.gdauto-bruteforce` to `pow.gdauto-bruteforce`, so this version does not replace v1.0.1. Delete `aimas.gdauto-bruteforce.geode` from the `geode/mods` folder.
- All settings start at their defaults, and so do the CPS cap and IL Mode of each level. Macro files you saved are kept and can be imported into **Macro Library**.
- Updated for Geometry Dash 2.2091 and Geode 6 (6.1.0 or newer). The Argon mod is now required.
- Search is much faster: each worker needs about a tenth of the CPU time on the levels measured.
- Results come sooner: the game already replays the start of a route while the rest is searched.
- Verifying is faster on levels with a lot of moving decoration: decoration nothing reads is left out of the replay. If the game dies in it, the route is replayed with everything before it is rejected.
- Added **Macro Library** for saved routes, favourites, imports and exports. Imported macros are not checked.
- Added **Watch** to saved macros: plays any macro from the library in its level.
- Added **Community** for browsing, downloading and sharing macros. GDAuto replays a macro in the level before it is shared, then it is public right away. File author credit is kept. Sharing uses your Geometry Dash account, verified through Argon.
- Added **Batch** to queue levels with individual time limits and save completed routes automatically.
- Added **Human-Like Clicks**, on by default: the search holds and releases for as long as a hand does and leaves out presses that do nothing. Parts that can't be passed that way are still clicked freely.
- Removed **Fewest Clicks**: the search takes the first route that passes its replay. Set a CPS cap for fewer clicks.
- Added a short guide on first launch. The **i** button in the tools menu opens it again.
- Added a main-menu tools button and search HUD options for theme, opacity, layout and badge.
- A problem in one worker or one trigger no longer stops the search (GDA-203, GDA-205, GDA-206): it goes around it and logs it.
- Routes that fail in the game no longer stop the search (GDA-301 to GDA-303): it goes back to before the spot and looks for another way.
- Fixed the search never starting on levels that kill every first attempt: it searches the first attempt that can be played, and the result says which.
- Fixed the search getting stuck where a level turns the player around.
- Fixed the search getting stuck on a route that leaves the map and runs on freely until a wall it can't pass: it goes back to where it was stuck before, or to before it left, and looks for another way.
- Fixed the search staying in a closed lane that lasts a bit longer than the right one: some workers now look for another lane whenever it is stuck.
- Fixed the search slowing to a crawl, and getting stuck, where a lot of decoration is scaled, rotated or recolored all the time, and on levels with area triggers.
- Fixed decoration in low-numbered groups never being left out, which made levels that move a lot of it, such as Azurite, many times slower to search.
- The search starts more workers when memory is short: it set aside several times more per worker than one uses.
- Fixed a crash some mod combinations could cause after a wave section was searched with the live view on.
- Playback of a found route can now be paused, and **Resume** goes on from there.
- Fixed a search or playback on a platformer level overwriting your own saved checkpoint, and bot runs counting as play time.
- zBot, and **Physics Bypass** in Click Between Frames, now stop a search with a message (GDA-106), because routes found with them on fail.
- Fixed a normal attempt turning into a search after you cancelled the game's own question about a missing song or a saved run.
- Fixed a paused search counting the pause as time without progress.
- **Worker Load** now also applies with the live view off or the game minimized.
- Fixed invisible menus of the level staying behind each time you left it after a search.
- Improved replay consistency for camera shake, random teleports and trigger variance. Fixed completion detection when the end animation does not start.
- Fixed exported macros often missing the random seed, so random triggers could play differently in other bots.
- Fixed recovery-file handling when saving over a macro. Changing format now asks before replacing an existing file.
- Workers keep exploring other paths while the leading route stalls, and use no more threads than Windows lets the game use.

## v1.0.1

- Restored parallel search for levels with animated objects that fade offscreen.
- Fixed floor and ceiling movement in ship, UFO, wave, swing and ball sections.
- Removed the single-thread fallback. Search and save failures now show diagnostic codes. Memory errors stop the run and show a message.

## v1.0.0

- Released route search for classic, two-player and platformer levels, with in-game verification, live view, playback and macro export.
- Added adjustable input timing, per-level CPS caps and IL Mode, click reduction and worker load controls.
- Added **Macro Replay Compatibility** for consistent randomness and custom hitbox offsets during normal attempts.
