## Intro

There seems to be a lot of speculation on what the next available systems are going to be. With the [recent announcement of a PS2 core](https://twitter.com/libretro/status/1322711254826471424), there have been a lot of questions regarding if/when it will be supported. If you like spoilers, go directly to the [end of this article](#when-will-ra-support-playstation-2). But if you want to understand what exactly is needed to add support for a new console, keep reading.


## Requirements

These are the steps that must be taken in order to add support for a new console on RetroAchievements:

1. Actual emulation (preferably a libretro core).
2. Expose the memory.
3. Able to uniquely identify the games.
4. Configure the web server.
5. The core must function in RALibretro.


### Step 1: Actual Emulation

The first step is, obviously, have an emulator for the system to be supported.

In the early days of RetroAchievements we used standalone emulators, one for each
system. But over the years, it proved to be an unsustainable way in the long run.
Keeping all those emulators bug-free and up to date requires a lot of effort and we don't have enough programmers involved in this front.

Currently it's preferred to use a [libretro core](https://www.retroarch.com/?page=cores) for emulation. This way the **core developers** can push new features and we can focus only on the achievement related ones.

Another big advantage is that libretro cores also function in [RetroArch](https://www.retroarch.com/), which allows RetroAchievements to be earned on many platforms (while the standalone emulators were all Windows-only applications).

**Managed by**: libretro core developers.


### Step 2: Memory Exposed

As the RetroAchievements is all about checking conditions that happens in the emulated RAM, 
another requirement is to properly expose the RAM. And it needs to be in a suitable way for achievement creation.

This is what allows achievement creators to check the RAM in the [Memory Inspector](https://docs.retroachievements.org/Memory-Inspector-Overview/) and code the achievements' logic.

It also worths to mention that how the memory behaves has a big influence on the viability of actually creating achievements with a solid logic.

**Managed by**: libretro core developers with some interaction with RetroAchievements developers.


### Step 3: Identify the Games

We must be able to uniquely identify the games for the system. In order to achieve that we use a method called [MD5](https://en.wikipedia.org/wiki/MD5), which scans the game's file and generates a number that we usually call as "hash". With this number it's possible to confirm if two copies of a file are identical, this makes possible to assure the player is using the same ROM as the achievement creator.

For most systems, we are able to just hash the entire ROM file. For larger games (particularly those on CD or DVD) we only hash what we consider to be the most important data to minimize load times.

For systems with writable media (mostly home computers), we have to make sure that we don't hash any files that may be modified by the game itself.

More information on how we identify games can be found [Game Identification doc](https://docs.retroachievements.org/Game-Identification/).

**Managed by**: RetroAchievements (requires libretro's acceptance).

It also worths to mention that the core must not modify the game's content in any way that would affect the hash, as this can make achievements support unviable. **This is managed by core developers**.


### Step 4: Configure the Web Server

In order to support a new console, the RetroAchievements web server must be properly configured to accept new game and achievement entries for that console.

**Managed by**: RetroAchievements


### Step 5: RALibretro

The core must function in RALibretro. This is usually only an issue if the core relies on some functionality not yet implemented in RALibretro (like the recently added keyboard and OpenGL 3D support), but some issues are caused by the RALibretro implementation being sufficiently different from the RetroArch implementation.

And [this page](http://docs.retroachievements.org/Emulator-Support-and-Issues/) lists the status of each core the last time they were tested.

**Managed by**: RetroAchievements


## When will RA support PlayStation 2?

Regarding PS2 support on RetroAchievements, the [libretro team is still working on the PCSX2 core](https://www.libretro.com/index.php/work-in-progress-pcsx2-libretro-core-in-development/). It seems that they're progressing quite well but it's still a work in progress.

Given those steps described above, in regards to PS2 we're still on step 1. Therefore, there are still a lot of work to be done before making it possible to support PS2 on RetroArchievements. So a realistic answer for the "PS2 when?" would be "not so soon".

And if you're interested in checking a list of the status of each supported core the last time they were tested, you can see it in [this doc page](http://docs.retroachievements.org/Emulator-Support-and-Issues/).

