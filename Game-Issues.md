# Game Issues

This page is for documenting issues you may come across with each Konaste game when running them under Wine/Proton. If you have an issue that isn't documented here, create a new issue and document your findings. 

> [!NOTE]
> If you're specifically looking for error codes, [click here](https://github.com/mizztgc/konaste-linux/wiki/Error-Codes).

## All/Some Games

These issues affect either all or a couple games.

### The game launcher's settings application does not open

Each Konaste game (except Bomber Girl) have a separate application for adjusting settings before launch. The settings application utilizes the \.NET framework, which Wine/Proton does not support without the **mono** framework installed. The solution to this issue is to install the `wine-mono` package from your distribution's package manager.

> [!TIP]
> When initializing or updating the prefix, you may see a pop-up asking if you want to download & install the version of mono that is compatible with your build of Wine. This only happens if Wine cannot find the `wine-mono` installer that's compatible with the build of Wine on your system. You can allow the installation if you'd wish.
>
> If you also see a pop-up asking if you'd like to install `wine-gecko`, you can say no. It's not needed for the games to work.

### The game fails to initialize the display on Wayland

Due to how Wayland is coded, it only exposes the display's current refresh rate to all applications, \"mainly for security reasons\". Additionally, it doesn't allow for Wine nor the game to adjust the resolution & refresh rate as needed, like on Windows and when running on X11 sessions (assuming `xrandr` is installed). As a result, in some games like beatmania IIDX INFINITAS & pop'n music Lively, you may see an error message once the game window is created. SOUND VOLTEX will opt to use software vsync, which may cause jittering & latency issues.

Unfortunately, the only fix for this issue is to manually set your refresh rate to 60 Hz or 120 Hz (if supported by your display; also recommended for IIDX). You can leave your resolution as is, but you run the risk of the game window being stretched, mainly on non-16:9 displays.

### The game stays on a black screen on launch

In many cases, check if there's an error message behind the window (Alt+Tab can help). This error message will usually mention that the game is unable to find an audio device to use, which can occur because of Wine/Proton not supporting WASAPI's exclusive mode.

To get pass this, you will need to switch your audio mode from **WASAPI 排他モード (Exclusive Mode)** to **WASAPI 共有モード (Shared Mode)**

> [!IMPORTANT]
> **SOUND VOLTEX EXCEED GEAR** also has an option for DirectSound, which does work under Wine/Proton, ***but it is highly discouraged***. Additionally, ***do not enable the low latency mode, otherwise the game will crash***!

### No audio in IIDX & SOUND VOLTEX

**beatmania IIDX INFINITAS** & **SOUND VOLTEX EXCEED GEAR** require PipeWire to output audio at a sample rate of 44100 Hz. By default, PipeWire, the audio/video daemon used on most recent Linux distros, is configured to output audio at a sample rate of 48000 Hz. Because of this, it results in both games not being able to output audio. Konaste Linux gets around this by creating a virtual loopback device (via `pw-loopback`), which is configured for this rate.

If you can verify the loopback device is in fact running, check to see if it's muted.

### Alt-tabbing issues

Each of the games have the issue where alt-tabbing out and back in will cause the window to reappear in the top-left portion of your screen as a tiny box. The solution is to force Wine to use the Wayland driver instead of the default X11 one:

```sh
WINEPREFIX="$HOME/.local/share/konaste" wine reg add 'HKCU\SOFTWARE\Wine\Drivers' /v 'Graphics' /t 'REG_SZ' /d 'wayland,x11' /f '/reg:64'
```

> [!WARNING]
> Ensure your version of Wine was built with and includes the Wayland driver!

### No BGAs in DanceDanceRevolution GRAND PRIX & GITADORA

This is an issue pertaining to GStreamer. You can easily fix this by forcing Wine to use the ffmpeg backend for Media Foundation (requires ffmpeg & Wine 10.0 or later). To do so, open a terminal and run the following command:

```sh
WINEPREFIX="$HOME/.local/share/konaste" wine reg add 'HKCU\SOFTWARE\Wine\MediaFoundation' /v 'DisableGstByteStreamHandler' /t 'REG_DWORD' /d 1 /f '/reg:64'
```

> [!WARNING]
> Using ffmpeg as your Media Foundation backend instead of GStreamer may cause issues with newer songs in **beatmania IIDX INFINITAS**!

## beatmania IIDX INFINITAS

### Keysounds are cut-off/delayed

Starting with IIDX 25 CANNON BALLERS, and becoming the norm with HEROIC VERSE, newer IIDX songs utilize WMA-based audio containers, in which gstreamer, the multimedia libraries responsible for audio/video decoding, has issues with. While still playable, it may become incredibly jarring if you're used to playing on Windows or at your local arcade.

There have been some efforts to patch gstreamer's WMA decoding to fix this issue, notably in the form of a [custom fork of GE-Proton](https://github.com/atty303/proton-ge-custom) by [atty303](https://github.com/atty303). While it does not fully resolve the issue, it does make the newer songs more tolerable.

> [!IMPORTANT]
> This fork of GE-Proton requires the use of [umu-launcher](https://github.com/Open-Wine-Components/umu-launcher), which is not currently supported with Konaste Linux.

Additionally, switching Wine's Media Foundation backend to ffmpeg introduces another issue: the base track and keysounds turn into loud static. The cause for this is still unknown, but it could probably be due to ffmpeg decoding the audio at an incorrect bit quality and/or sample rate.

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

## SOUND VOLTEX EXCEED GEAR

### Live2D models not rendering ([#13](https://github.com/mizztgc/konaste-linux/issues/13))

You are missing some necessary DirectX 9.0c libraries. If you have `winetricks` installed, run the following in a terminal:

```sh
WINEPREFIX=$HOME/.local/share/konaste winetricks d3dx9 d3dx9_43 d3dcompiler_43
```

## DanceDanceRevolution GRAND PRIX

None so far...

## GITADORA

None so far...

## NOSTALGIA

None so far...

## pop'n music Lively

### Game runs above 60 FPS in windowed mode

This isn't really that much of an issue, per se, but it is notable. This doesn't affect the game speed in any way, unlike IIDX.

## Bomber Girl

None so far...
