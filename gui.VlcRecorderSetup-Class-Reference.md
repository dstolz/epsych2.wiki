# <img src="images/icons/behavior-gui.svg" width="26" height="26" alt=""> `gui.VlcRecorderSetup` Class Reference

The camera setup window for an `hw.VlcRecorder` — device, framing, crop, and the VLC window options: [obj/+gui/@VlcRecorderSetup/VlcRecorderSetup.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bgui/%40VlcRecorderSetup/VlcRecorderSetup.m).

This page is the class card. For setting a rig's camera up, read [[Video-and-Peripherals]]; for the long-form reference, the repo doc linked at the bottom.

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
    }

    class VlcRecorder {
        +DeviceName
        +FrameRate
        +Resolution
        +CropTop
        +MinimalView
        +AlwaysOnTop
        +setupGUI()
    }

    VlcRecorderSetup --> VlcRecorder : Recorder, configured on Apply
    VlcRecorder ..> VlcRecorderSetup : setupGUI opens one

    note for VlcRecorderSetup "Handle class. The crop ROI (an images.roi.Rectangle) and the four numeric fields stay in sync both ways — dragging updates the fields, typing moves the rectangle."
```

`VlcRecorderSetup` is in the `gui` package, `VlcRecorder` in `hw`.

## Properties

| Property | Attributes | Role |
|---|---|---|
| `Recorder` | `SetAccess = private` | The `hw.VlcRecorder` being configured |
| `Parent` | `SetAccess = private` | The container — user-supplied, or the figure this object owns |

The controls (`PreviewAxes`, `CropROI`, `DeviceDropDown`, `ResolutionDropDown`, `FrameRateSpinner`, the four crop fields, …) are `Access = protected`.

## Options

| Name–value | Default | Role |
|---|---|---|
| `Parent` | `[]` | Embed in a container; otherwise a new `uifigure` is created and owned |
| `WindowStyle` | `"normal"` | `"normal"`, `"alwaysontop"`, `"modal"` — only when `Parent` is empty |
| `EnablePreview` | `true` | `false` skips opening the webcam entirely, for headless use or a camera known to be busy. Crop fields stay numerically editable |
| `PersistPrefs` | `true` | Mirror the applied values into the `ep_RunExpt_Video` preference group, so a later `RunExpt` session picks them up |

## Defaults that are decisions

- **Nothing is committed until Apply or OK.** Closing discards unapplied edits, with a status message when they are pending.
- **An explicit resolution is always what Apply commits** — even if the MATLAB preview could not switch to it, because the driver rejected it or the preview camera differs from the recording device. VLC's `--dshow-size` asks the driver to negotiate the nearest supported size.
- **"(camera default)" commits the *actual previewed frame size*** when the preview is running, pinning the crop values to a known frame; with the preview disabled it commits `[0 0]` — let the camera decide.
- **Preview in VLC applies first, then releases the MATLAB webcam**, because VLC holds the camera exclusively. It disables the device, resolution, crop, and VLC-window controls and relabels the button *Back to Setup*. **No recording is ever started from this GUI** — `RecordingFile` is left untouched.
- **Without the USB Webcams support package the GUI still opens**, in a numeric-only mode seeded from `Recorder.get_parameter`, with a status message explaining that preview is disabled.
- **The control column is scrollable.** Its fixed rows are taller than a window position saved before the VLC-window section existed, so without scrolling Apply and OK would be clipped off the bottom for anyone with an older saved position.
- **The preview samples at a fixed ~10 Hz** — a setup aid, not a low-latency viewfinder.

## Usage

```matlab
rec = hw.VlcRecorder();
g   = rec.setupGUI();                              % or gui.VlcRecorderSetup(rec)
g   = gui.VlcRecorderSetup(rec, EnablePreview=false);
```

From the session window: **Utilities → Webcam Recorder Setup...** (`Ctrl+W`).

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[hw.VlcRecorder Class Reference|hw.VlcRecorder-Class-Reference]] — the backend it configures
- [[gui.VideoConverterSetup Class Reference|gui.VideoConverterSetup-Class-Reference]] — converting the recordings afterwards
- [[Video-and-Peripherals]]
- Repo doc: [VlcRecorderSetup.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/VlcRecorderSetup.md)
