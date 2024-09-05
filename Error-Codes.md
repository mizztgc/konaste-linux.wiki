You may encounter a couple of error messages while playing beatmania IIDX INFINITAS. Most of these messages are not all that helpful in telling you what happened, even if you do understand Japanese, but they do include a certain code that relates to a specific error. Even worse, you may not find any information pertaining to said errors, even if you tried to look them up on some obscure Japanese forum. That being said, this page will serve as a reference for known error codes you may come across.

**NOTICE FOR WINDOWS USERS:** Because this GitHub repository is centered around getting beatmania IIDX INFINITAS working on Linux, there may be some terms you may not be familiar with.

***

### 1-0
Login token error. This occurs when you try to run the game with a token that has already been used, or is invalid. Remember that these tokens can only be used _once_.

### 5-1501-0003
Display initialization error. This occurs when you're attempting to run the game at an unsupported resolution and/or refresh rate. To fix this issue, make sure your display supports a minimum of 1280x720 at 60Hz (1920x1080 is recommended).

If you're on Wayland, you're bound to see this error message a lot. This is because Wayland only exposes your currently set refresh rate to the game, which can be a living nightmare if you run a display with a native refresh rate that is higher than either 60Hz or 120Hz. To fix this, drop your display's refresh rate to 60Hz (or 120Hz if supported). Thankfully, you will not need to adjust your resolution, unless you're on a non-16:9 display and can't stand the game window being stretched.

You can also try running the game in a Gamescope session, but it is currently unsupported. Running the game in a Wine virtual desktop can also work, _but some custom builds may force the virtual desktop to run at your current resolution and refresh rate_.

### 5-1501-0025
Audio error. Make sure the game's WASAPI setting is set to **共有モード** (shared) and not **排他モード** (exclusive).

### 5-1502-0042
The e-amusement Cloud servers are down for maintenance. Occurs daily between 5am-7am JST (8pm-10pm UTC).

### 5-1505-0005
Audio error. Make sure your preferred audio device is connected and/or enabled.

### 5-1512-1041
Network error. Cause for this is unknown.

### 5-1548-0002
Unknown. Speculated to be related to the game not being able to find the Visual C++ 2010 runtime DLL.

### 5-1564-5011
Update error. Cause for this is mostly unknown, but is related to Flatpak.

### 5-1591-0002
FPS check error. Occurs when the game is running way faster (FPS is higher than either 60 or 120) than it was designed to.

**Please make sure you are _NOT_ changing your refresh rate while the game is running!**

### 5-1601-0013
Registry key error. Occurs when the launcher isn't able to find the needed keys for locating the directories that contain both the launcher data, as well as the game resources. You can run `infinitas fix-registry` to fix this issue.
