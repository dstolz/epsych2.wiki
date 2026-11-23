# <img src="images/icons/hardware.svg" width="26" height="26" alt=""> `hw.VlcRecorder` Class Reference

The backend that runs VLC as a tracked child process for webcam preview and session recording: [obj/+hw/@VlcRecorder/VlcRecorder.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bhw/%40VlcRecorder/VlcRecorder.m).

This page is the class card. For setting a rig's camera up, read [[Video-and-Peripherals]].

## Class diagram

`Interface` and `VlcRecorder` are in the `hw` package; the diagram drops the prefixes. `$` marks a static member, `#` a protected one, `-` a private one.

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
        +CAPTION_POSITIONS
        +CAPTION_COLORS
        +TRANSFORMS
        +LEGACY_DEFAULT_DEVICE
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
        +expandCaption(template, tokens)$
        +sampleCaption(template)$
        +findVlcExe()$
        +chooseDevice(configured, devices)$
        +listDevices()$
        +listAudioDevices()$
        #setup_interface()
        #close_interface()
        -launchVlc_()
        -resolveDeviceName_()
        -buildVlcArgs_()
        -videoFilterSpec_()
        -marqOpts_(txt, position, color, fontSize)
        -resolvedCaption_()
        -stopVlc_()
        -sendRcQuit_()
    }

    class VlcRecorderSetup {
        +preview with crop ROI
    }

    class RunExpt {
        -getVlcRecorder_()
        -videoCaptionText_(recordingFile)
    }

    Interface <|-- VlcRecorder
    VlcRecorder ..> VlcRecorderSetup : setupGUI() opens
    RunExpt --> VlcRecorder : one per session, sets CaptionText per run

    note for VlcRecorder "The device is an OS process, not a bus. vlcProc_ is a System.Diagnostics.Process and rcPort_ a private localhost port; only the VLC instance this object launched is ever touched. Each parameter is held in a private field of its own (deviceName_, transform_, captionTemplate_, ...), elided here."
