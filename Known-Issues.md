# KNOWN ISSUES

Due to Linux's nature, you are bound to have issues with playing beatmania IIDX INFINTIAS. This could be due to factors such as your build of Wine, the distribution you're playing on, or even some bug within the game's code that somehow passed QA. This page is dedicated to known issues that are present when playing beatmania IIDX INFINITAS on Linux.

If you ever do come across any issues I may have missed, create an issue!

***

### The launcher's settings menu doesn't open
Your Wineprefix is missing `wine-mono`. Install it from your distribution's package manager, or click "install" when prompted if using a custom build. If `wine-mono` is not available from your distribution's package manager, you must install it manually. See [this page](https://gitlab.winehq.org/wine/wine/-/wikis/Wine-Mono) for instructions on how to do so.

Also, when installing the appropriate mono package for your build of Wine, you should export WINEPREFIX to the location of the prefix with beatmania IIDX INFINITAS when running the installer (ex. `$ WINEPREFIX="$HOME/.local/share/konaste" wine /path/to/wine-mono-*-x86.msi`)

### Fonts in the launcher's settings menu rendering as boxes
This is because the Wineprefix doesn't have any CJK (Chinese/Japanese/Korean) fonts to display. Until I find a fix for this, your best bet is to use `winetricks` to download and install the necessary fonts.

### Black screen when the game launches
If you launch the game and you've been stuck on a black screen for a while, try alt-tabbing to see if there's an error message hidden behind the game window. This error message is supposed to indicate that the game couldn't find a suitable audio device and must close. The cause for this issue is due to your WASAPI audio mode set to 排他モード (Exclusive mode), which Wine does not support, but it can be fixed by setting it to 共有モード (Shared mode).

### Game fails to start with 5-1501-0003 error
You will mostly encounter this issue if you play in a Wayland session. Due to Wayland's behavior, it will only expose your currently set refresh rate to all applications, which causes beatmania IIDX INFINITAS to not be able to find a suitable display mode. It can become annoying if you have a display that natively outputs at 75Hz, 90Hz, etc.

To fix this issue, set your refresh rate to either 60Hz or 120Hz if supported. You can optionally switch to a 16:9 resolution if you can't stand the game being stretched to fill your screen. Alternatively, you can play in an Xorg (X11) session, which will allow the game to automatically set your resolution and refresh rate.

### The game crashes after the KONAMI/e-amusement/BEMANI splash screens
This issue is caused by gstreamer not having access to any H.264 plugins on your system. If you run Ubuntu or any of its derivatives like Linux Mint, make sure you install the third-party multimedia codecs if you didn't do so when first installing your OS.

### Some songs have delayed keysounds
This is speculated to be due to a new audio container used for the newer beatmania IIDX versions since HEROIC VERSE. As of right now, there seems to be no fix for this. Unless you actively play the songs from Rootage and earlier, as well as the INFINITAS exclusive ones (which seem to also use the older audio container from my observations), this might be a deal breaker for you.