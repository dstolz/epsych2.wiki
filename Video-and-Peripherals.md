# Video and Peripherals

This page covers webcam recording during sessions with `hw.VlcRecorder`, batch video conversion with `util.VideoConverter`, syringe-pump control with `peripherals.PumpCom`, and the motorized commutator via `peripherals.NanoMotorControl`. It is written for experimenters setting up a rig.

## Webcam recording with hw.VlcRecorder

`hw.VlcRecorder` is an `hw.Interface` implementation that previews and records a DirectShow webcam through VLC. It launches VLC as a command-line capture process; MATLAB stays responsive while VLC does the work.

**Requirements**: VLC must be installed, and the recorder's `VlcExePath` parameter must point to `vlc.exe`. VLC holds the camera exclusively while running — nothing else (including MATLAB's own `webcam` preview) can open it at the same time.

### From the session GUI

[[epsych.RunExpt|Running-a-Session]] integrates the recorder directly:

- **Utilities > Webcam Recorder Setup...** (`Ctrl+W`) — opens the setup GUI (below) to pick the camera and framing.
- **Utilities > Live Webcam View (No Recording)**, or the toolbar's **Live View** toggle (the eye) — a display-only preview; the `DisplayBanner` overlay marks the stream as not being recorded, and the status bar shows a matching amber **LIVE VIEW - NOT RECORDING** banner. Both are disabled while a session is RUNNING, because opening or closing the view restarts VLC and would stall the trial loop.
- **Record video** — a toolbar toggle (the red dot). While it is pressed, clicking **Run** also records webcam video via VLC for the duration of the session (never during Preview). The setting persists across sessions, and the save location comes from **Customize > Customize... > Video Recording Path**.

### Programmatic use

```matlab
rec = hw.VlcRecorder();
rec.connect();
rec.set_parameter('DeviceName', 'Integrated Camera');
rec.set_parameter('RecordingFile', 'C:\data\session.ts');
rec.trigger('Play');
% ... run ...
rec.trigger('Stop');
rec.disconnect();
```

Key parameters (all via `set_parameter` / `get_parameter`):

| Parameter | Purpose |
|---|---|
| `DeviceName` | DirectShow camera device name |
| `VlcExePath` | Full path to `vlc.exe` |
| `RecordingFile` | Output path; empty means preview-only |
| `FrameRate` | Capture fps (default 30; `0` = camera default, which can be as low as 5 fps) |
| `Resolution` | `[width height]`; default `[0 0]` (camera default) |
| `CropTop/Bottom/Left/Right` | Pixels cropped from each edge (rounded up to even — x264 requires even dimensions) |
| `DisplayBanner` | Text overlay + window title, preview-only mode only (never burned into a recording) |

Triggers: `Play`, `Stop`, `Pause` (no-op), `StartRecord`, `StopRecord`.

`rec.selectDevice()` enumerates cameras and lets you pick from a list dialog.

### Container format caveat

**VLC's mp4 muxer is broken for dshow capture.** Record to `.avi` or `.ts` instead; `.ts` is the most robust when a capture may be interrupted mid-file. Use absolute output paths to existing directories. Convert to mp4 afterwards with the video converter below.

### The setup GUI (gui.VlcRecorderSetup)

```matlab
rec = hw.VlcRecorder();
g = rec.setupGUI();     % or gui.VlcRecorderSetup(rec)
```

![gui.VlcRecorderSetup](images/VlcRecorderSetup.png)

*The setup window. Normally the left pane carries a live webcam feed with a draggable crop rectangle; this capture was taken with `EnablePreview=false`, so it reads "Preview disabled" — the same fallback you get without the USB Webcams support package. The numeric controls work either way.*

The setup GUI shows a live MATLAB webcam preview with an interactive crop rectangle, kept in sync with four numeric crop fields, plus device, resolution, and frame-rate controls. Things to know:

- **Nothing is committed until you click Apply or OK.** Closing the window discards unapplied edits (a status message warns when edits are pending).
- **Preview in VLC** applies your values, releases the MATLAB webcam, and launches VLC so you see exactly the cropped/resized frame that would be recorded. **Back to Setup** returns to the MATLAB preview. No recording is ever started from this GUI.
- Applied values are also mirrored to MATLAB preferences (group `ep_RunExpt_Video`) so a later RunExpt webcam session picks them up.
- The live preview needs the MATLAB USB Webcams support package and the Image Processing Toolbox; without them the GUI still opens in numeric-only mode.