```

`VlcRecorderSetup` is `gui.VlcRecorderSetup` and `RunExpt` is `epsych.RunExpt`, which owns the recorder a session uses.

## The process model

VLC runs as a tracked child (`System.Diagnostics.Process`) with its remote-control interface bound to a **private localhost TCP port**, picked free at launch by `pickFreePort_`. Stopping sends `quit` over that port so VLC shuts down cleanly and the muxer finalises the output file; if VLC does not exit promptly the process is closed, then killed, as a fallback.

That indirection is what makes the backend safe on a shared machine: **only the instance this object launched is ever touched**. Nothing enumerates or kills VLC by name.

Configuration is applied by *launching* VLC, not by talking to it. The command line is assembled by `buildVlcArgs_`:

- **No `RecordingFile`** → display-only mode.
- **`RecordingFile` set** → the stream is transcoded to H.264 (plus an MPEG audio track when `RecordAudio` is on) and duplicated to both the display window and the file (`--sout`).

The sout chain cannot be changed on a running instance, which is why `StartRecord` and `StopRecord` briefly restart the VLC window — and why every parameter on this page takes effect at the next launch, never on a window already open.

## Parameters

Exposed on a single module, all `Access = 'Any'`:

| Parameter | Type | Default | Note |
|---|---|---|---|
| `DeviceName` | String | `''` | DirectShow video device name; must match a camera on this machine. Empty = the first camera Windows reports, chosen at launch (see [Choosing the camera](#choosing-the-camera)) |
| `VlcExePath` | String | auto-detected | Path to `vlc.exe`, found by `findVlcExe` in the standard install locations |
| `RecordingFile` | File | `''` | Output path. Empty = display only |
| `MediaFile` | String | `'dshow://'` | The media URI passed to VLC |
| `DisplayBanner` | String | `''` | Text overlaid on a display-only window (top centre, yellow) and used as its title |
| `EnableCaption` | Boolean | `false` | Burn a caption into the **recording**. `PersistWithPhase` |
| `CaptionTemplate` | String | `'{subject}  {datetime}'` | Caption text with `{tokens}`, filled in when recording starts |
| `CaptionText` | String, not visible | `''` | The resolved caption actually burned in. Empty = expand `CaptionTemplate` here |
| `CaptionPosition` | String | `'southwest'` | Cardinal corner — the field names of `CAPTION_POSITIONS` are its `Values` |
| `CaptionSize` | Integer, px | `20` | Font size, clamped to 6–200 |
| `CaptionColor` | String | `'yellow'` | One of the field names of `CAPTION_COLORS` |
| `Transform` | String | `'none'` | Rotate or flip the frame; one of `TRANSFORMS`. Applies to the recording and the preview alike |
| `FrameRate` | Float | `30` | Forced via `--dshow-fps`. `0` = camera default |
| `Resolution` | Integer[2] | `[0 0]` | `[width height]` via `--dshow-size`. `[0 0]` = camera default |
| `CropTop`/`CropBottom`/`CropLeft`/`CropRight` | Integer | `0` | Pixels cropped from each edge |
| `MinimalView` | Boolean | `true` | Open VLC in minimal view (`--qt-minimal-view`): video and playback controls, no menu bar, playlist, or status bar. `PersistWithPhase` |
| `AlwaysOnTop` | Boolean | `false` | Keep the VLC window above other windows (`--video-on-top`). `PersistWithPhase` |
| `RecordAudio` | Boolean | `true` | Record an audio track with the video — **recording only**; the preview never opens the microphone or plays it. `PersistWithPhase` |
| `AudioDevice` | String | `''` | DirectShow audio device name, e.g. `'Microphone (Logi C270 HD WebCam)'`. Empty = VLC's default audio device |

An unknown `CaptionPosition`, `CaptionColor`, or `Transform` is refused with a log message and the previous value kept, rather than forwarded to VLC as a malformed option — a caption in the wrong corner is a far better outcome than a run with no video. `CaptionSize` clamps instead, being a number with a range.

### Constants

| Constant | Holds |
|---|---|
| `CAPTION_POSITIONS` | Struct mapping `center`, `west`, `east`, `north`, `northwest`, `northeast`, `south`, `southwest`, `southeast` to VLC's `--marq-position` bitfield (centre 0, left 1, right 2, top 4, bottom 8). Cardinal names because the operator picks a corner, not a number |
| `CAPTION_COLORS` | Struct mapping `white`, `yellow`, `green`, `cyan`, `magenta`, `red`, `black` to VLC's packed RGB integer (`--marq-color`) |
| `TRANSFORMS` | `{'none','90','180','270','hflip','vflip','transpose','antitranspose'}`, passed straight to VLC's `transform{type=...}`. One filter takes one type, so rotating *and* flipping is not offered — the eight values are every orientation VLC can produce |
| `LEGACY_DEFAULT_DEVICE` | `"Integrated Camera"` — the `DeviceName` default before it became `''`. It names one laptop's built-in camera, so a protocol or preference still carrying it is treated as unset unless a camera by that name is actually present |

## Choosing the camera

VLC fails with "The device you selected cannot be used" for a name that matches no camera, so a default that names nobody's device is no default at all. At launch, `resolveDeviceName_` replaces an **unset** `DeviceName` — empty, or `LEGACY_DEFAULT_DEVICE` with no such camera — with the first device `listDevices` reports, through the static `chooseDevice(configured, devices)`, and logs the choice. Enumeration is a PowerShell call (~1 s), so it runs only when the name is unset and the choice is kept for later relaunches (`StartRecord` among them); with no cameras found it is retried at the next launch, in case one was plugged in. **A name the operator chose is never replaced**: silently recording a different camera is worse than a launch that fails and says why. Setting `DeviceName` clears the resolved flag.

## Audio

`RecordAudio` (default on) adds an audio track to the **recording** only. A preview has no use for the microphone, and playing it through the rig's speakers would feed back into the recording and be audible to the animal — so the display branch of the `--sout` chain is `display{noaudio}`, and display-only launches keep `--no-audio` and `--dshow-adev=none`. When recording with audio, `--dshow-adev="<AudioDevice>"` is stated even when empty (VLC's default device), so a device saved in the user's own `vlcrc` cannot leak in, and the track is encoded `acodec=mpga,ab=128,samplerate=48000` — MPEG audio because both supported containers carry it (AAC in AVI is not reliable), and the rate pinned because the mp2 encoder refuses some rates a webcam microphone reports. `--no-audio` is omitted only then, since it would deselect the track from the `--sout` chain too.

`listAudioDevices()` enumerates capture endpoints through PowerShell (`Get-PnpDevice -Class AudioEndpoint`, instance IDs `{0.0.1.*}`), passing the names back base64-encoded UTF-8 — console output goes through the OEM code page, which turns `Intel(R)`'s registered sign into a plain `r`, and a name that no longer matches is a recording with no audio.

## Captions and orientation

The caption and the display banner are both VLC marquees, built by one shared `marqOpts_` (text, corner, colour, size, `marq-timeout=0` so the overlay stays up for the life of the window). What differs is how each reaches the frame:

| Overlay | Where it is drawn | Route |
|---|---|---|
| Caption, recording | Into the file | `sfilter=marq,soverlay` inside the `#transcode{...}` chain; `captionOpts_` supplies the `--marq-*` text and appearance |
| Caption, preview | Display-only window | `--sub-source=marq` plus the same options (`displayCaptionOpts_`) — a preview has no transcode chain to hang an `sfilter` on |
| `DisplayBanner` | Display-only window | `--sub-source=marq`, top centre, yellow, 24 px (`displayBannerOpts_`) |

