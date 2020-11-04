There seems to be a lot of speculation on what the next available systems are going to be. With the [recent announcement of a PS2 core](https://twitter.com/libretro/status/1322711254826471424), there have been a lot of questions regarding if/when it will be supported. Hopefully, this will shed some light on how we determine when a new system will be supported.

There are three basic requirements that are required before any system can be supported:
1) The system must have an entry in the database.
2) We must be able to uniquely identify the games for the system.
3) We must determine which parts of the system memory are used by the games for tracking state.

These requirements are managed by the RetroAchievements organization and any code changes required for #2 or #3 must be integrated into RALibretro and RetroArch releases before the systems will be usable by developers and players.

For most systems, we are able to just hash the entire ROM file. For larger games (particularly those on CD or DVD) we only hash what we consider to be the most important data to minimize load times. For systems with writable media (mostly home computers), we have to make sure that we don't hash any files that may be modified by the game itself. More information on how we identify games can be found [here](http://docs.retroachievements.org/Game-Identification/).

Additionally, we need an emulator or a [libretro](https://www.libretro.com/index.php/api/) core that can be integrated with the RetroAchievements API. These two methods of integration are completely different. Standalone emulators are generally no longer preferred, as it's a lot more effort to keep them up-to-date and they only work on Windows. By using libretro cores, we can implement the RetroAchievements functionality separate from the core, and the core developers can push new features without us having to be involved. libretro cores also function in [RetroArch](https://www.retroarch.com/), which allows RetroAchievements to be earned on many platforms.

For a core to be eligible for achievement support, the following must be true:
1) The memory that we identified as important must be exposed through the libretro API.
2) The core must not modify the source file in any way that would change the unique identifier.
3) We must be able to restart the content (soft or hard reset) through the libretro API.
4) The core must function in RALibretro.

The first three items are managed by the core authors. The last one is usually only an issue if the core relies on some functionality not yet implemented in RALibretro (like the recently added keyboard and OpenGL 3D support), but some issues are caused by the RALibretro implementation being sufficiently different from the RetroArch implementation.

[This page](http://docs.retroachievements.org/Emulator-Support-and-Issues/) lists the status of each core the last time they were tested.