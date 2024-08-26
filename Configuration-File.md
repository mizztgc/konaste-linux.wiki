Infinitas for Linux will create a configuration file to help remember your choices from when you ran the install script. This file is located at `~/.config/konaste/infinitas.conf`. This page contains a list of options you can set for running beatmania IIDX INFINITAS:

***

### prefix
Specifies the path to the Wineprefix directory. This will default to `~/.local/share/konaste`.

### customWineDir
Specifies the path to a custom Wine build. Leaving this option blank will have the script attempt to use your distro's native build of Wine, or the executable located within your PATH environment variable. _**Do not point this directly to the Wine executable.**_

### use_flatpak
Forces the game to use the Flatpak build of Wine instead of your system's native build. Useful if you run a distribution that has an out-of-date build of Wine, is immutable by design, or if you run a Steam Deck. _**This option will override `customWineDir`.**_

**WARNING:** Due to Flatpak's sandboxed design, you may have issues with downloading the base beatmania IIDX INFINITAS game, as well as song data (keysounds, movies, overlays, etc.). It is _**HIGHLY RECOMMENDED**_ to use a native or custom build of Wine to prevent issues like these from appearing. However, if you use a stable distro like Debian and/or only have access to a version of Wine older than 9.x, _you may need to switch over to your distro's unstable repository, or install a more up-to-date distro._

### use_winevd
Forces the game to run within a Wine virtual desktop. Useful if your display's resolution is higher than 1920x1080.

### use_gamemode
Tells the script to run the game using Feral Interactive's [gamemode](https://github.com/FeralInteractive/gamemode) to temporarily enable optimizations for improved performance. _**Requires gamemode to be installed.**_

### use_gamescope
Tells the script to run the game through Valve's [gamescope](https://github.com/ValveSoftware/gamescope) to help alleviate some display setting quirks. _**Requires gamescope to be installed.**_

**BE WARNED:**
* Gamescope does not play well with Wine. The reasons for this are as follows:
  * The gamescope process will freeze upon closing the game, which may force you to manually kill the process.
  * In some cases, the IIDX INFINITAS launcher process may end the entire gamescope session, which also causes the game process to not open.
* Do not enable this if you run an NVIDIA GPU. Even if you do have the necessary kernel parameters set, gamescope may still throw core dumps at you.
  * If you run a system with hybrid graphics like a gaming laptop, force the gamescope process to run using your processor's iGPU.

### pa_latency
Tells the script to give PulseAudio a specified amount of time (in ms) to delay audio. While this can fix the crackily/_DistorteD_ audio you may experience, _**it will increase latency**_. If you need this value set, my recommendation is to use a value that is greater than or equal to 40ms.

### env_vars
Passes the specified environment variables to the script for use with beatmania IIDX INFINITAS.
    example:
       `env_vars=( DXVK_FILTER_DEVICE_NAME="AMD Radeon Graphics" WINEESYNC=1 )`