`--sub-source=marq` attaches the marquee to the display vout, which the `--sout` branch never passes through, so a recording made with it comes out clean. That is what keeps `DisplayBanner` out of recordings: it is only ever added on the display-only branch, so no code path can burn it in.

A window has **one** marquee sub-source, so the banner and the caption cannot both be drawn on a preview. **`DisplayBanner` wins when set** — its job is to warn that a stream is *not* being recorded, and a caption must never displace it. The banner is empty in the setup dialog's "Preview in VLC", which is where a caption preview is wanted.

What is burned in is `resolvedCaption_`: nothing when `EnableCaption` is false; else `CaptionText` when the session set one; else `CaptionTemplate` expanded against what the recorder knows on its own (the clock), so a recorder driven directly still captions its recordings. `epsych.RunExpt` fills `CaptionText` at every recording start, since only a session knows its subjects.

`Transform` joins the crop in one chain built by `videoFilterSpec_` — **crop first, then rotate/flip**, so the crop values keep meaning what the operator sees in the un-rotated preview. The chain is returned unquoted, and each branch embeds it its own way:

| Where | Form |
|---|---|
| Display (`--video-filter=`) | `a:b`, as-is |
| Recording (`vfilter=` inside `--sout`) | `'a:b'`, single-quoted |

Unquoted inside `--sout`, VLC's config-chain parser splits the value at the `:` and keeps only the first filter: with a crop and a rotation configured, the rotation simply never happens, with no error and no log line.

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
- **`DeviceName` defaults to `''`, meaning "the first camera found"**, not to a device name. The old default, `'Integrated Camera'`, named one laptop's camera and made VLC fail on every other rig; it is still recognized (`LEGACY_DEFAULT_DEVICE`) so old protocols resolve too.
- **`RecordAudio` defaults to `true`, but audio never reaches the speakers.** The recording gets a track; the preview stays silent, because a monitored microphone on a rig feeds back and is audible to the animal.
- **Crop values are rounded up to an even number**, because x264 requires it.
- **`Resolution = [0 0]` and `FrameRate = 0` both mean "camera default"** — a sentinel rather than a separate flag, so a protocol that never set them behaves as an unconfigured camera does.
- **The two window options are stated on *every* launch, in the positive or `--no-` form** — never only when enabled. VLC persists them in the user's own `vlcrc`, so an operator who once pressed `Ctrl+H` (minimal view) or set always-on-top in their personal VLC would otherwise carry that setting silently into every session on the rig.
- **Both are declared `PersistWithPhase`, and so is `EnableCaption`.** They are settings an operator sets and leaves rather than momentary buttons, and without the flag `hw.Parameter.isTransientControl` treats any Boolean the trial dispatcher never refreshes as a button press — so a saved phase would drop them.
- **An unsupplied or unknown caption token expands to nothing**, never to literal braces. A recording captioned `{subject}` is worse than one with a gap, and a rig running without a session has no subject to name.
- **The caption is yellow by default, not red.** Red is offered, but a red overlay reads as "recording" on camera software, which is not what the caption marks.

