# Utilities

EPsych is more than the session window. A dozen standalone tools ship with the
toolbox — protocol and paradigm designers, stimulus preview and calibration,
peripheral panels, a batch transcoder, and the diagnostics you reach for when
something is wrong. All of them are collected on `epsych.RunExpt`'s **Utilities**
menu so an operator never has to know the command, and every one of them is also
a plain MATLAB command so a session window is never required.

This page is the index: what each tool is for, how to reach it, which ones you can
open while a session is running, and where the full treatment lives. It is written
for experimenters. The developer-facing catalog of reusable classes and functions
is [[Programmer's Toolkit|Programmers-Toolkit]].

## Table of contents

- [How the tools are launched](#how-the-tools-are-launched)
- [The Utilities menu at a glance](#the-utilities-menu-at-a-glance)
- [Designers](#designers)
- [Stimulus tools](#stimulus-tools)
- [Peripherals](#peripherals)
- [Video tools](#video-tools)
- [Diagnostics on the Help menu](#diagnostics-on-the-help-menu)
- [Tools you run from the command line](#tools-you-run-from-the-command-line)
- [What stays available while a session runs](#what-stays-available-while-a-session-runs)
- [See also](#see-also)

## How the tools are launched

Everything on the Utilities menu goes through
[`epsych.RunExpt.LaunchUtility`](https://github.com/dstolz/epsych2/blob/master/obj/%2Bepsych/@RunExpt/LaunchUtility.m),
and three things about how it opens a tool are worth knowing before you use one.

**Each tool owns its own window.** RunExpt launches it and keeps no handle on it.
Closing the session window does not close the tool, the tool does not know what
the session is doing, and nothing you do in the tool reaches a running session
unless the tool explicitly connects to hardware. In particular, editing a
protocol in the designer does **not** change the session that already loaded it —
the session holds the copy it loaded, and you have to say so (right-click the
subject → **Update to Latest Version**, or **Subjects → Reload All Protocols from Disk**, Ctrl+R).

**Always On Top is cleared first.** If you had the session window pinned
(**View → Always On Top**, `Ctrl+T`), the tool would otherwise open behind it and
look like nothing happened. Re-pin the session window after you are done.

**A tool that fails to open reports rather than throws.** The exception is logged
and the reason appears on the status bar; the session — loaded, or running — is
undisturbed. This matters because two of the commonest failures are configuration,
not bugs: an unpopulated `stimgen` submodule takes out all three stimulus tools at
once, and an absent peripheral package takes out the commutator. When a tool
refuses to open, **Help → Diagnostics → Open Current Error Log** has the actual exception.

## The Utilities menu at a glance

| Tool | Menu path | Command | Full treatment |
|---|---|---|---|
| Protocol Designer | Designers → Protocol Designer... (`Ctrl+P`) | `epsych.ProtocolDesigner` | [[Designing Protocols\|Designing-Protocols]] |
| Teensy Trial Designer 🚧 | Designers → Teensy Trial Designer... | `teensy.TrialDesigner` | [[Teensy Trial Designer\|Teensy-Trial-Designer]] |
| Behavior GUI Builder | Designers → Behavior GUI Builder... | `gui.BehaviorBuilder` | [[Behavior GUI Builder\|Behavior-GUI-Builder]] |
| Stimulus Player | StimGen → Stimulus Player... | `stimgen.StimPlayer` | [[Stimuli and Calibration\|Stimuli-and-Calibration]] |
| Stimulus Inspector | StimGen → Stimulus Inspector... | `stimgen.StimInspector` | [[Stimuli and Calibration\|Stimuli-and-Calibration]] |
| Calibration GUI | StimGen → Calibration GUI... | `epsych.calibrate` | [[Stimuli and Calibration\|Stimuli-and-Calibration]] |
| Commutator GUI | Peripherals → Commutator GUI (`Ctrl+G`) | `peripherals.NanoMotorControlGUI` | [[Video and Peripherals\|Video-and-Peripherals]] |
| Webcam Recorder Setup | Video → Webcam Recorder Setup... (`Ctrl+W`) | `gui.VlcRecorderSetup(hw.VlcRecorder)` | [[Video and Peripherals\|Video-and-Peripherals]] |
| Live Webcam View | Video → Live Webcam View (No Recording) | — (toolbar eye toggle) | [[Video and Peripherals\|Video-and-Peripherals]] |
| Batch Video Converter | Video → Batch Video Converter... | `util.VideoConverter` | [[Video and Peripherals\|Video-and-Peripherals]] |

🚧 = under development; see the note at the foot of the sidebar.

## Designers

The three **Designers** tools author an experiment rather than run one.

- **Protocol Designer** builds the `.eprot` file that declares hardware,
  parameters, and trial structure. Opened from this menu it starts **empty** — it
  is for building a new protocol. To edit the protocol a subject is already using,
  right-click that subject's row in the session window instead, which opens the
  designer on that file. See [[Designing Protocols|Designing-Protocols]].
- **Teensy Trial Designer** 🚧 builds and simulates the state table a Teensy board
  executes, so the trial contingency lives in a file instead of in firmware. See
  [[Teensy Trial Designer|Teensy-Trial-Designer]].
- **Behavior GUI Builder** generates a `gui.BehaviorGUI` subclass by dragging
  components onto a snap-to-grid canvas — a custom rig GUI without hand-writing
  MATLAB. See [[Behavior GUI Builder|Behavior-GUI-Builder]].

## Stimulus tools

All three come from the [stimgen](https://github.com/dstolz/stimgen) submodule, which
is why they share a submenu: with an unpopulated submodule they fail in one
predictable place instead of three scattered ones. If they are all missing, run
`git submodule update --init --recursive` — see [[Installation and Setup|Installation-and-Setup]].

- **Stimulus Player** builds a bank of stimuli and previews them. Launched from
  the menu it is seeded with a bare `stimbridge.RuntimeHost`: the window opens
  with the seam attached but no hardware, so it is **sound-card preview only**
  until you attach a protocol through its **File → Load Protocol** menu.
  Calibrated output — real dB SPL through the rig's speaker — needs that
  attachment.
- **Stimulus Inspector** examines a single stimulus: waveform, spectrum, and the
  effect of the gating and normalization the base class applies.
- **Calibration GUI** (`epsych.calibrate`) measures the speaker's frequency
  response and builds the SPL-to-voltage lookup that stimuli use. It is the one
  Utilities entry **disabled while a session is RUNNING**, because it drives the
  hardware into Preview to play its probe stimuli. From the command line it also
  takes a protocol, which loads, connects, and previews the runtime before the
  window appears:

```matlab
epsych.calibrate                          % opens unattached; attach from its menus
epsych.calibrate('MyExperiment.eprot')    % loads, connects, and previews first
```

See [[Stimuli and Calibration|Stimuli-and-Calibration]] for what a calibration
actually measures and how stimuli consume the resulting file.

## Peripherals

**Commutator GUI** (`Ctrl+G`) drives the motorized commutator that keeps a
tethered animal's cable from twisting. It opens on the port remembered in the
`ep_RunExpt_Commutator` preference group (`COM6` until you change it); a wrong or
busy port is reported in the log rather than thrown. The motion API underneath —
continuous rotation in motor RPM, `moveDeg` / `positionDeg` in output-shaft
degrees via the configured gear ratio — is covered in
[[Video and Peripherals|Video-and-Peripherals]].

The submenu exists so that future peripheral panels have somewhere to land
without crowding the Utilities list. The syringe-pump panel (`gui.components.SyringePump`)
is not here: it is a behavior-GUI component, added to a rig GUI with
`add('gui.components.SyringePump', …)`, and documented in
[[Behavior GUI Components|Behavior-GUI-Components]]. The commutator has a
component form too, `gui.components.NanoMotor`, for a rig that wants those
controls inside its behavior GUI; unlike this window it opens no serial port
until **Connect** is pressed, so a commutator that is off cannot stop the GUI
from opening.

## Video tools

Everything that touches the camera or its recordings is under **Video**:
**Webcam Recorder Setup...** (`Ctrl+W`) picks the camera, frame rate, resolution,
crop, and orientation, and the caption burned into recordings (the subject's name
and the time, by default, when switched on); **Live Webcam View (No Recording)** opens a display-only VLC window with
the same framing a recording would use, for aiming the camera or checking on a
subject; and **Batch Video Converter...** converts recordings already on disk.

The converter is worth two notes an operator will otherwise discover the hard
way. It opens **seeded** on the session's Video Recording Path — the project's,
else this machine's, else the data path — with the file pattern already set to
the `.ts` files the recorder writes, and both are editable in the window. And
because it only reads and writes files, it stays available while a session runs;
the cost is CPU, since an encode competes with the trial loop for it.

Recording behavior, the container-format caveat (VLC's mp4 muxer is broken for
DirectShow capture, so recordings are `.ts`/`.avi` and the converter is how they
become shareable), and the scriptable API are all in
[[Video and Peripherals|Video-and-Peripherals]].

## Diagnostics on the Help menu

The tools you reach for when something is wrong live under **Help** rather than
**Utilities**, and are deliberately available *during* a run — which is when an
operator most needs them.

- **Run Self-Test...** (`Ctrl+D`) — nine groups of read-only pre-flight checks
  over the path, protocol, hardware, save function, and GUI wiring. Read-only, so
  it cannot disturb the session it is checking. See [[RunExpt Self-Test|RunExpt-SelfTest]].
- **Parameter Debugger...** (`Ctrl+E`) — every `hw.Parameter` the protocol
  defines, in one table, readable and writable by hand. It **never polls**: a read
  happens only when you ask for one, which is what makes it safe to leave open
  beside a running experiment. The colour on a Value cell *is* the read report —
  green read, blue written and confirmed, amber written but reading back different
  (clamping, an expression, a coarse device), red threw. Select rows and press
  **Track Selected** (`Ctrl+T`) to hand them to `gui.ParameterTracker`, the live
  plot of scalar parameters against time — that window is where the polling the
  debugger refuses to do actually lives, with its own timer, an operator-set rate
  (0.1–20 Hz), and a Pause button. See [[Troubleshooting]].
- **Open Current Error Log** / **(External Viewer)** — today's log, with the
  logger flushed first so the tail of the session is actually on disk. The second
  item exists for rigs where MATLAB owns the `.txt` association and the log would
  otherwise open in the editor: unsearchable during a run and easy to edit by
  accident. It uses the viewer named in **Customize → Paths**.
- **Verbosity...** (`Ctrl+V`) — how much detail reaches the **command window**,
  levels 0–4. It does not affect the log, which keeps every message at every
  setting: quieting the command window never costs the record of what happened.
- **Assign RUNTIME to Command Window** — drops the live `epsych.Runtime` into the
  base workspace so you can inspect trials, parameters, and hardware state at the
  prompt. Enabled only once every connected interface is in an active mode, since
  before that there is nothing to inspect.
- **View → Version Info** (`Ctrl+I`) — the EPsych commit checksum and timestamp,
  the `stimgen` submodule checksum, the latest tag, and (when the checkout is one)
  the worktree name. This is what to quote in a bug report; the same metadata is
  saved into every session's data file, so it also identifies the code that
  produced an old dataset.
- **View → Psychophysics Metrics...** (`Ctrl+M`) — d′, criterion, ln β, A′, B″
  and the balanced proportion correct, each mapped over every pair of hit and
  false-alarm rates, with every metric read out at the point you click. Use it
  to judge whether a session's numbers are plausible, or to see what the
  correction for rates of 0 and 1 does to them. It reads no hardware, so it is
  safe to open mid-run. See [[Metrics Explorer|Metrics-Explorer]].

## Tools you run from the command line

A few useful tools have no menu entry.

**`bitmask_gui`** builds and decodes the integer bitmask that encodes a trial's
outcome. Tick the `epsych.BitMask` flags to build a mask, or type a mask to see
which flags it holds; clicking the big button copies the value to the clipboard.
It is the fastest way to make sense of a response code you are staring at in
saved data:

```matlab
bitmask_gui                              % build a mask from flags
bitmask_gui(InitialMask=uint32(2626))    % decode a value from a data file
```

See [[Data and Save Functions|Data-and-Save-Functions]] for what the bits mean.

**`epsych.SelfTest`** runs the same checks as the GUI, headlessly — useful in a
startup script or when validating a rig over a remote session. **`EPsychInfo`**
returns the version metadata behind the Version Info dialog as a struct
(`E = EPsychInfo; disp(E.meta)`). **`util.VideoConverter`** is fully scriptable —
`scan`, `convert`, `waitUntilDone`, with a progress callback — so a night's
recordings can be transcoded from a script instead of the GUI.

The smaller helper functions — sequence generators, the run-length finder, the
logging façade, the layout debuggers — are catalogued by *what you are trying to
do* in [[Programmer's Toolkit|Programmers-Toolkit]].

## What stays available while a session runs

RunExpt disables a control while a session is RUNNING by tagging it `setup`. Of
all the tools on this page, only the **Calibration GUI** is actually locked out
that way, because it drives the hardware into Preview to play its probe stimuli.
Everything else — the designers, the other stimulus tools, the commutator, the
video tools, and every Help diagnostic — stays open-able mid-run by design; the
Help diagnostics are deliberately left untagged, because a run is exactly when an
operator needs them.

Open-able is not the same as free, and three of them cost something:

- **Live Webcam View** restarts VLC to open or close: about a second to open and
  up to eight to close, during which the trial loop does not run. Toggle it
  between trials where timing matters. It still refuses while a recording is in
  progress, since that recording's own window already shows the stream.
- **Batch Video Converter** competes with the session for CPU while it encodes.
- The **designers** are safe to open, but a protocol edited mid-run does not
  reach the running session — see [How the tools are launched](#how-the-tools-are-launched).

## See also

- [[Running a Session|Running-a-Session]] — the session window these tools hang off
- [[RunExpt GUI Overview|RunExpt-GUI-Overview]] — the complete menu-by-menu reference
- [[Troubleshooting]] — the Self-Test, the Parameter Debugger, and the logs, used in anger
- [[Stimuli and Calibration|Stimuli-and-Calibration]] — the stimulus tools in depth
- [[Video and Peripherals|Video-and-Peripherals]] — the recorder, the converter, and the commutator in depth
- [[Programmer's Toolkit|Programmers-Toolkit]] — the same question asked by a programmer: what already exists?
