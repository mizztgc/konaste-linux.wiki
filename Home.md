Welcome to the infinitas-for-linux wiki!

This wiki page serves as a guide for running beatmania IIDX INFINITAS on Linux. **Also, this is still under construction.**

Join the (totally not dead) Discord server [here](https://discord.gg/snPwbvagWZ)!

# What is this script?
This is a script meant for managing and launching beatmania IIDX INFINITAS: A Japanese subscription-based (ugh) rhythm game for PC developed by KONAMI, and based on their already successful arcade franchise of the same name, using Wine.

# Why need a whole script for this? Why can't I just install the game normally through Wine?
The installer ALWAYS crashes on Wine for some reason. It doesn't matter what build you use, what install settings you choose, the installer doesn't want to cooperate on Linux. Thankfully enough, it _is_ in .msi format, meaning utilities like `msitools` can easily extract the files from the installer.

Aside from that, the other reason stems from the fact that audio issues are prevalent on Linux, and this has been a major hindrance for me getting this game working properly. I really wish I was kidding, but unfortunately, I'm not. Depending on your settings, the game always tries to run at a sample rate of 48kHz, which always ends up with no sound, as well as a journal full of 'fixme' errors.

# Special thanks
* [This Reddit thread](https://www.reddit.com/r/bemani/comments/yardc2/anyone_run_their_konasute_infinitas_sdvx_etc/) [(this comment specifically)](https://www.reddit.com/r/bemani/comments/yardc2/comment/ke5z7mi/)
* [Bombergirl on Linux](https://rentry.org/bombergirl-linux) guide