You may encounter a couple of error messages while playing beatmania IIDX INFINITAS. Most of these messages are not all that helpful in telling you what happened, even if you do understand Japanese, but they do include a certain code that relates to a specific error. Even worse, you may not find any information pertaining to said errors, even if you tried to look them up on some obscure Japanese forum. That being said, this page will serve as a reference for known error codes you may come across.

**NOTICE FOR WINDOWS USERS:** Because this GitHub repository is centered around getting beatmania IIDX INFINITAS working on Linux, there may be some terms you may not be familiar with.

***

### 1-0
Login token error. This occurs when you try to run the game with a token that has already been used, or is invalid. Remember that these tokens can only be used _once_.

### 5-1501-0003
Display error. Occurs when you're attempting to run the game at an unsupported resolution and/or refresh rate. To fix this issue, set your resolution to either 1280x720 or 1920x1080, and your refresh rate to 60Hz (or 120Hz if supported by your display). Running the game within a Wine virtual desktop or gamescope session can fix this issue as well.

**This error usually appears when you run the game in a Wayland session, and your refresh rate is set to a value higher than 120Hz**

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

### 5-1601-0013
Registry key error. Occurs when the launcher isn't able to find the needed keys for locating the directories that contain both the launcher data, as well as the game resources. You can run `infinitas fix-registry` to fix this issue.
