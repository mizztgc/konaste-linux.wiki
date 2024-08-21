# beatmania IIDX INFINITAS Error Code guide

You may encounter a couple of error messages while playing beatmania IIDX INFINITAS. Most of these messages are not all that helpful in telling you what happened, even if you do understand Japanese, but they do include a certain code that relates to a specific error. Even worse, you may not find any information pertaining to said errors, even if you tried to look them up on some obscure Japanese forum. That being said, this page will serve as a reference for known error codes you may come across.

**NOTICE FOR WINDOWS USERS:** Because this GitHub repository is centered around getting beatmania IIDX INFINITAS working on Linux, there may be some terms you may not be familiar with.

***

### 1-0
Login token error. This occurs when you try to run the game with a token that has already been used, or is invalid. Remember that these tokens can only be used _once_.

### 5-1501-0003
Display error. If you're running the game outside of a virtual desktop, make sure your display is set to a resolution between 1280x720 and 1920x1080, and your refresh rate set to 60Hz (or 120Hz if supported by your display).

### 5-1501-0025
Audio error. Make sure the game's audio setting is set to WASAPI (shared) and not WASAPI (Exclusive).

### 5-1512-1041
Network error. Cause for this is unknown.

### 5-1564-5011
Update error. Cause for this is mostly unknown, but is related to Flatpak.

### 5-1591-0002
FPS check error. Occurs when the game is running at a frame rate higher than what your selected video mode allows.

### 5-1601-0013
Registry key error. The launcher isn't able to find the needed keys for locating the directories that contain both the launcher data, as well as the game resources. You can run `infinitas fix-registry` to fix this issue.
