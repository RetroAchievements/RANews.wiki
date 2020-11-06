## Intro

There seems to be a lot of speculation on what the next available systems are going to be. With the [recent announcement of a PS2 core](https://twitter.com/libretro/status/1322711254826471424), there have been a lot of questions regarding if/when it will be supported. Hopefully, this will shed some light on how we determine when a new system will be supported.

## What is needed to support "System X"?

Once a system can be emulated, there are three basic requirements to be met before any system can be supported by RetroAchievements:

1. The system must have an entry in the RetroAchievements.org database.
2. We must be able to uniquely identify the games for the system.
3. We must determine which parts of the system memory are used by the games for tracking state.

These requirements are managed by the RetroAchievements organization and any code changes required for #2 or #3 must be integrated into RALibretro and RetroArch releases before the systems will be usable by achievement creators and players.

In order to uniquely identify a game, we use a method called [MD5](https://en.wikipedia.org/wiki/MD5), which generates a number that we usually call as "hash". With this number it's possible to confirm if two copies of a file are identical, this makes possible to assure the player is using the same ROM as the achievement creator.

For most systems, we are able to just hash the entire ROM file. For larger games (particularly those on CD or DVD) we only hash what we consider to be the most important data to minimize load times. For systems with writable media (mostly home computers), we have to make sure that we don't hash any files that may be modified by the game itself.

More information on how we identify games can be found [here](http://docs.retroachievements.org/Game-Identification/).

And [this page](http://docs.retroachievements.org/Emulator-Support-and-Issues/) lists the status of each core the last time they were tested.


## When will RA support PlayStation 2?

Regarding PS2 support on RetroAchievements, here are some facts:
- the [libretro team is still working on the PCSX2 core](https://www.libretro.com/index.php/work-in-progress-pcsx2-libretro-core-in-development/)
- we still don't know if it exposes the memory in a suitable way for achievement creation.
- we are still not ready to identify the game files used for PS2 (which are quite large for the "retro" standards).

As you can see there are still a lot of work to be done before making it possible to support PS2 on RetroArchievements. So a realistic answer for the "PS2 when?" would be "not so soon".
