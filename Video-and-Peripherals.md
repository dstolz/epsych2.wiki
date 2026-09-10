# Video and Peripherals

This page covers webcam recording during sessions with `hw.VlcRecorder`, batch video conversion with `util.VideoConverter`, reward delivery from a syringe pump with `hw.NE1000` and its operator panel `gui.components.SyringePump`, and the motorized commutator via `peripherals.NanoMotorControl` and its panel `gui.components.NanoMotor`. It is written for experimenters setting up a rig.

## Table of contents

- [Webcam recording with hw.VlcRecorder](#webcam-recording-with-hwvlcrecorder)
  - [From the session GUI](#from-the-session-gui)
  - [Programmatic use](#programmatic-use)
  - [Captioning and orienting the recording](#captioning-and-orienting-the-recording)
  - [Container format caveat](#container-format-caveat)
  - [The setup GUI (gui.VlcRecorderSetup)](#the-setup-gui-guivlcrecordersetup)
- [Batch video conversion (util.VideoConverter)](#batch-video-conversion-utilvideoconverter)
- [Syringe pump (hw.NE1000)](#syringe-pump-hwne1000)
  - [When the pump will not connect at Run](#when-the-pump-will-not-connect-at-run)
  - [The operator panel (gui.components.SyringePump)](#the-operator-panel-guicomponentssyringepump)
  - [The older controller (peripherals.PumpCom)](#the-older-controller-peripheralspumpcom)
- [Motorized commutator (peripherals.NanoMotorControl)](#motorized-commutator-peripheralsnanomotorcontrol)
  - [Which way is CW?](#which-way-is-cw)
  - [Inside a behavior GUI: gui.components.NanoMotor](#inside-a-behavior-gui-guicomponentsnanomotor)
  - [Firmware](#firmware)
- [See also](#see-also)

## Webcam recording with hw.VlcRecorder

`hw.VlcRecorder` is an `hw.Interface` implementation that previews and records a DirectShow webcam through VLC. It launches VLC as a command-line capture process; MATLAB stays responsive while VLC does the work.

**Requirements**: VLC must be installed, and the recorder's `VlcExePath` parameter must point to `vlc.exe`. VLC holds the camera exclusively while running — nothing else (including MATLAB's own `webcam` preview) can open it at the same time.

### From the session GUI

[[epsych.RunExpt|Running-a-Session]] integrates the recorder directly:

- **Utilities > Video > Webcam Recorder Setup...** (`Ctrl+W`) — opens the setup GUI (below) to pick the camera and framing.
- **Utilities > Video > Live Webcam View (No Recording)**, or the toolbar's **Live View** toggle (the eye) — a display-only preview; the `DisplayBanner` overlay marks the stream as not being recorded, and the status bar shows a matching amber **LIVE VIEW - NOT RECORDING** banner. Both stay available while a session is RUNNING — but opening or closing the view restarts VLC, which stalls the trial loop for about a second (up to eight when closing), so prefer to toggle it between trials. Both refuse while a recording is in progress, since that recording's own VLC window already shows the stream.
- **Record video** — a toolbar toggle (the red dot). While it is pressed, clicking **Run** also records webcam video via VLC for the duration of the session (never during Preview). Recording is started **last**, once the behavior GUI is on screen, because launching VLC stalls MATLAB for about a second and takes the foreground — so the first moment of a run is not filmed, and the window you need to watch comes up without waiting for it. The setting persists across sessions, and the save location is the **Video Recording Path** in the project's Session Defaults (see [[Running-a-Session]]); with none set, the recording goes under the data save path.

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
| `Transform` | Rotate or flip the frame: `none` (default), `90`, `180`, `270`, `hflip`, `vflip`, `transpose`, `antitranspose`. Applied after the crop, so the crop values keep meaning what you see in the un-rotated preview |
| `EnableCaption` | Burn a caption into the **recording**. Default `false` |
| `CaptionTemplate` | The caption text, with `{tokens}` filled in when recording starts. Default `{subject}  {datetime}` |
| `CaptionPosition`, `CaptionColor`, `CaptionSize` | Corner (`southwest` by default; any compass direction or `center`), colour (`yellow` by default), and font size in pixels (6–200, default 20) |
| `DisplayBanner` | Text overlay + window title, preview-only mode only (never burned into a recording) |
| `MinimalView` | Open VLC without menu bar, playlist, or status bar (`--qt-minimal-view`). Default `true` |
| `AlwaysOnTop` | Keep the VLC window above other windows (`--video-on-top`). Default `false` |

Triggers: `Play`, `Stop`, `Pause` (no-op), `StartRecord`, `StopRecord`.

`rec.selectDevice()` enumerates cameras and lets you pick from a list dialog.

### Captioning and orienting the recording

A recording can carry its own label: with `EnableCaption` on, the text in `CaptionTemplate` is burned into every frame, so a video separated from its folder still says which animal it shows. The tokens are `{subject}`, `{subjects}`, `{box}`, `{file}`, `{date}`, `{time}`, and `{datetime}`. `{subject}` names the subject the recording *file* is named after, so the caption and the filename cannot disagree; `{subjects}` lists every subject, for a rig filming several boxes with one camera. RunExpt resolves the template when recording starts, since only a session knows its subjects. A token with nothing to fill it expands to nothing rather than surviving as literal braces — a recording captioned `{subject}` is worse than one with a gap.

`Transform` rotates or flips the frame for a camera mounted sideways or looking down through a mirror. The eight values are every orientation VLC's `transform` filter can produce; rotating *and* flipping is not offered because one filter takes one type.

An unknown position, colour, or orientation is refused with a log message and the previous value kept, rather than handed to VLC as a malformed option: a caption in the wrong corner is a far better outcome than a run with no video. Two VLC behaviors these depend on fail *silently* — a caption declared outside the transcode chain, or a filter chain left unquoted inside `--sout`, produces a recording that simply lacks it — which is why [tmp/smoke_test_vlcrecorder_caption.m](https://github.com/dstolz/epsych2/blob/master/tmp/smoke_test_vlcrecorder_caption.m) has a gated `LaunchVlc=true` step that records for real and checks the frame that comes out.

> ⚠️ **A preview window can show one marquee, not two.** `DisplayBanner` wins when it is set, because its job is to warn that a stream is *not* being recorded, and a caption must never displace that. So RunExpt's Live Webcam View keeps its `LIVE VIEW - NOT RECORDING` banner, while the setup window's **Preview in VLC** (which has no banner) shows the caption in its real corner, colour, and size.

### Container format caveat

**VLC's mp4 muxer is broken for dshow capture.** Record to `.avi` or `.ts` instead; `.ts` is the most robust when a capture may be interrupted mid-file. Use absolute output paths to existing directories. Convert to mp4 afterwards with the video converter below.

> ⚠️ **Never record straight to mp4** — record `.ts` (or `.avi`) and transcode afterwards. Use absolute paths to directories that already exist.

> ⚠️ **VLC holds the camera exclusively.** While it is running nothing else can open the device — not another VLC, not MATLAB's own `webcam` preview. That is also why the live-view and record toggles restart VLC and briefly stall the trial loop, and why they are used between trials when timing matters.

### The setup GUI (gui.VlcRecorderSetup)

```matlab
rec = hw.VlcRecorder();
g = rec.setupGUI();     % or gui.VlcRecorderSetup(rec)
```

![gui.VlcRecorderSetup](images/VlcRecorderSetup.png)

*The setup window with the recording caption switched on. Normally the left pane carries a live webcam feed with a draggable crop rectangle; this capture was taken with `EnablePreview=false`, so it reads "No preview" and "Preview disabled" — the same fallback you get without the USB Webcams support package. The controls on the right work either way.*

The setup GUI shows a live MATLAB webcam preview with an interactive crop rectangle, kept in sync with four numeric crop fields, plus device, resolution, and frame-rate controls, an **Orientation** dropdown for `Transform`, and a **Caption in recording** section: the enable checkbox, the template, and the corner, colour, and size. Those three grey out when the caption is off but keep their values, so unticking never loses a template. Things to know:

- **Nothing is committed until you click Apply or OK.** Closing the window discards unapplied edits (a status message warns when edits are pending).
- **Preview in VLC** applies your values, releases the MATLAB webcam, and launches VLC so you see exactly the cropped, resized, and rotated frame that would be recorded — with the caption drawn in its configured corner, colour, and size. With no session open there is no subject to name, so `{subject}` and `{box}` are filled with visible stand-ins (`SUBJECT`, `1`) rather than left blank, which would misrepresent both the caption's length and its position. **Back to Setup** returns to the MATLAB preview. No recording is ever started from this GUI.
- A **VLC window** section holds the two checkboxes that shape VLC's own window rather than the captured frame — see below.
- Applied values are also mirrored to MATLAB preferences (group `ep_RunExpt_Video`) so a later RunExpt webcam session picks them up — orientation and caption settings included. The one exception is the resolved caption text itself, which is never remembered: a remembered one would caption the next recording with the previous session's subject.
- The live preview needs the MATLAB USB Webcams support package and the Image Processing Toolbox; without them the GUI still opens in numeric-only mode.

#### The VLC window itself

Two settings decide what the VLC window looks like when it opens, and neither touches the video that is captured:

- **Minimal interface (no menus)** (`MinimalView`, on by default) opens VLC showing the video and the playback controls only — no menu bar, playlist, or status bar. It is what pressing `Ctrl+H` in VLC does interactively, and on a rig it means the camera view is a camera view rather than a media player an operator can wander around in.
- **Always on top** (`AlwaysOnTop`, off by default) keeps that window above other windows, so the animal stays visible while you work in MATLAB or write up the session elsewhere.

Both take effect the next time VLC launches — the next **Preview in VLC**, live view, or session recording — and neither changes a window already open. Both are also passed on *every* launch in explicit form (`--qt-minimal-view` or `--no-qt-minimal-view`), never only when enabled: VLC remembers these in the user's own `vlcrc`, so an operator who once pressed `Ctrl+H` in their personal VLC would otherwise silently inherit that setting in every session on the rig.

Because they are settings you set once and leave rather than momentary buttons, both are declared `PersistWithPhase` and so survive into a saved [[phase file|Parameter-Files-and-Phases]].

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

> 🔑 **Converting in place is safe.** Every job encodes to a temporary sidecar and is renamed onto the final path only after ffmpeg exits cleanly, so a killed job never leaves a truncated file where the original was. `DeleteSource` fires only after that rename and only once the output's duration checks out.

Safety points worth knowing:

- Every job encodes to a temporary sidecar file and is renamed onto the final path only after ffmpeg exits cleanly — a killed or crashed job never leaves a truncated file at the final path, and converting in place is safe.
- `DeleteSource` only fires after a successful rename, and only when `VerifyBeforeDelete` (default on) confirms the output's duration is plausible.
- `DryRun=true` shows the exact ffmpeg command lines in `c.Results.Args` without touching disk.
- When a job fails, `c.Results.Args` for that row is the first thing to check.

Full reference: [VideoConverter.md](https://github.com/dstolz/epsych2/blob/master/documentation/util/VideoConverter.md).

## Syringe pump (hw.NE1000)

`hw.NE1000` drives a [New Era NE-1000](https://www.syringepump.com) programmable syringe pump over RS-232, speaking the pump's Basic-mode ASCII protocol directly. It is a full [[hw.Interface|Hardware-Abstraction-Layer]] backend, so the pump joins a protocol like any other device: its `Rate` and `Volume` become trial-table columns, and the volume it has dispensed is recorded into the per-trial data.

The working model is simple — **set a rate, set a volume, pulse `Start`, and the pump dispenses that volume and stops itself.** The pump owns the dispense timing; MATLAB only configures and triggers, so a reward costs one serial round trip rather than a timed wait.

> ⚠️ **Bench-test before it reaches an animal.** With the syringe out of the animal, confirm that the port, the syringe diameter, and the rate together deliver the volume you expect — the pump computes volume from the diameter it has stored, so a diameter that does not match the loaded syringe scales every reward silently.

```matlab
iface = hw.NE1000('COM4');                                      % typical
iface = hw.NE1000('', AutoDetect=true, SyringeDiameter=21.59);  % probe the ports
iface = hw.NE1000('COM4', Connect=false);                       % offline, for the Protocol Designer

iface.set_parameter('Rate', 0.5);      % in RateUnits (default mL/hr)
iface.set_parameter('Volume', 0.05);   % 0 = pump continuously until Stop
iface.trigger('Start');
```

Construction options: `AutoDetect`, `Address` (0–99 for a pump network; a single pump is 0), `BaudRate` (must match the pump's Setup value), `SyringeDiameter` (mm — **0 keeps whatever the pump has stored**), `RateUnits` (`MH` mL/hr, `MM` mL/min, `UH` µL/hr, `UM` µL/min), `Connect`, and `Timeout`.

One `Pump` module carries the parameters:

| Parameter | Access | Purpose |
|---|---|---|
| `Rate`, `Volume` | Any | Pumping rate and the volume dispensed per `Start`. Trial-table columns — this is how reward size varies per trial |
| `VolumeInfused`, `VolumeWithdrawn` | Read | The pump's accumulators, recorded into DATA |
| `Direction`, `Diameter` | Any | Infuse/withdraw and the loaded syringe's inside diameter |
| `Status` | Read | The pump's live prompt (`Infusing`, `Stopped`, …) or its alarm |
| `Start`, `Stop`, `ClearVolume` | trigger | `RUN`, `STP`, and zeroing both accumulators |

A per-trial reward is then just a trigger from wherever the contingency lives — a trial selector, a behavior GUI hook, a `PostUpdateFcn`:

```matlab
RUNTIME.Interfaces(k).trigger('Start');   % Rate/Volume already written by the trial table
```

> 🔑 **The pump owns the dispense timing.** Set a rate, set a volume, pulse `Start`, and the pump delivers that volume and stops itself — one serial round trip, no timed wait in MATLAB. Because it is a real `hw.Interface`, `Rate` and `Volume` are trial-table columns, which is how reward size varies per trial.

Three things to know before wiring one to an animal:

- **Read differences, not absolutes.** The pump resets its dispensed-volume accumulators on power-up, on any diameter change, and on rollover at 9999. Per-trial *differences* of `VolumeInfused` are the trustworthy quantity.
- **The syringe diameter sets the units the pump reports in** — µL below 14 mm, mL at or above — independently of the rate units you chose. `DispensedUnits` records what the pump last said.
- **Teardown stops the pump.** `disconnect`, `delete`, and any transition to Idle/Stop/Error issue `STP`, because the pump keeps executing with no host attached. Purge (`PUR`) is deliberately not exposed — use the keypad, with eyes on the rig.

> ⚠️ **Read dispensed volume as a difference, never as an absolute.** The accumulators reset on power-up, on any diameter change, and on rollover at 9999 — only per-trial differences of `VolumeInfused` are trustworthy. The syringe diameter also decides the units the pump *reports* in (µL below 14 mm, mL at or above), independently of the rate units you chose.

The pump's multi-phase Pumping Program is not modeled; this backend drives it as a single-rate dispenser, which is what reward delivery needs. Of the TTL logic interface it drives one pin: the **Operational Trigger** (pin 2), which is how a rig delivers hardware-timed reward with no host round trip — a TDT (or Teensy, or Bpod) digital line gates the pump and MATLAB never sits in the loop. That splits in two on purpose. `TTLTrigger` — whether the pump listens to pin 2 at all — is a construction option, a parameter, a ProtocolDesigner option, and the operator's checkbox on the panel below; `TriggerMode` — *which* edge or level means what, `'LE'` by default — is programmatic only, because it follows how pin 2 is wired rather than anything an operator should be turning mid-session. The configuration is asserted on **every** connect in both directions, since the pump keeps it in non-volatile memory: a trigger someone enabled from the keypad would otherwise still be able to start this session's pump behind the host's back. The event-trap and directional-control inputs are untouched.

Full reference: [hw_NE1000.md](https://github.com/dstolz/epsych2/blob/master/documentation/hw/hw_NE1000.md).

### When the pump will not connect at Run

A pump that is switched off, or whose USB-serial adapter renumbered itself overnight, no longer ends the session. `hw.NE1000` is the first backend to implement the [[connect-recovery hooks|Hardware-Abstraction-Layer]], so RunExpt offers two ways out instead of an error:

- **Select Serial Port...** opens a modal picker (`gui.selectSerialPort`) and retries the connect. **Refresh** re-enumerates rather than reusing the list the session started with — a pump powered on while the dialog is open is exactly the case it exists for — and a **detect** button probes each port for a pump (`hw.NE1000.findPumpPort`), which is the only thing that tells a wrong port from a device that is off. Ports held by another process are listed but not selectable, because a pump held open by a stale MATLAB is a likely reason for the failure and hiding it would make the port look missing.
- **Continue without it** runs the session with the pump offline for that run only. Its transactions no-op while disconnected, so trial dispatch is inert rather than broken — you will see unrewarded trials, which is the point.

> ⚠️ **Picking a port by hand clears `AutoDetect`.** Otherwise the connect-time rescan could pick a *different* pump in a daisy chain than the one you just chose.

### The operator panel (gui.components.SyringePump)

![gui.components.SyringePump](images/components/SyringePump.png)

*The panel over a connected pump: dispensed volume, the pump's status, the port row, the four settings — syringe diameter, rate, direction, and the TTL-trigger enable — and the manual buttons.*

`gui.components.SyringePump` is the front end for everything above — the four questions an operator has at the rig (*how much has it dispensed, which port is it on, what syringe is loaded, how fast is it running*), plus a direction switch and Start / Stop / Zero for driving the syringe by hand between trials.

```matlab
f = uifigure(Name='Pump');
p = gui.components.SyringePump([], f);       % standalone: no session, pick a port and connect
```

Inside a custom behavior GUI it is one line — `obj.add('gui.components.SyringePump', panel)` — and it finds the session's pump itself. Given `[]`, or a session with no pump in its protocol, it constructs an offline interface instead, so the panel (and the GUI hosting it) still opens with no hardware present, and settings made while disconnected are pushed once the pump answers. That is what makes it usable for priming a line before a session exists.

- **The readout** is the accumulated volume for the currently selected direction, polled at 4 Hz, with the pump's status underneath — green while the motor turns, red on an alarm.
- **The port row** lists the machine's serial ports, re-reads them on demand, and **Detect** probes each one for a pump that answers. The connect button's label follows what pressing it would do: Connect, Disconnect, or Reconnect.
- **The TTL Trigger checkbox** hands the pump over to pin 2 and back, for a rig that gates reward from a digital line. Only the enable is on the panel; the *mode* stays with the protocol, since it describes the wiring.
- **A rejected write is not an error.** The pump refuses a diameter change while running, or a rate outside the range for the loaded syringe; the panel keeps your value, tints the control, and says why on the status line. Nothing throws.
- **Every part is individually hideable** — `Sections=["Volume" "Status" "Triggers"]` for a readout with buttons and nothing else — and a hidden control still works, since the right-click **Set Value** menu can reach it. Hide both the readout and the status line and the poll timer stops, costing the pump no serial traffic at all.
- **What the operator changes is remembered** (layout, port, diameter, rate, direction, keyed by `PreferenceTag`); what a paradigm sets from code is not, since that is the paradigm's to reassert.

Note that the panel puts the interface into the units it displays (mL/min by default, and changeable from its right-click **Units** menu) rather than converting, because the pump's command grammar allows only four digits and a decimal point — and relabels the `Rate` parameter so the trial table and any monitor showing it stay honest. Pass `RateUnits='MH'` to keep your protocol's units instead.

Full reference: [gui_SyringePump.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/gui_SyringePump.md).

### The older controller (peripherals.PumpCom)

`peripherals.PumpCom` predates the `hw.Interface` layer and controls the same family of pumps as a standalone object, with its own small GUI. It remains available and unchanged, but for a protocol-managed session `hw.NE1000` supersedes it: `PumpCom` cannot contribute trial-table columns or per-trial data, because it is not part of the protocol.

```matlab
pump = peripherals.PumpCom(RUNTIME, "COM4", 19200);
pump.SyringeDiameter = 21.69;   % syringe inner diameter, mm
pump.PumpRate = 0.50;
pump.create_gui();              % dispensed-volume monitor + rate control
```

Key properties: `PumpRate`, `PumpUnits` (e.g. `"MM"` for mL/min), `PumpOperationalTrigger` (e.g. `"LE"`), `SyringeDiameter`, and the read-back properties `VolumeDispensed` and `PumpFirmwareVersion`. The constructor takes the `RUNTIME` object so the serial connection closes automatically when the session leaves online mode.

Full reference: [peripherals_PumpCom.md](https://github.com/dstolz/epsych2/blob/master/documentation/peripherals/peripherals_PumpCom.md).

## Motorized commutator (peripherals.NanoMotorControl)

`peripherals.NanoMotorControl` drives an Arduino Nano DM320T stepper controller — typically a motorized commutator for tethered recordings — over serial. `peripherals.NanoMotorControlGUI` wraps it in a compact panel for jogging, speed control, and position moves. In the session GUI, **Utilities > Peripherals... > Commutator GUI** (`Ctrl+G`) launches `peripherals.NanoMotorControlGUI` directly.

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

*The commutator window with no controller found on any serial port — the lamp reads "Disconnected" and the jog controls do nothing until one is. **CCW**/**CW** are click-to-toggle jogs; **Move** sends an absolute command in the units chosen beside it. (This capture predates the circular-arrow icons now drawn on the two jog buttons.)*

Note that continuous commands operate in motor direction and motor RPM, while `moveDeg` / `positionDeg` work in output-shaft degrees derived from the configured gear ratio. `AutoDetect=true` scans available ports when the preferred port is unavailable.

#### Which way is CW?

Because a jog commands the **motor** while a move and the position readout are output-shaft quantities the firmware has already corrected for the gearbox, a drive that reverses makes the jog buttons the half that reads backwards: the button marked CW turns the commutator counter-clockwise, and nothing else in the window is wrong. **NanoMotor > Direction > Swap CW / CCW labels** fixes that end rather than the wiring — it exchanges the two labels, their rotation icons, their tooltips, and the "Jogging CCW @ ..." status line, while each button keeps commanding the motor direction it always did.

The choice is remembered per machine, since a gearbox is a fact about the bench rather than about one session. Most specific first: `SwapDirectionLabels=true` at construction; else the choice last made from that menu; else the controller's own gear direction, read at connect, which is right whenever the firmware's gear configuration matches the hardware.

#### Inside a behavior GUI: gui.components.NanoMotor

The window above connects from its constructor and rethrows, so a commutator that is switched off, unplugged, renumbered, or already held by another MATLAB takes the window with it. That is tolerable for a utility window and not for a behavior GUI, so the same controls exist as a component that **opens no serial port until the operator presses Connect**:

![gui.components.NanoMotor](images/components/NanoMotor.png)

*The embeddable panel as it always opens — disconnected, with the motion controls greyed until a link is open.*

```matlab
obj.add('gui.components.NanoMotor', panelRig);                   % inside build(fig)
obj.add('gui.components.NanoMotor', toolRow, ButtonOnly=true);   % just a button that opens it
```

It is about half the window's height (units live inside the fields), every row can be hidden, and it shares the label-swap preference with the window above, so flipping CW/CCW in either place settles it for the bench. With a session behind it, every jog, move, stop, and zero is written to the session notes, so a commutator turned mid-session is in the data file. See its entry in [Behavior GUI Components](Behavior-GUI-Components#guicomponentsnanomotor) and [gui_NanoMotor.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/gui_NanoMotor.md).

#### Firmware

The Arduino sketch ships beside the driver, in [obj/+peripherals/@NanoMotorControl/sketch_NanoMotorControl/](https://github.com/dstolz/epsych2/tree/master/obj/%2Bperipherals/%40NanoMotorControl/sketch_NanoMotorControl). There is exactly one: the Arduino IDE concatenates every `.ino` in a sketch folder, so a second variant beside it does not build. Two rules in it exist because of the MATLAB side — floats are formatted with `dtostrf`, since the AVR core's `printf` prints a bare `?` for `%f` and every position read would fail to parse; and serial-quiet mode, which makes the board answer `BUSY` to queries while the motor moves, defaults off and is switched off again at connect, because a polling host wants the telemetry.

Full reference: [peripherals_NanoMotorControl.md](https://github.com/dstolz/epsych2/blob/master/documentation/peripherals/peripherals_NanoMotorControl.md).

## See also

- [[Running-a-Session]] — where the webcam and commutator controls live in the session GUI
- [[Hardware-Abstraction-Layer]] — the `hw.Interface` API `hw.VlcRecorder` and `hw.NE1000` implement
- [[Behavior GUI Components|Behavior-GUI-Components]] — `gui.components.SyringePump` and `gui.components.NanoMotor` beside the other components a behavior GUI is built from
- [[Designing-Protocols]] — adding the pump to a protocol so its rate and volume become trial-table columns
- [[Troubleshooting]] — the Self-Test includes VLC/camera checks for the recorder
