This page covers various error codes you may come across while playing.

> [!NOTE]
> - Not all error codes are covered on this page.
> - As of right now, only **beatmania IIDX INFINITAS** is covered.

---

## All Games

### 5-1601-0013

The game launcher is unable to locate the registry keys for either the install directory (`InstallDir`), resource directory (`ResourceDir`), or both.

> [!TIP]
> You can use Regedit or `reg query` to check if the keys exist, and add them if necessary:
>
> <img width="897" height="530" alt="A terminal output showing the keys of 'HKLM\SOFTWARE\KONAMI\beatmania IIDX INFINITAS' and a Regedit window showing the same" src="https://github.com/user-attachments/assets/75a4f4c1-224d-4d42-af0c-7ecde240359d" />

### 5-1601-0016

The game launcher was able to locate the necessary registry keys, but the path associated with `InstallDir` points to a location that is either invalid or doesn't exist.

### 5-1601-0017

Same as above, but the fault is within `ResourceDir` instead.

### ReadErr

Unknown. This is related a change made with Wine 11.5 that breaks the updaters (see: [#12](https://github.com/mizztgc/konaste-linux/issues/12)).

## beatmania IIDX INFINITAS

### 5-1501-0003

**Display initialization error**. The game was unable to find a suitable refresh rate to run at. If you are on a Wayland session, you must manually adjust your refresh rate to 60Hz (or 120Hz, if supported by your display).

### 5-1501-0005

**Audio error**. Make sure your preferred audio device is connected and/or enabled within your DE/WM's settings.

### 5-1501-0025

**Audio initialization error**. As of writing this, Wine does not support WASAPI Exclusive Mode, and running IIDX in this mode will cause the game to complain about not being able to find an audio device to use. To fix this, ensure your audio mode is set to **共有モード (Shared Mode)** and not **排他モード (Exclusive Mode)**.

### 5-1501-0042

The e-amusement servers are down for maintenance.

### 5-1512-1047

**NETWORK BOOT ERROR**. This is more than likely a connection time out.

### 5-1512-1041

You are attempting to run the full version of beatmania IIDX INFINITAS without the necessary subscription. ***Stop it.***

### 5-1513-0003

**NETWORK STATUS NOT ONLINE**. More than likely caused by your system not being connected to the internet.

### 5-1532-0001

**UPDATE ITEM FAIL**. This may be caused by the game failing to retrieve information about your DJ DATA settings due to a connection time out. *It probably has something to do with Wine's implementation of winhttp*.

### 5-1548-0002

The game/launcher is unable to find the Visual C++ 2010 runtime.

### 5-1560-0002

**SOUND DATA CREATE ERROR**. GStreamer does not have the necessary plugin for decoding the WMA-based containers in newer IIDX songs. This can be resolved by installing `gst-plugins-ugly`.

### 5-1564-5011

Unknown. Possibly related to your internet.

### 5-1591-0002

**FPS CHECK ERROR**. You'll mainly see this if beatmania IIDX INFINITAS is running at a FPS higher than 60 or 120, depending on what mode you're using.

> [!WARNING]
> Do ***NOT*** adjust your display's refresh rate while the game is running!

## SOUND VOLTEX EXCEED GEAR コナステ

*\<placeholder\>*

## DanceDanceRevolution GRAND PRIX

### 5-1699-0000

Unknown. May be related to Proton.

## GITADORA コナステ

*\<placeholder\>*

## ノスタルジア // NOSTALGIA

*\<placeholder\>*

## pop'n music Lively

### 5-1500-0008

**WINDOW INITIALIZE ERROR**. Manually set your display's refresh rate to 60Hz or play in windowed mode.

## ボンバーガール // Bomber Girl

*\<placeholder\>*


