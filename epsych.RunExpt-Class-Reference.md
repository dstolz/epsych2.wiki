# `epsych.RunExpt` Class Reference

The session console — the window that assembles subjects, connects hardware, and runs the trial timer: [obj/+epsych/@RunExpt/RunExpt.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bepsych/%40RunExpt/RunExpt.m).

This page is the class card. For running a session, read [[Running-a-Session]]; for the window control by control, [[RunExpt-GUI-Overview]].

## Table of contents

- [Class diagram](#class-diagram)
- [Properties](#properties)
- [The three state structures](#the-three-state-structures)
- [What a Run does before the first trial](#what-a-run-does-before-the-first-trial)
- [Methods](#methods)
- [Defaults that are decisions](#defaults-that-are-decisions)
- [Usage](#usage)
- [See also](#see-also)

## Class diagram

```mermaid
classDiagram
    direction TB

    class RunExpt {
        +STATE
        +H
        +CONFIG
        +FUNCS
        +RUNTIME
        +DefaultDataPath
        +PATHS
        +IsClosing
        +StopOnIdleHardware
        +RecordVideo
        +halt()
        +setStatus(message, nextStep)
        +UpdateGUIstate()
        +ViewTrials()
        +EditProtocol()
        +UpdateProtocol()
        +ReloadProtocols()
        +requestRecompile(subjectIdx)
        +OpenSubjectManager()
        +DefineRosterFile(mode)
        +OpenCustomizeDialog()
        +OpenSelfTest()
        +OpenParameterDebugger()
        +OpenMetricsExplorer()
        +OpenSessionForReview(datafile)
        +LaunchHardwareBenchmark(options)
        +LaunchUtility(target)
        +ReportIssue()
        +AssignRuntimeToCommandWindow()
        ~ClearConfig()
        ~appendSubjectToConfig_(S, pfn, protocol, roster)
        ~applyRecordVideo_(tf)
        -ExptDispatch(COMMAND)
        -applyParameterDefaults_()
        -connectInterfaces_(interfaces)
        -PsychTimerStart()
        -PsychTimerRunTime()
        -SaveDataCallback()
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

    class Runtime
    class SubjectRoster {
        +assignToSession(...)
    }
    class ParameterDefaults
    class SubjectRegistry
    class BehaviorGUI

    RunExpt --> PRGMSTATE : STATE, SetObservable
    RunExpt "1" o-- "1" Runtime : RUNTIME
    SubjectRoster ..> RunExpt : assignToSession commits into CONFIG
    RunExpt ..> ParameterDefaults : applied at every Run
    RunExpt ..> SubjectRegistry : notifySessionRunning, notifySessionSaved
    RunExpt ..> BehaviorGUI : feval(FUNCS.BehaviorGUI, RUNTIME)

    note for RunExpt "Handle class, one window per MATLAB. Constructing it creates or REUSES the session window."
```

`RunExpt`, `Runtime`, `SubjectRoster`, `ParameterDefaults` and `SubjectRegistry` are in the `epsych` package, `PRGMSTATE` is a top-level class, and `BehaviorGUI` is `gui.BehaviorGUI`. The diagram uses `~` for the methods declared `Access = {?epsych.RunExpt, ?epsych.SubjectRoster}` — Mermaid has no class-list access, and package visibility is the nearest mark.

## Properties

| Property | Type | Role |
|---|---|---|
| `STATE` | `PRGMSTATE`, `SetObservable` | The program state. `NOCONFIG → CONFIGLOADED → READY → RUNNING → POSTRUN → STOP`, with `ERROR` reachable from any of them. Observable so a window usable only between sessions (`gui.SessionBrowser`) can follow it instead of re-checking at every click |
| `H` | struct | Handles to the UI components and figures |
| `CONFIG` | `(1,:) struct` | **One element per subject**: `SUBJECT`, `PROTOCOL`, `RUNTIME`, `protocol_fn`, `ROSTER` |
| `FUNCS` | `(1,1) struct` | Callback names for saving, the timers, the behavior GUI and the add-subject dialog, `TimerPeriod`, and the two trial-record flags `RecordBuffers`/`RecordStimulusSettings` |
| `RUNTIME` | `epsych.Runtime` | The shared runtime state passed to every callback during the session |
| `DefaultDataPath` | `string` | Where the saving function proposes to write; seeded from preference `RunExpt/DataPath` |
| `PATHS` | struct | `VideoRootDir`, `IntanRootDir`, `IntanSettingsFile` — the recording locations in force for **this** session |
| `IsClosing` | logical | True while the close sequence runs; prevents re-entrant callbacks |
| `StopOnIdleHardware` | `logical = false` | Stop a **multi-interface** session when any non-offline interface reports `Idle`. Set from preference `EPsych/StopOnIdleHardware` at every Run when that preference exists |
| `RecordVideo` | `logical`, `SetAccess = private` | Whether this session records webcam video — what the Record Video toggle shows. Seeded from preference `ep_RunExpt_Video/EnableRecording`; set by the toggle (which writes the preference too) or by adding roster subjects through `applyRecordVideo_` (which does not) |

`CONFIG` is declared `(1,:)` rather than `(1,1)` on purpose: `AddSubject` appends via `CONFIG(numel+1)`, and a scalar constraint made every multi-subject session fail with *"Value must be a scalar"*. `CONFIG(i).ROSTER` is the roster link (`epsych.ParameterDefaults.rosterLink`) a Run reads the subject's parameter defaults through, and where it keeps what those defaults replaced last run; `[]` for a subject that did not come from a roster.

`RecordVideo` is `SetAccess = private` so nothing can change it without the toggle following. A roster subject that must be filmed is filmed without the operator remembering the toggle, while the rig's own choice survives in the preference for the next session.

## The three state structures

Understanding this class is mostly understanding which of three places a piece of state lives in.

| Structure | Scope | Filled from |
|---|---|---|
| `CONFIG(i)` | One subject | A roster membership, committed by `epsych.SubjectRoster.assignToSession` |
| `FUNCS` | The session | The agreed membership: `BehaviorGUI`, `SavingFcn`, the four `TIMERfcn` callbacks, `TimerPeriod`, `RecordBuffers`, `RecordStimulusSettings` |
| `PATHS` / `DefaultDataPath` / `RecordVideo` | The session | Seeded from the per-machine preferences at construction, then **overwritten by a project** when its subjects are added |

That last row is the one worth stating: a study's recording paths travel with the study, while the rig's own defaults survive in the preferences for the next session. An empty path field still means "fall back to `DefaultDataPath`" — and **nothing is written back to the preferences** when the session closes.

## What a Run does before the first trial

`ExptDispatch("Run")` (and `"Preview"`) does, in order, the work a reader would otherwise have to trace:

1. Raises the MATLAB process to High priority through .NET (`raisePriority_`). The `wmic` command it replaced is gone from current Windows and `dos()` hid the failure, so sessions had been running at Normal priority.
2. At the first Run after MATLAB starts, rehearses a few trial boundaries on a software-only session (`epsych.warmUp`, about 2 s; preference `EPsych/WarmUp = false` refuses it).
3. Applies each roster subject's [[parameter defaults|epsych.ParameterDefaults-Class-Reference]] (`applyParameterDefaults_`), read from the roster **now**, after restoring what the last Run replaced. A default that no longer fits is skipped and noted, never thrown. A subject whose defaults changed anything is recompiled regardless of `needsCompile`, which compares file times and cannot see an in-memory change.
4. Validates and compiles, connects the interfaces (`connectInterfaces_`), sets `RUNTIME.Protocol` and `RUNTIME.ProtocolFile`.
5. Reserves each subject's data filename and mints its `SessionUID` (`epsych.newUUID`).
6. Applies the rig preferences that exist: `EPsych/StopOnIdleHardware`, `EPsych/DeferDisplays` (`RUNTIME.EVENTS.DeferralEnabled`), `EPsych/SkipUnchangedWrites` (on every interface). Each is read behind `ispref`, because `getpref` with a default creates the preference.
7. Hands `FUNCS.RecordBuffers`/`RecordStimulusSettings` to the runtime — before the first trial, because every record of a session must have the same fields.
8. Creates an [[epsych.TickStats|epsych.TickStats-Class-Reference]] on `RUNTIME.TickStats` when preference `EPsych/TickStats` asks for trial-loop timing; it is reported at Stop.

`PsychTimerStart` tells the [[subject registry|epsych.SubjectRegistry-Class-Reference]] a session is running (`notifySessionRunning(true)`), so an adapter stops sending on the trial loop's thread; `SaveDataCallback` records the saved session (`notifySessionSaved`, only after a successful non-Preview save) and resumes it whether or not the save worked.

## Methods

### Session assembly

| Method | Role |
|---|---|
| `AddSubject(S)` / `RemoveSubject(idx)` | Manage `CONFIG` |
| `ClearConfig`, `appendSubjectToConfig_(S, pfn, protocol, roster)`, `applyRecordVideo_(tf)`, `CheckReady`, `UpdateSubjectList` | Scoped to `epsych.RunExpt` and `epsych.SubjectRoster`: the internals a batch commit has to drive. `ClearConfig` is what `ReplaceExisting` uses; `UpdateSubjectList` flags an outdated protocol version and infers a **held** (pinned) one |
| `assignFromRoster_(project, opts)` | Commit a roster project into the session (the scripted launch) |
| `OpenSubjectManager` / `ShowSubjectInManager(idx)` | The Subjects & Projects window |
| `EditSubjectDetails(idx)` | Edit a session subject's details, writing back to the roster |
| `DefineRosterFile(mode)` | Open (`"open"`) or create (`"create"`) the `.esub` this rig uses; `"ask"` (default) asks which first. Separate because one Save dialog for both made Windows ask "replace it?" whenever the operator picked the roster they meant to open |
| `SortBoxes` | Order subjects by box |
| `dispatchAddSubjectFcn_(seed, boxids, reservedNames)` | Scoped to `gui.SubjectManager`. Opens the configured add-subject dialog, so a lab's custom `FUNCS.AddSubjectFcn` still applies |

### Protocols

| Method | Role |
|---|---|
| `EditProtocol` / `ChangeProtocolFile` / `LocateProtocol(pfn)` | Open in the designer, swap, validate and register |
| `UpdateProtocol` / `ReloadProtocols` | Re-read from disk, reporting the version change. Refused while running |
| `requestRecompile(subjectIdx)` | Ask for a recompile at the next safe trial boundary |
| `ViewTrials` | Preview the compiled trials — with the subject's parameter defaults applied — before running |

### Running

| Method | Role |
|---|---|
| `ExptDispatch(COMMAND)` | The Run / Preview / Pause / Stop entry point; see above |
| `CreateTimer`, `PsychTimerStart` / `PsychTimerRunTime` / `PsychTimerStop` / `PsychTimerError` | The trial timer's lifecycle. `PsychTimerError` stores the error on `RUNTIME.ERROR` |
| `connectInterfaces_` / `promptConnectFailure_` | Bring the hardware up, and offer recovery when one will not connect |
| `hardwareIdle()` | `Hidden`. Whether the session should stop because hardware went Idle; asked every tick. One interface: its mode, every tick. Several: nothing unless `StopOnIdleHardware`, and then at most four times a second |
| `halt()` | Stop a running session from outside the window (a box GUI closed mid-run) through the same dispatch as the Stop control. No-op unless running |
| `SaveDataCallback` | Invoke `FUNCS.SavingFcn` |
| `setStatus(message, nextStep)` | Post to the status bar. Public so behavior GUIs, save functions and selectors can report progress in the session window |
| `UpdateGUIstate` | Refresh every control's enable state for `STATE`. Public because `epsych.SelfTest` drives it to verify that contract |

### Windows, utilities and recording

| Method | Role |
|---|---|
| `OpenCustomizeDialog` | This **machine's** settings: log path and viewer, roster file, add-subject function, the rig's data root, the subject registry. The study's settings live on the roster membership, and the dialog says where they went |
| `OpenSelfTest`, `OpenParameterDebugger`, `OpenMetricsExplorer`, `OpenSessionForReview(datafile)` | The windows on the menus. The metrics explorer reads no hardware and stays available mid-run |
| `LaunchHardwareBenchmark(Sizes=, Repeats=)` | Time one of the committed protocols' interfaces with `hw.benchmarkIO`. Unavailable while RUNNING; while it runs, Run/Preview/Pause are locked and **Stop ends the benchmark**. `benchmarkStatus_(R, label)` (static) words the result for the status bar, worst news first |
| `LaunchUtility(target)` | Open a standalone tool: `"ProtocolDesigner"`, `"TrialDesigner"`, `"BehaviorBuilder"`, `"StimPlayer"`, `"StimInspector"`, `"SpotCheck"`, `"Calibration"`, `"VideoConverter"`. A launch failure goes to the status bar, never thrown |
| `OpenExampleExperiment(exampleName)` | Open an `examples/` walkthrough README |
| `OpenVlcRecorderSetup`, `ToggleVideoLiveView`, `StartVideoRecording_` / `StopVideoRecording_` | The webcam |
| `getVlcRecorder_` | Lazily creates the one [[hw.VlcRecorder|hw.VlcRecorder-Class-Reference]] the session shares, seeded from the `ep_RunExpt_Video` preferences. `CaptionText` is deliberately **not** seeded |
| `videoCaptionText_(recordingFile)` | Resolves the caption template against this session; `""` when captions are off; never throws |
| `configureIntanRecorder_` | Seed `hw.Intan_RHX` interfaces from `PATHS` before they connect 🚧 |
| `DefineDataPath`, `DefineLogPath`, `DefineAddSubject(a)` | Set the corresponding machine setting |
| `AlwaysOnTop(ontop)` | Set the window's always-on-top state; returns the previous one |
| `AssignRuntimeToCommandWindow` | Put `RUNTIME` in the base workspace, for poking at a live session |
| `OpenCurrentErrorLog(useExternalViewer)` | Today's log outside the MATLAB editor |
| `ReportIssue` / `RequestFeature` / `issueReportFields(opts)` / `issueURL(fields, opts)` | The Help menu's GitHub forms; `issueReportFields` is public so a script can compose a report headlessly |
| `version_info`, `verbosity(...)` | Version dialog; set or query `GVerbosity` |

### Static

`getSavedFigurePosition(defaultPosition)`, `defaultFilename(pth, name)`, `videoRecordingFilename(rootDir, dataFilename)` (the `.ts` path that pairs by name with a data file), `issueURL`, `benchmarkStatus_`, `defaultLogViewer()`.

## Defaults that are decisions

- **Constructing `RunExpt` reuses the session window** rather than opening a second one. One session per MATLAB is the model the timer and the hardware assume. A reused window is moved only if it has drifted off every screen, so one placed on a secondary monitor stays there.
- **Closing mid-run stops the session the way Stop does** — `ExptDispatch("Stop")`, with the mode broadcast, timers, video and save — while the window those report to still exists. `delete(rx)` runs the same close sequence without the question (`onCloseRequest(false)`), so a script that deletes the object gets the hardware released. `delete` does not test `isvalid(self)`: it is already false inside a handle's destructor, which is how it once did nothing.
- **A failed hardware connect is not automatically fatal.** `connectInterfaces_` asks `hw.Interface`'s recovery hooks what it may offer — a port picker, a retry, or continuing without the backend. Accepting sets `RunOffline`, which lasts exactly one run.
- **`StopOnIdleHardware` is off** because the idle check never worked on a mixed interface array: `get(heterogeneousArray,'mode')` returns a cell of empties without calling any getter. Turning it on changes when sessions stop, so every backend must report a run state while it runs. The check is deliberately not rate-limited for a single interface, because `hw.Bpod`'s `get.mode` is its byte pump.
- **Video recording starts last, after the behavior GUI is on screen**, because launching VLC stalls MATLAB for about a second and takes the foreground. The first moment of a run is therefore not filmed.
- **A recording's caption names the subject its file is named after.** `{subject}` and `{box}` come from the same first subject the file is named after; `{subjects}` lists every subject. Date and time tokens come from `RUNTIME.StartTime`, so segments from a camera restarted mid-session agree on when the session began. The resolved caption is never remembered, or it would caption the next session with the previous subject.
- **The status bar remembers the last state it announced** (`LastStatusState_`), so a routine `UpdateGUIstate` refresh does not overwrite the more specific message an action just posted.
- **`GetDefaultFuncs` returns literals, not preferences** — `ep_SaveDataFcn`, `ep_GenericGUI`, the four `ep_TimerFcn_*`, `TimerPeriod = 0.01`, and `SubjectRoster.SESSION_FLAG_DEFAULTS`. Only `AddSubjectFcn` still reads a preference (reset to `epsych.DefaultSubject.open` when it no longer resolves). An empty membership field means the **built-in** default.
- **What stayed on Customize describes the machine.** What describes the study moved to the roster's Session Defaults.

## Usage

```matlab
epsych.RunExpt                                  % open the session window
R = epsych.RunExpt("Aversive Detection");       % and assemble from a roster project
epsych.RunExpt("Aversive Detection", Subjects=["M1","M2"], Run=true)
```

The constructor's options are `Subjects`, `Boxes` (NaN auto-assigns), `Protocols` (`''` resolves from protocol memory), `RosterFile`, `Verbosity`, `ReuseExisting`, `CleanupStaleFigures`, `BringToFront`, and `Run` (requires a project). A project launch skips the data-path prompt, since a stamped membership names its data path and a modal would block a headless script.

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
- [[epsych.ParameterDefaults|epsych.ParameterDefaults-Class-Reference]] · [[epsych.SubjectRegistry|epsych.SubjectRegistry-Class-Reference]] · [[epsych.TickStats|epsych.TickStats-Class-Reference]]
- [[epsych.SelfTest Class Reference|epsych.SelfTest-Class-Reference]] · [[epsych.Protocol Class Reference|epsych.Protocol-Class-Reference]]
- [[Running-a-Session]] · [[RunExpt-GUI-Overview]] · [[Trial-Lifecycle]] · [[RunExpt-SelfTest]]
- Repo docs: [RunExpt_GUI_Overview.md](https://github.com/dstolz/epsych2/blob/master/documentation/overviews/RunExpt_GUI_Overview.md), [Runtime_Performance.md](https://github.com/dstolz/epsych2/blob/master/documentation/overviews/Runtime_Performance.md)
