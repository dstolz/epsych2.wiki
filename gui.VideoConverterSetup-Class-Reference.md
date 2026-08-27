# <img src="images/icons/behavior-gui.svg" width="26" height="26" alt=""> `gui.VideoConverterSetup` Class Reference

The window over `util.VideoConverter` — pick a folder and a pattern, preview the matches, then scan and convert: [obj/+gui/@VideoConverterSetup/VideoConverterSetup.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bgui/%40VideoConverterSetup/VideoConverterSetup.m).

This page is the class card. For converting recordings in practice, read [[Video-and-Peripherals]].

## Class diagram

```mermaid
classDiagram
    direction LR

    class VideoConverterSetup {
        +Converter
        +Parent
        +VideoConverterSetup(Converter, options)
    }

    class VideoConverter {
        +FfmpegExe
        +MaxParallel
        +Progress
        +scan()
        +convert()
        +cancel()
    }

    VideoConverterSetup --> VideoConverter : configures and drives, does NOT own

    note for VideoConverterSetup "Handle class. Progress — including true per-file percent — is driven by the Progress EVENT. The GUI never polls."
```

`VideoConverterSetup` is in the `gui` package, `VideoConverter` in `util`.

## Options

| Name–value | Default | Role |
|---|---|---|
| `Parent` | `[]` | Embed in an existing container; otherwise a new `uifigure` is owned |
| `WindowStyle` | `"normal"` | `"normal"`, `"alwaysontop"`, `"modal"` — only when `Parent` is empty |
| `PersistPrefs` | `true` | Remember the window position and the settings between sessions, in the `ep_VideoConverter` preference group |

## Defaults that are decisions

- **The GUI never polls.** Progress, including true per-file percent, arrives on the converter's `Progress` event — which is what makes an accurate progress bar affordable while several `ffmpeg` processes run at once.
- **It configures and drives the converter you pass in, but does not own its lifetime.** Closing the GUI never cancels or deletes it, so a long conversion survives closing the window.
- **A remembered setting is applied only where the caller left the property at its class default**, so `util.VideoConverter(MaxParallel=4)` still gets 4. An explicit argument always beats a saved preference — the same rule `gui.components.SyringePump` follows with its no-default options.
- **It opens on the session's Video Recording Path** — the membership's, else this machine's — with the file pattern set to the `.ts` files the recorder writes. Both are editable, as is every encoding option.
- **It stays available while a session is running**, because it only reads and writes files. An encode does compete with the session for CPU.

## Usage

```matlab
g = gui.VideoConverterSetup(Converter);
g = gui.VideoConverterSetup(Converter, WindowStyle="alwaysontop", PersistPrefs=false);
```

From the session window: **Utilities → Video → Batch Video Converter...**.

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[gui.VlcRecorderSetup Class Reference|gui.VlcRecorderSetup-Class-Reference]] — where the recordings come from
- [[hw.VlcRecorder Class Reference|hw.VlcRecorder-Class-Reference]]
- [[Video-and-Peripherals]]
