Due to Linux's nature, you are bound to have issues with playing beatmania IIDX INFINTIAS. This could be due to factors such as your build of Wine, the distribution you're playing on, or even some bug within the game's code that somehow passed QA. This page is dedicated to known issues that are present when playing beatmania IIDX INFINITAS on Linux.

If you ever do come across any issues I may have missed, create an issue!

***

# WAYLAND
Despite Wayland being a newer protocol meant to replace the archaic Xorg, it still has its fair share of issues, and is also the reason why I'm recommending you play on Xorg.

### Game fails to start with 5-1501-0003 error
This is because the game is unable to find a suitable display mode, but mostly has to do with your current refresh rate. Because of how Wayland is programmed, applications aren't able to see any available refresh rate other than the one you have currently set. Setting your refresh rate to either 60Hz or 120Hz can solve this issue, but may be an annoyance for some. Running the game in a Wine virtual desktop can also fix this issue, IF you're willing to play in windowed mode on higher-res displays.

### Error messages show no text
This is due to Wine's Wayland driver.

# FLATPAK
As much as I really want to keep supporting Flatpak, its long command syntax combined with Bash seeing the syntax as one whole command (`bash: flatpak run <blah blah blah> org.winehq.Wine start <blah blah blah>: command not found`) makes me want to pull out every strand of hair on my scalp.

### Error code 5-1564-5011 / Failed to download (any) data (-7)
This is more than likely due to Flatpak's sandboxed nature, especially given the fact that the prefix is outside of Wine's designated application data folder. I'm still looking at trying to find a way to fix this issue.

# SONG RELATED
Even the songs in this game have issues as well, of which I have no idea how to fix. Here's a list of songs that have issues:
* **rough percussionythm** has awkward keysounding on all difficulties
* **共鳴遊戯の華**'s overlay crashes the game
  * The reason appears to be related to Wine 9.15. Downgrading to Wine 9.14 or using an older 9.x custom build can fix this.

# MISC
Any miscellaneous isues belong here.

### The launcher's settings menu doesn't open
Your Wineprefix is missing `wine-mono`. Install it from your distribution's package manager, or click "install" when prompted if using a custom build.

### Fonts in the launcher's settings menu rendering as boxes
This is because the Wineprefix doesn't have any CJK (Chinese/Japanese/Korean) fonts to display. Until I find a fix for this, your best bet is to use `winetricks` to download and install the necessary fonts.