Full reference: [hw_VlcRecorder.md](https://github.com/dstolz/epsych2/blob/master/documentation/hw/hw_VlcRecorder.md) and [VlcRecorderSetup.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/VlcRecorderSetup.md).

## Batch video conversion (util.VideoConverter)

`util.VideoConverter` batch-converts video with ffmpeg: recursively scan a folder with a regular expression, then convert every match with true per-file progress, optional parallelism (`MaxParallel` concurrent ffmpeg processes — no Parallel Computing Toolbox needed), and instant cancellation. Its main job is turning `hw.VlcRecorder` captures (`.avi`/`.ts`) into shareable mp4 files, but it is a general-purpose transcoder.

**Requirement**: `ffmpeg.exe`, found via the `FfmpegExe` property, the FFmpeg Toolbox preference, a standard install path, or the system `PATH`.

```matlab
c = util.VideoConverter(RootFolder="D:\data", MaxParallel=2);
c.scan();           % populates c.Results; check the plan before converting
c.convert();        % asynchronous -- returns immediately
c.waitUntilDone();
disp(c.Results(:,{'SourceFile','OutputFile','Status'}))
```

Or use the GUI:

```matlab
c = util.VideoConverter();
g = c.setupGUI();       % opens gui.VideoConverterSetup
```

The GUI shows a file table (Source / Output / Duration / Size / Status / %) with Source, Encoding (five presets plus Custom), Output, and Run panels, plus Scan / Convert / Cancel buttons.

Safety points worth knowing:

- Every job encodes to a temporary sidecar file and is renamed onto the final path only after ffmpeg exits cleanly — a killed or crashed job never leaves a truncated file at the final path, and converting in place is safe.
- `DeleteSource` only fires after a successful rename, and only when `VerifyBeforeDelete` (default on) confirms the output's duration is plausible.
- `DryRun=true` shows the exact ffmpeg command lines in `c.Results.Args` without touching disk.
- When a job fails, `c.Results.Args` for that row is the first thing to check.

Full reference: [VideoConverter.md](https://github.com/dstolz/epsych2/blob/master/documentation/util/VideoConverter.md).

## Syringe pump (peripherals.PumpCom)

`peripherals.PumpCom` controls a syringe pump for reward delivery over a serial port. It configures the pump for infusion mode and keeps pump settings synchronized with MATLAB properties — changing a property forwards the new value to the device automatically.

```matlab
pump = peripherals.PumpCom(RUNTIME, "COM4", 19200);
pump.SyringeDiameter = 21.69;   % syringe inner diameter, mm
pump.PumpRate = 0.50;
pump.create_gui();              % dispensed-volume monitor + rate control
```

Key properties: `PumpRate`, `PumpUnits` (e.g. `"MM"` for mL/min), `PumpOperationalTrigger` (e.g. `"LE"`), `SyringeDiameter`, and the read-back properties `VolumeDispensed` and `PumpFirmwareVersion`. The constructor takes the `RUNTIME` object so the serial connection closes automatically when the session leaves online mode.

Full reference: [peripherals_PumpCom.md](https://github.com/dstolz/epsych2/blob/master/documentation/peripherals/peripherals_PumpCom.md).

## Motorized commutator (peripherals.NanoMotorControl)

`peripherals.NanoMotorControl` drives an Arduino Nano DM320T stepper controller — typically a motorized commutator for tethered recordings — over serial. `peripherals.NanoMotorControlGUI` wraps it in a compact panel for jogging, speed control, and position moves. In the session GUI, **Utilities > Commutator GUI** (`Ctrl+G`) launches `peripherals.NanoMotorControlGUI` directly.

```matlab
motor = peripherals.NanoMotorControl(Port="COM6", AutoDetect=true);
motor.connect();
motor.mode("USB");
motor.enable(true);
motor.moveDeg(90, 120);            % output-shaft degrees (uses gear ratio)
positionDeg = motor.positionDeg();
motor.stop();
motor.disconnect();

gui = peripherals.NanoMotorControlGUI(Port="COM6");
```

![peripherals.NanoMotorControlGUI](images/NanoMotorControlGUI.png)

*The commutator panel with no controller found on any serial port — the lamp reads "Disconnected" and the jog controls do nothing until one is. **CCW**/**CW** are click-to-toggle jogs; **Move** sends an absolute command in the units chosen beside it.*

Note that continuous commands operate in motor direction and motor RPM, while `moveDeg` / `positionDeg` work in output-shaft degrees derived from the configured gear ratio. `AutoDetect=true` scans available ports when the preferred port is unavailable.

Full reference: [peripherals_NanoMotorControl.md](https://github.com/dstolz/epsych2/blob/master/documentation/peripherals/peripherals_NanoMotorControl.md).

## See also

- [[Running-a-Session]] — where the webcam and commutator controls live in the session GUI
- [[Hardware-Abstraction-Layer]] — the `hw.Interface` API `hw.VlcRecorder` implements
- [[Troubleshooting]] — the Self-Test includes VLC/camera checks for the recorder