## Methods

| Method | Role |
|---|---|
| `connect()` / `disconnect()` | Initialise and tear down the interface. `disconnect` and `delete` both stop VLC — a MATLAB error must not leave a camera process behind |
| `trigger(name)` | The five triggers above |
| `set_parameter` / `get_parameter` | Write and read the private configuration fields |
| `selectDevice()` | Prompt for a DirectShow device and return the selection |
| `selfTest(Invasive)` | **VLC executable** — `fail` when `vlc.exe` cannot be found or the configured path is not a file. **Capture device** — `warn` when `DeviceName` is blank (the first camera found will be used at launch). **Device enumeration** (invasive only) — `fail` when no DirectShow device exists or the configured one is not among those found; `warn`, naming the camera, when no device is selected and `chooseDevice` would pick the first one |
| `setupGUI(varargin)` | Opens `gui.VlcRecorderSetup` — a live preview with an interactive crop ROI, for configuring `DeviceName`, `FrameRate`, `Resolution`, the four `Crop*` parameters, an Orientation dropdown for `Transform`, the caption section, the audio controls (`RecordAudio`, `AudioDevice`), and the two VLC-window checkboxes |
| `expandCaption(template, tokens)` | Static. Fills `{subject}` `{subjects}` `{box}` `{file}` from the `tokens` struct (`Subject`, `Subjects`, `Box`, `File`) and `{date}` `{time}` `{datetime}` from `tokens.When`, else the clock. Anything else in braces is removed, and the result is whitespace-trimmed |
| `sampleCaption(template)` | Static. `expandCaption` with visible stand-ins (`SUBJECT`, box `1`, file `preview`), so a caption can be judged in "Preview in VLC" with no session open — a preview that expanded to a bare date would misrepresent both its length and its position |
| `findVlcExe()` | Static. Locates `vlc.exe` from the registry, the standard install folders, then `where vlc.exe` |
| `chooseDevice(configured, devices)` | Static. The camera to use: a configured name is kept as-is, present or not; an empty one, or `LEGACY_DEFAULT_DEVICE` when no camera by that name exists, becomes the first device. With no devices the configured name is returned unchanged |
| `listDevices()` | Static. Enumerates video capture devices through PowerShell `Get-PnpDevice -Class Camera` |
| `listAudioDevices()` | Static. Enumerates microphones (audio capture endpoints) for `AudioDevice`; empty when none are found |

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

Caption the recording and turn the frame upside down:

```matlab
I.set_parameter('EnableCaption',   true);
I.set_parameter('CaptionTemplate', '{subject}  box {box}  {datetime}');
I.set_parameter('CaptionText',     hw.VlcRecorder.expandCaption( ...
    '{subject}  box {box}  {datetime}', struct('Subject',"SUBJ01",'Box',2)));
I.set_parameter('Transform',       '180');
I.trigger('Play');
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
- [[gui.VlcRecorderSetup Class Reference|gui.VlcRecorderSetup-Class-Reference]] — the setup dialog `setupGUI` opens
- [[epsych.RunExpt Class Reference|epsych.RunExpt-Class-Reference]] — owns the session's recorder and resolves its caption
- [[Video-and-Peripherals]] — setting a rig's camera and reward pump up
- [[Data-and-Save-Functions]] — how a recording is named alongside the session `.mat`
- [[RunExpt-SelfTest]] — where the `selfTest` results surface
- Repo doc: [hw_VlcRecorder.md](https://github.com/dstolz/epsych2/blob/master/documentation/hw/hw_VlcRecorder.md)
