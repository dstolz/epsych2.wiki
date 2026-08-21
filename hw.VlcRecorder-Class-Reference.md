# <img src="images/icons/hardware.svg" width="26" height="26" alt=""> `hw.VlcRecorder` Class Reference

The backend that runs VLC as a tracked child process for webcam preview and session recording: [obj/+hw/@VlcRecorder/VlcRecorder.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bhw/%40VlcRecorder/VlcRecorder.m).

This page is the class card. For setting a rig's camera up, read [[Video-and-Peripherals]].

## Class diagram

Everything below is in the `hw` package; the diagram drops the prefix.

```mermaid
classDiagram
    direction LR

    class Interface {
        <<abstract>>
        +connect()*
        +get_parameter(name)*
        +set_parameter(name, value)*
        +trigger(name)*
    }

    class VlcRecorder {
        +HW
        +Module
        +IsConnected
        +Type
        +mode
        -vlcExePath_
        -deviceName_
        -recordingFile_
        -mediaUri_
        -displayBanner_
        -frameRate_
        -resolution_
        -cropTop_
        -minimalView_
        -alwaysOnTop_
        -isRecording_
        -rcPort_
        -vlcProc_
        +connect()
        +disconnect()
        +delete()
        +trigger(name)
        +set_parameter(name, value)
        +get_parameter(name)
        +selectDevice()
        +selfTest(Invasive)
        +setupGUI(varargin)
        +getCreationSpec()$
        +findVlcExe()$
        +listDevices()$
        #setup_interface()
        #close_interface()
        -launchVlc_()
        -buildVlcArgs_()
        -cropFilterSpec_()
        -stopVlc_()
        -sendRcQuit_()
        -isVlcRunning_()
        -pickFreePort_()
    }

    class VlcRecorderSetup {
        +preview with crop ROI
    }

    Interface <|-- VlcRecorder
    VlcRecorder ..> VlcRecorderSetup : setupGUI() opens

    note for VlcRecorder "The device is an OS process, not a bus. vlcProc_ is a System.Diagnostics.Process and rcPort_ a private localhost port; only the VLC instance this object launched is ever touched."
```

## The process model

VLC runs as a tracked child (`System.Diagnostics.Process`) with its remote-control interface bound to a **private localhost TCP port**, picked free at launch by `pickFreePort_`. Stopping sends `quit` over that port so VLC shuts down cleanly and the muxer finalises the output file; if VLC does not exit promptly the process is closed, then killed, as a fallback.

That indirection is what makes the backend safe on a shared machine: **only the instance this object launched is ever touched**. Nothing enumerates or kills VLC by name.

Configuration is applied by *launching* VLC, not by talking to it. The command line is assembled by `buildVlcArgs_`:

- **No `RecordingFile`** → display-only mode.
- **`RecordingFile` set** → the stream is transcoded to H.264 and duplicated to both the display window and the file (`--sout`).

The sout chain cannot be changed on a running instance, which is why `StartRecord` and `StopRecord` briefly restart the VLC window.

## Parameters

Exposed on a single module, all `Access = 'Any'`:

| Parameter | Type | Default | Note |
|---|---|---|---|
| `DeviceName` | String | `'Integrated Camera'` | DirectShow video device name |
| `VlcExePath` | String | auto-detected | Path to `vlc.exe`, found by `findVlcExe` in the standard install locations |
| `RecordingFile` | File | `''` | Output path. Empty = display only |
| `MediaFile` | String | `'dshow://'` | The media URI passed to VLC |
| `DisplayBanner` | String | `''` | Text overlaid on the window and used as its title |
| `FrameRate` | Float | `30` | Forced via `--dshow-fps`. `0` = camera default |
| `Resolution` | Integer[2] | `[0 0]` | `[width height]` via `--dshow-size`. `[0 0]` = camera default |
| `CropTop`/`CropBottom`/`CropLeft`/`CropRight` | Integer | `0` | Pixels cropped from each edge |
| `MinimalView` | Boolean | `true` | Open VLC in minimal view (`--qt-minimal-view`): video and playback controls, no menu bar, playlist, or status bar. `PersistWithPhase` |
| `AlwaysOnTop` | Boolean | `false` | Keep the VLC window above other windows (`--video-on-top`). `PersistWithPhase` |

`MinimalView` and `AlwaysOnTop` shape the window VLC opens rather than the frame it captures, and take effect at the next launch — neither changes a window already open.

