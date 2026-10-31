# Game Issues

This page is for documenting issues you may come across with each Konaste game when running them under Wine/Proton. If you have an issue that isn't documented here, create a new issue and document your findings. 

> [!NOTE]
> If you're specifically looking for error codes, [click here](https://github.com/mizztgc/konaste-linux/wiki/Error-Codes).

## All Games

### The game launcher's settings application does not open

Each Konaste game (except Bomber Girl) have a separate application for adjusting settings before launch. The settings application utilizes the \.NET framework, which Wine/Proton does not support without the **mono** framework installed. The solution to this issue is to install the `wine-mono` package from your distribution's package manager.

> [!NOTE]
> If your distribution does not package `wine-mono`, you will need to install it manually (unless you installed it through the pop-up that shows during the prefix's initialization). You can learn more about `wine-mono` and how to install it [here](https://gitlab.winehq.org/wine/wine/-/wikis/Wine-Mono).

### The game stays on a black screen on launch

In many cases, check if there's an error message behind the window (Alt+Tab can help). This error message will usually mention that the game is unable to find an audio device to use, which can occur because of Wine/Proton not supporting WASAPI's exclusive mode.

To get pass this, you will need to switch your audio mode from **WASAPI 排他モード (Exclusive Mode)** to **WASAPI 共有モード (Shared Mode)**

> [!IMPORTANT]
> **SOUND VOLTEX EXCEED GEAR** also has an option for DirectSound, which does work under Wine/Proton, ***but it is highly discouraged***. Additionally, ***do not enable the low latency mode, otherwise the game will crash***!

### The game has no audio

The rhythm games require PipeWire to output audio at a sample rate of 44100Hz. Konaste Linux gets around this by creating a virtual loopback device (via `pw-loopback`), which is configured for this rate. If you can verify the loopback device is in fact running, check to see if it's muted.

Bomber Girl doesn't require this workaround because it runs on Unity. You know, a ***proper*** game engine.

## beatmania IIDX INFINITAS

### Keysounds are cut-off/delayed

Starting with IIDX 25 CANNON BALLERS, and becoming the norm with HEROIC VERSE, newer IIDX songs utilize WMA-based audio containers, in which gstreamer, the multimedia libraries responsible for audio/video decoding, has issues with. While still playable, it may become incredibly jarring if you're used to playing on Windows or at your local arcade.

There have been some efforts to patch gstreamer's WMA decoding to fix this issue, notably in the form of a [custom fork of GE-Proton](https://github.com/atty303/proton-ge-custom) by [atty303](https://github.com/atty303). While it does not fully resolve the issue, it does make the newer songs more tolerable.

> [!IMPORTANT]
> This fork of GE-Proton requires the use of [umu-launcher](https://github.com/Open-Wine-Components/umu-launcher), which is not currently supported with Konaste Linux.

### Game crashes after logo splash screen

This is due to your system not having the necessary H.264 codecs installed. You can fix this issue by installing `gst-plugins-ugly`, which features the necessary plugin for decoding the menu BGAs.

### Game crashes in some songs with overlays

Some songs that utilize overlays may crash the game. This behavior has been noted in the following songs (although there may be more):

- **共鳴遊戯の華** (PENDUAL, basic course)
- **chrono diver -fragment-** (PENDUAL, vol. 8)
- **Rave\*it!! Rave\*it!!** (PENDUAL, vol. 8)

This issue is caused by your prefix missing some necessary DirectX 9.0c libraries, which you will need to install and set overrides for them. If you have `winetricks` installed, run the following in your terminal:

```sh
WINEPREFIX=$HOME/.local/share/konaste winetricks d3dx9 d3dx9_43 d3dcompiler_43
```

Now you can go back to IIDX INFINITAS and replay the song that caused the crash before.

> [!TIP]
> Disabling BGAs can also fix this issue, *but what's the fun in that?*

### 5-1501-0003 error when starting game

See [Error Codes#5-1501-0003](https://github.com/mizztgc/konaste-linux/wiki/Error-Codes#5-1501-0003)

## SOUND VOLTEX EXCEED GEAR

### Live2D models not rendering

You are missing some necessary DirectX 9.0c libraries. If you have `winetricks` installed, run the following in a terminal:

```sh
WINEPREFIX=$HOME/.local/share/konaste winetricks d3dx9 d3dx9_43 d3dcompiler_43
```

([#13](https://github.com/mizztgc/konaste-linux/issues/13))