# `epsych.RunExpt` Class Reference

The session console — the window that assembles subjects, connects hardware, and runs the trial timer: [obj/+epsych/@RunExpt/RunExpt.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bepsych/%40RunExpt/RunExpt.m).

This page is the class card. For running a session, read [[Running-a-Session]]; for the window control by control, [[RunExpt-GUI-Overview]].

## Table of contents

- [Class diagram](#class-diagram)
- [Properties](#properties)
- [The three state structures](#the-three-state-structures)
- [Methods](#methods)
- [Defaults that are decisions](#defaults-that-are-decisions)
- [Usage](#usage)
- [See also](#see-also)

## Class diagram

```mermaid
classDiagram
    direction TB

    class RunExpt {
        +H
        +STATE
        +CONFIG
        +FUNCS
        +RUNTIME
        +DefaultDataPath
        +PATHS
        +IsClosing
        +halt()
        +EditProtocol()
        +UpdateProtocol()
        +ReloadProtocols()
        +ChangeProtocolFile()
        +SortBoxes()
        +DefineDataPath()
        +OpenVlcRecorderSetup()
        +LaunchCommutatorGUI()
        +AssignRuntimeToCommandWindow()
        -PsychTimerStart()
        -PsychTimerRunTime()
        -PsychTimerStop()
        -PsychTimerError()
        -connectInterfaces_()
        -promptConnectFailure_()
        -assignFromRoster_()
        -StartVideoRecording_()
        -videoCaptionText_(recordingFile)
        -GetDefaultFuncs()
    }

    class PRGMSTATE {
        <<enumeration>>
        ERROR
        NOCONFIG
        CONFIGLOADED
        STOP
        READY
        RUNNING
        POSTRUN
    }

    class Runtime {
        +TRIALS
        +Interfaces
        +EVENTS
        +TIMER
    }

    class SubjectRoster {
        +assignToSession(...)
    }

    class BehaviorGUI {
        +the paradigm's window
    }

    RunExpt --> PRGMSTATE : STATE
    RunExpt "1" o-- "1" Runtime : RUNTIME
    SubjectRoster ..> RunExpt : assignToSession commits into CONFIG
    RunExpt ..> BehaviorGUI : feval(FUNCS.BehaviorGUI, RUNTIME)

    note for RunExpt "Handle class, one window per MATLAB. Constructing it creates or REUSES the session window rather than opening a second one."
```

`RunExpt`, `Runtime` and `SubjectRoster` are in the `epsych` package, `PRGMSTATE` is a top-level class, and `BehaviorGUI` is `gui.BehaviorGUI`.

## Properties

| Property | Type | Role |
|---|---|---|
| `H` | struct | Handles to the UI components and figures |
| `STATE` | `PRGMSTATE` | The program state. `NOCONFIG → CONFIGLOADED → READY → RUNNING → POSTRUN → STOP`, with `ERROR` reachable from any of them |
| `CONFIG` | `(1,:) struct` | **One element per subject**: `SUBJECT`, `PROTOCOL`, `RUNTIME`, `protocol_fn` |
| `FUNCS` | `(1,1) struct` | Callback names for saving, the timers, and the behavior GUI |
| `RUNTIME` | `epsych.Runtime` | The shared runtime state passed to every callback during the session |
| `DefaultDataPath` | string | Where the saving function proposes to write |
| `PATHS` | struct | `VideoRootDir`, `IntanRootDir`, `IntanSettingsFile` — the recording locations in force for **this** session |
| `IsClosing` | logical | True while the close sequence runs; prevents re-entrant callbacks |

`CONFIG` is declared `(1,:)` rather than `(1,1)` on purpose: `AddSubject` appends via `CONFIG(numel+1)`, and a scalar constraint made every multi-subject session fail with *"Value must be a scalar"*.

## The three state structures

Understanding this class is mostly understanding which of three places a piece of state lives in.

| Structure | Scope | Filled from |
|---|---|---|
| `CONFIG(i)` | One subject | A roster membership, committed by `epsych.SubjectRoster.assignToSession` |
| `FUNCS` | The session | The agreed membership: `BehaviorGUI`, `SavingFcn`, the four `Timer*Fcn` callbacks, `TimerPeriod` |
| `PATHS` / `DefaultDataPath` | The session | Seeded from the per-machine preferences at construction, then **overwritten by a project** when its subjects are added |

That last row is the one worth stating: a study's recording paths travel with the study, while the rig's own defaults survive in the preferences for the next session. An empty field still means "fall back to `DefaultDataPath`", exactly as the preference did — and **nothing is written back to the preferences** when the session closes.

## Methods

### Session assembly

| Method | Role |
|---|---|
| `AddSubject` / `RemoveSubject` / `ClearConfig` | Manage `CONFIG`. `ClearConfig` lives in a block visible to `epsych.SubjectRoster`, which needs it for `ReplaceExisting` |
| `assignFromRoster_` | Commit a roster project into the session |
| `OpenSubjectManager` / `ShowSubjectInManager` | The Subjects & Projects window |
| `UpdateSubjectList` | Refresh the table, including inferring a **held** (pinned) protocol version |
| `SortBoxes` | Order subjects by box |

### Protocols

| Method | Role |
|---|---|
| `EditProtocol` / `ChangeProtocolFile` / `LocateProtocol` | Open, swap, find |
| `UpdateProtocol` / `ReloadProtocols` / `reloadProtocolForSubject_` | Re-read from disk, reporting the version change |
| `requestRecompile` / `ViewTrials` | Recompile, and preview the compiled trials before running |
| `reportProtocolValidation` | Surface `Protocol.validate` results |

### Running

| Method | Role |
|---|---|
| `ExptDispatch` | The Run / Preview / Pause / Stop entry point |
| `CreateTimer`, `PsychTimerStart` / `PsychTimerRunTime` / `PsychTimerStop` / `PsychTimerError` | The trial timer's lifecycle |
| `CheckReady` | Whether the session may start |
| `connectInterfaces_` / `promptConnectFailure_` | Bring the hardware up, and offer recovery when one will not connect |
| `halt` | Stop |
| `SaveDataCallback` | Invoke `FUNCS.SavingFcn` |

### Utilities and recording

| Method | Role |
|---|---|
| `OpenVlcRecorderSetup`, `ToggleVideoLiveView`, `StartVideoRecording_` / `StopVideoRecording_` | The webcam |
| `getVlcRecorder_` | Lazily creates the one [[hw.VlcRecorder|hw.VlcRecorder-Class-Reference]] the session shares, seeded from the `ep_RunExpt_Video` preferences — device, crop, window options, `Transform`, and the caption settings — so the setup dialog's Apply always reaches the recorder used at run time. `CaptionText` is deliberately **not** seeded |
| `videoCaptionText_(recordingFile)` | Resolves the recorder's caption template against this session, for `StartVideoRecording_` to set as `CaptionText` at every recording start. `""` when captions are off or the template is empty; never throws — a failure logs and records without a caption |
| `configureIntanRecorder_` | The Intan backend 🚧 |
| `OpenSelfTest`, `OpenParameterDebugger`, `OpenSessionForReview`, `LaunchCommutatorGUI`, `LaunchUtility` | The windows on the menus |
| `AssignRuntimeToCommandWindow` | Put `RUNTIME` in the base workspace, for poking at a live session |
| `ReportIssue` / `RequestFeature` / `version_info` | The Help menu |

## Defaults that are decisions

- **Constructing `RunExpt` reuses the session window** rather than opening a second one. One session per MATLAB is the model the timer and the hardware assume.
- **A failed hardware connect is not automatically fatal.** `connectInterfaces_` asks `hw.Interface`'s three recovery hooks what it may offer the operator — a port picker, a retry, or continuing without the backend. Accepting sets `RunOffline`, which lasts exactly one run.
- **Video recording starts last, after the behavior GUI is on screen**, because launching VLC stalls MATLAB for about a second and takes the foreground. The first moment of a run is therefore not filmed.
- **A recording's caption names the subject its file is named after.** The recording is named after subject 1's reserved data file, and `videoCaptionText_` fills `{subject}` and `{box}` from that same first subject, so a caption can never disagree with the filename it accompanies; `{subjects}` lists every subject, for a rig running several boxes past one camera. The date and time tokens come from `RUNTIME.StartTime` — the session start, not the moment the camera started — so segments from a camera stopped and restarted mid-session agree on when the session began.
- **The resolved caption is never remembered.** `getVlcRecorder_` seeds every other caption setting from the preferences but not `CaptionText`: a remembered one would caption a recording with the previous session's subject.
- **The status bar remembers the last state it announced** (`LastStatusState_`), so a routine `UpdateGUIstate` refresh does not overwrite the more specific message an action just posted.
- **`GetDefaultFuncs` returns literals, not preferences.** There is no rig-pref floor under the timer and saving callbacks any more — only `AddSubjectFcn` still reads one. An empty membership field means the **built-in** default.
- **What stayed on Customize describes the machine** — log path and viewer, roster file, add-subject function, the rig's default data path. What describes the study moved to the roster's Session Defaults.

## Usage

```matlab
epsych.RunExpt                    % open the session window
R = epsych.RunExpt('MyProject');  % and assemble from a roster project
```

From a running session, to poke at state from the command window:

```matlab
% Help > Diagnostics > Assign RUNTIME to Command Window, or:
R.AssignRuntimeToCommandWindow();
RUNTIME.TRIALS(1).DATA(end)
```

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[epsych.Runtime Class Reference|epsych.Runtime-Class-Reference]] — the state it coordinates
- [[epsych.SubjectRoster Class Reference|epsych.SubjectRoster-Class-Reference]] — what commits subjects into `CONFIG`
- [[epsych.SelfTest Class Reference|epsych.SelfTest-Class-Reference]] · [[epsych.Protocol Class Reference|epsych.Protocol-Class-Reference]]
- [[Running-a-Session]] · [[RunExpt-GUI-Overview]] · [[Trial-Lifecycle]] · [[RunExpt-SelfTest]]
- Repo doc: [RunExpt_GUI_Overview.md](https://github.com/dstolz/epsych2/blob/master/documentation/overviews/RunExpt_GUI_Overview.md)
