# <img src="images/icons/behavior-gui.svg" width="26" height="26" alt=""> `gui.VlcRecorderSetup` Class Reference

The camera setup window for an `hw.VlcRecorder` — device, framing, crop, orientation, the caption burned into recordings, the audio track, and the VLC window options: [obj/+gui/@VlcRecorderSetup/VlcRecorderSetup.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bgui/%40VlcRecorderSetup/VlcRecorderSetup.m).

This page is the class card. For setting a rig's camera up, read [[Video-and-Peripherals]]; for the long-form reference, the repo docs linked at the bottom.

## Table of contents

- [Class diagram](#class-diagram)
- [The controls](#the-controls)
- [Properties](#properties)
- [Options](#options)
- [Methods](#methods)
- [Preview in VLC](#preview-in-vlc)
- [Defaults that are decisions](#defaults-that-are-decisions)
- [Usage](#usage)
- [See also](#see-also)

## Class diagram

```mermaid
classDiagram
    direction LR

    class VlcRecorderSetup {
        +Recorder
        +Parent
        #PreviewAxes
        #PreviewImage
        #CropROI
        #DeviceDropDown
        #ResolutionDropDown
        #FrameRateSpinner
        #CropTopField
        #CropBottomField
        #CropLeftField
        #CropRightField
        #TransformDropDown
        #CaptionCheckBox
        #CaptionTemplateField
        #CaptionPositionDropDown
        #CaptionColorDropDown
        #CaptionSizeSpinner
        #RecordAudioCheckBox
        #AudioDeviceDropDown
        #MinimalViewCheckBox
        #AlwaysOnTopCheckBox
        #VlcPreviewButton
        #Camera
        #Dirty
        +roiToCrops(pos, imgSize)$
        +cropsToRoi(crops, imgSize, minRoiPx)$
    }

    class VlcRecorder {
        +TRANSFORMS
        +CAPTION_POSITIONS
        +CAPTION_COLORS
        +get_parameter(name)
        +set_parameter(name, value)
        +trigger(name)
        +setupGUI()
        +listDevices()$
        +listAudioDevices()$
        +chooseDevice(configured, devices)$
        +sampleCaption(template)$
    }

    VlcRecorderSetup --> VlcRecorder : Recorder, written through set_parameter on Apply
    VlcRecorder ..> VlcRecorderSetup : setupGUI opens one

    note for VlcRecorderSetup "Handle class. The crop ROI (an images.roi.Rectangle) and the four numeric fields stay in sync both ways — dragging updates the fields, typing moves the rectangle."
```

`VlcRecorderSetup` is in the `gui` package, `VlcRecorder` in `hw`; the diagram drops the prefixes. `$` marks a static method, `#` a protected member.

## The controls

A MATLAB `webcam` preview fills the left of the window, with an interactive crop rectangle over it; the control column on the right is, top to bottom:

| Section | Controls | Recorder parameter |
|---|---|---|
| **Device** | Editable dropdown, **Refresh** | `DeviceName` |
| **Resolution** | `(camera default)` plus the sizes the camera reports | `Resolution` |
| **Frame rate (fps)** | Spinner, 0–240 | `FrameRate` |
| **Crop (pixels from edge)** | Top, Bottom, Left, Right, **Reset Crop** | `CropTop`, `CropBottom`, `CropLeft`, `CropRight` |
| **Orientation** | One of `hw.VlcRecorder.TRANSFORMS`: `none`, `90`, `180`, `270`, `hflip`, `vflip`, `transpose`, `antitranspose` | `Transform` |
| **Caption in recording** | *Burn caption into recording*, the template field, **Corner**, **Colour**, **Size** (6–200 px) | `EnableCaption`, `CaptionTemplate`, `CaptionPosition`, `CaptionColor`, `CaptionSize` |
| **Audio** | *Record audio with video*, an editable microphone dropdown | `RecordAudio`, `AudioDevice` |
| **VLC window** | *Minimal interface (no menus)*, *Always on top* | `MinimalView`, `AlwaysOnTop` |
| | **Preview in VLC**, **Apply**, **OK** | |

A status line runs across the bottom.

**Orientation** is one transform at a time: one VLC `transform` filter takes one type, and those eight values cover every orientation it can produce. It is applied after the crop, to the recording and the preview alike, so the crop values keep meaning what the operator sees in the un-rotated MATLAB preview.

**The caption** is burned into the **recording**; the live view keeps its own `NOT RECORDING` banner regardless. The template's `{subject}` `{subjects}` `{box}` `{date}` `{time}` `{datetime}` `{file}` tokens are filled in when recording starts, `{subject}` being the subject the recording file is named after. Unticking the checkbox greys the template, corner, colour, and size controls but **keeps their values**, so unticking and re-ticking never loses the operator's template. Token expansion, the corner bitfield, and the colour values belong to `hw.VlcRecorder` — see its page.

**Audio** is a recording-only track: *Record audio with video* (checked by default) gives the recording a microphone track, and the VLC preview never opens the microphone or plays it. The device dropdown lists `hw.VlcRecorder.listAudioDevices()` — the Windows capture endpoints, whose names are what VLC's `--dshow-adev` matches — and the device row's **Refresh** refreshes it too. `(default audio device)` commits `''`, VLC's default microphone, which on a laptop is usually the built-in one rather than the webcam's; pick the webcam's own (`Microphone (Logi C270 HD WebCam)`) to record it. A saved device that is not plugged in stays selectable rather than being dropped, and the dropdown greys out — keeping its value — while audio is off.

## Properties

| Property | Attributes | Role |
|---|---|---|
| `Recorder` | `SetAccess = private` | The `hw.VlcRecorder` being configured |
| `Parent` | `SetAccess = private` | The container — user-supplied, or the figure this object owns |

The controls, the `webcam` object (`Camera`), the preview timer, the current preview size, and the unapplied-edit flag (`Dirty`) are `Access = protected`.

## Options

| Name–value | Default | Role |
|---|---|---|
| `Parent` | `[]` | Embed in a container; otherwise a new `uifigure` titled *VLC Recorder Setup* is created and owned, at its remembered position (preference group `VlcRecorderSetup`, key `Position`) |
| `WindowStyle` | `"normal"` | `"normal"`, `"alwaysontop"`, `"modal"` — only when `Parent` is empty |
| `EnablePreview` | `true` | `false` skips opening the webcam entirely, for headless use or a camera known to be busy. Every field stays numerically editable |
| `PersistPrefs` | `true` | Mirror the applied values into the `ep_RunExpt_Video` preference group, so a later `RunExpt` session picks them up |

## Methods

The public surface is the constructor and two statics; everything else is driven from the window.

| Method | Role |
|---|---|
| `g = gui.VlcRecorderSetup(Recorder, Name=Value)` | Stop the recorder (`trigger('Stop')`) — VLC holds the DirectShow camera exclusively — then build the window, seed every control from `Recorder.get_parameter`, and start the preview |
| `crops = roiToCrops(pos, imgSize)` | Static. A crop-rectangle `[x y w h]` in image data coordinates to `[CropTop CropBottom CropLeft CropRight]`, each ≥ 0 |
| `[pos, crops] = cropsToRoi(crops, imgSize, minRoiPx)` | Static. The inverse. A crop leaving less than `minRoiPx` (default 16) pixels is shrunk proportionally, and the corrected crops come back as the second output |
| `delete()` | Release the webcam and timer, then the UI; remember the window position when the figure is owned |

The ROI's data range is `[0.5, W+0.5] × [0.5, H+0.5]` (pixel centres at integers). No even-rounding happens here: `hw.VlcRecorder` rounds crops up to even for x264 itself, and logs when it does.

## Preview in VLC

**Preview in VLC** applies the staged values first, then releases the MATLAB webcam and launches VLC, because VLC holds the camera exclusively. While it runs, the device, resolution, frame rate, crop, audio, and VLC-window controls are disabled and the button reads *Back to Setup*, which stops VLC and restarts the MATLAB preview. **No recording is ever started from this window** — `RecordingFile` is left untouched.

When the caption is enabled, the preview **draws it** in the configured corner, colour, and size, so it can be judged against a real frame. There is no session to name a subject, so `hw.VlcRecorder.sampleCaption` fills `{subject}`/`{subjects}` with `SUBJECT` and `{box}` with `1` — a caption that expanded to a bare date would misrepresent both its length and its position. The sample is staged into `CaptionText` for the preview and cleared on leaving it, or if VLC fails to launch.

## Defaults that are decisions

- **Nothing is committed until Apply or OK.** Every control edit marks the window dirty and says so on the status line; closing discards unapplied edits.
- **An explicit resolution is always what Apply commits** — even if the MATLAB preview could not switch to it, because the driver rejected it or the preview camera differs from the recording device. VLC's `--dshow-size` asks the driver to negotiate the nearest supported size.
- **"(camera default)" commits the *actual previewed frame size*** when the preview is running, pinning the crop values to a known frame; with the preview disabled it commits `[0 0]` — let the camera decide.
- **Every applied value is mirrored to `ep_RunExpt_Video`** (with `PersistPrefs`), orientation, caption and audio settings included, **except `CaptionText`**: it is resolved per run from the template, so a remembered one would caption a recording with the previous session's subject.
- **A recorder value the dropdowns do not offer** — an orientation, corner, or colour named by an older preference — leaves the dropdown on its current item rather than throwing on assignment. A switch or size an older recorder does not know reads as `NaN` and falls back to the control's default.
- **The device list is the union** of PnP friendly names (what VLC's `--dshow-vdev` matches) and `webcamlist` (what the MATLAB preview can open), keeping the current selection across a refresh.
- **An unset camera opens on the first one found.** A recorder with no `DeviceName` — or still carrying the old `Integrated Camera` default when no camera by that name exists — opens the dropdown on the camera `hw.VlcRecorder.chooseDevice` would launch with, and **Apply** commits it, rather than opening on a name that matches no device: VLC fails to open `dshow://` for any camera not present on the machine.
- **Without the USB Webcams support package the window still opens**, in a numeric-only mode seeded from `Recorder.get_parameter`, with a status message explaining that preview is disabled. The package is added to the path when it is installed but missing from it.
- **The control column is scrollable.** Its fixed rows are taller than a window position saved by an older layout, so without scrolling Apply and OK would be clipped off the bottom.
- **The preview samples at a fixed ~10 Hz** — a setup aid, not a low-latency viewfinder.

## Usage

```matlab
rec = hw.VlcRecorder();
g   = rec.setupGUI();                              % or gui.VlcRecorderSetup(rec)
g   = gui.VlcRecorderSetup(rec, EnablePreview=false);
```

From the session window: **Utilities → Video → Webcam Recorder Setup...** (`Ctrl+W`).

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[hw.VlcRecorder Class Reference|hw.VlcRecorder-Class-Reference]] — the backend it configures, including the caption tokens and the VLC filter chain
- [[gui.VideoConverterSetup Class Reference|gui.VideoConverterSetup-Class-Reference]] — converting the recordings afterwards
- [[Video-and-Peripherals]]
- Repo docs: [VlcRecorderSetup.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/VlcRecorderSetup.md), [hw_VlcRecorder.md](https://github.com/dstolz/epsych2/blob/master/documentation/hw/hw_VlcRecorder.md)