### Triggers

| Trigger | Effect |
|---|---|
| `Play` | Launch VLC. Records to `RecordingFile` if one is set |
| `Stop` | Close VLC and finalise any recording |
| `Pause` | No-op — not supported over the command line |
| `StartRecord` | Restart VLC with recording enabled. Requires `RecordingFile` |
| `StopRecord` | Restart VLC in display-only mode |

## Defaults that are decisions

Almost every default here is a workaround for something that goes wrong quietly, which is why they are worth stating:

- **A `.mp4` extension is silently replaced with `.ts`.** VLC's mp4 muxer writes broken timestamps for camera captures — a file that plays for a few seconds and then reports the wrong duration. Only `.avi` and `.ts` are kept.
- **Prefer `.ts` when crash robustness matters.** An MPEG-TS file stays playable even if VLC dies mid-recording; `.avi` needs the clean shutdown `trigger('Stop')` performs to write its index. Both open in VLC and in MATLAB's `VideoReader`.
- **`FrameRate` defaults to `30`, not to the camera's own default.** The Logi C270 test camera defaults to **5 fps** — a rate that looks like a broken recording rather than a configuration choice.
- **`DisplayBanner` is applied in display-only mode only**, so it can never be burned into a recording.
- **Crop values are rounded up to an even number**, because x264 requires it.
- **`Resolution = [0 0]` and `FrameRate = 0` both mean "camera default"** — a sentinel rather than a separate flag, so a protocol that never set them behaves as an unconfigured camera does.
- **The two window options are stated on *every* launch, in the positive or `--no-` form** — never only when enabled. VLC persists them in the user's own `vlcrc`, so an operator who once pressed `Ctrl+H` (minimal view) or set always-on-top in their personal VLC would otherwise carry that setting silently into every session on the rig.
- **Both are declared `PersistWithPhase`.** They are settings an operator sets and leaves rather than momentary buttons, and without the flag `hw.Parameter.isTransientControl` treats any Boolean the trial dispatcher never refreshes as a button press — so a saved phase would drop them.

## Methods

| Method | Role |
|---|---|
| `connect()` / `disconnect()` | Initialise and tear down the interface. `disconnect` and `delete` both stop VLC — a MATLAB error must not leave a camera process behind |
| `trigger(name)` | The five triggers above |
| `set_parameter` / `get_parameter` | Write and read the private configuration fields |
| `selectDevice()` | Prompt for a DirectShow device and return the selection |
| `selfTest(Invasive)` | **VLC executable** — `fail` when `vlc.exe` cannot be found or the configured path is not a file. **Capture device** — `warn` when `DeviceName` is blank. **Device enumeration** (invasive only) — `fail` when no DirectShow device exists, or when the configured one is not among those found |
| `setupGUI(varargin)` | Opens `gui.VlcRecorderSetup` — a live preview with an interactive crop ROI, for configuring `DeviceName`, `FrameRate`, `Resolution`, the four `Crop*` parameters, and the two VLC-window checkboxes |
| `findVlcExe()` | Static. Locates `vlc.exe` in the standard install locations |
| `listDevices()` | Static. Enumerates DirectShow video devices |

## Usage

```matlab
I = hw.VlcRecorder();
I.connect();

I.set_parameter('DeviceName',    'Logi C270 HD WebCam');
I.set_parameter('RecordingFile', 'C:\data\SUBJ01\capture.ts');
I.trigger('Play');
% ... session runs ...
I.trigger('Stop');          % VLC quits cleanly; the muxer finalises the file
```

Configure the crop interactively:

```matlab
I.setupGUI();               % gui.VlcRecorderSetup: preview + crop ROI
```

Display-only, with an on-screen label:

```matlab
I.set_parameter('RecordingFile', '');
I.set_parameter('DisplayBanner', 'Box 2 — SUBJ01');
I.trigger('Play');
```

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[hw.Interface Class Reference|hw.Interface-Class-Reference]] — the contract this implements
- [[Video-and-Peripherals]] — setting a rig's camera and reward pump up
- [[Data-and-Save-Functions]] — how a recording is named alongside the session `.mat`
- [[RunExpt-SelfTest]] — where the `selfTest` results surface
- Repo doc: [hw_VlcRecorder.md](https://github.com/dstolz/epsych2/blob/master/documentation/hw/hw_VlcRecorder.md)
