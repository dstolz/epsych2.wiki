# Runtime and Events

This page covers `epsych.Runtime` — the central state container of a running session — the `PRGMSTATE` program state machine, the timer callback chain, and the `epsych.EventHub` event system. It is for programmers writing GUIs, analysis tools, or paradigm code that must interact with a live session.

Sources: [`obj/+epsych/@Runtime/`](https://github.com/dstolz/epsych2/tree/master/obj/+epsych/@Runtime), [`obj/+epsych/@EventHub/EventHub.m`](https://github.com/dstolz/epsych2/blob/master/obj/+epsych/@EventHub/EventHub.m), [`obj/PRGMSTATE.m`](https://github.com/dstolz/epsych2/blob/master/obj/PRGMSTATE.m), [`runtime/timerfcns/`](https://github.com/dstolz/epsych2/tree/master/runtime/timerfcns), and the reference docs [epsych_Runtime.md](https://github.com/dstolz/epsych2/blob/master/documentation/epsych/epsych_Runtime.md) and [Event_Notifications.md](https://github.com/dstolz/epsych2/blob/master/documentation/epsych/Event_Notifications.md).

## Table of contents

- [epsych.Runtime: the state container](#epsychruntime-the-state-container)
- [Program state machine (PRGMSTATE)](#program-state-machine-prgmstate)
- [The timer callback chain](#the-timer-callback-chain)
- [epsych.EventHub: the event broadcaster](#epsycheventhub-the-event-broadcaster)
  - [Subscribing](#subscribing)
  - [The hub is publicly notifiable, and that is load-bearing](#the-hub-is-publicly-notifiable-and-that-is-load-bearing)
- [Runtime helper APIs](#runtime-helper-apis)
- [Related pages](#related-pages)

## epsych.Runtime: the state container

`epsych.RunExpt` creates a fresh `epsych.Runtime` on each Run/Preview and hands it to every timer callback, GUI, and analysis object. It is a `handle & dynamicprops` class, so workflows can attach extra properties at runtime (e.g. `readParameters` adds a `Phase` property logging which phase files were loaded).

| Property | Meaning |
|---|---|
| `Interfaces` | `hw.Interface` array **borrowed** from the protocol. The setter connects any disconnected interface (asserting on failure) and sets each interface's `Runtime` back-reference. |
| `TRIALS` | Per-subject struct array of trial state (see [[Trial-Lifecycle]]). The *first* assignment resolves `TRIGGERS`, dispatches trial #1 for each subject, caches `P`, and records `StartTime`; later assignments (mid-run syncs) deliberately do not re-trigger hardware. |
| `TRIGGERS` | Per-subject cached handles to the three required trigger parameters (`NewTrial`, `ResetTrig`, `TrialComplete`; see `Runtime.REQUIRED_TRIGGERS`). |
| `P` | Cached struct of all parameters keyed by `validName`, populated when `TRIALS` is first set. GUI components read this instead of repeating lookups. |
| `EVENTS` | The `epsych.EventHub` event broadcaster (below). |
| `TIMER` | The MATLAB `PsychTimer` object. |
| `NSubjects` | Read-only; derived from `length(TRIALS)`. |
| `isTest` | True for Preview runs; recorded into every trial's data. |
| `DataFile`, `TempDataDir`, `DefaultDataPath`, `SessionDataFilename` | Crash-recovery file paths, default data directory, and per-subject filenames reserved before the run (so the save function and video recorder agree on one name). |
| `StartTime` | Session start `datetime`. |

> ⚠️ **The Runtime borrows its interfaces — it does not own them.** `Runtime.delete` tears down only the timer. On Stop the interfaces go to Idle but stay connected so the next run reuses the connection (TDT RPcoX/zBus cannot survive a delete/recreate mid-session); hardware is released when the RunExpt window closes.

> 🔑 **The first assignment to `TRIALS` is the one that does the work.** It resolves `TRIGGERS`, caches `P`, records `StartTime`, and dispatches trial #1 for every subject. Later assignments are mid-run syncs and deliberately do *not* re-trigger hardware.

Three of these properties were renamed in August 2026 and keep hidden aliases, so
paradigm code living outside the repository still works:

| Old name | Now | Note |
|---|---|---|
| `RUNTIME.HELPER` | `RUNTIME.EVENTS` | The class renamed too: `epsych.Helper` → `epsych.EventHub` |
| `RUNTIME.CORE` | `RUNTIME.TRIGGERS` | ALL-CAPS `CORE` read like a constant; it caches the `REQUIRED_TRIGGERS` handles |
| `RUNTIME.dfltDataPath` | `RUNTIME.DefaultDataPath` | Matches the `DefaultDataPath` project field that feeds it |

The aliases forward silently, without a deprecation warning, because a timer
function reads them every tick. Two things they cannot cover: `isa(x,
'epsych.Helper')` is false now, and `Runtime.resolveCoreParameters` was renamed to
`resolveTriggerParameters` with no alias at all.

**Ownership:** the Runtime borrows interfaces from `epsych.Protocol`; `Runtime.delete` tears down only the timer. On Stop the interfaces go to Idle but stay connected so the next run reuses the connection (TDT RPcoX/zBus cannot survive a delete/recreate mid-session). Hardware is released when the RunExpt window closes.

## Program state machine (PRGMSTATE)

Session state is the top-level `PRGMSTATE` enumeration (an `int32` subclass, *not* in the `epsych` package): `ERROR(-1)`, `NOCONFIG(0)`, `CONFIGLOADED(1)`, `STOP(2)`, `READY(3)`, `RUNNING(4)`, `POSTRUN(5)`. It provides `fromString`/`asString` converters and `isTerminal` (true for `ERROR`, `STOP`, `POSTRUN`).

```mermaid
stateDiagram-v2
    [*] --> NOCONFIG
    NOCONFIG --> CONFIGLOADED : config loaded
    CONFIGLOADED --> READY : subjects + protocols valid
    READY --> RUNNING : Run / Preview
    RUNNING --> POSTRUN : trial loop ends
    POSTRUN --> STOP : data saved
    NOCONFIG --> ERROR
    CONFIGLOADED --> ERROR
    READY --> ERROR
    RUNNING --> ERROR
    POSTRUN --> ERROR
```

`ERROR` is reachable from any state. Note this is *session* state, distinct from the hardware/run mode (`hw.DeviceState`: Record, Preview, Pause, Stop, Idle) broadcast via `ModeChange`.

> ⚠️ **`PRGMSTATE` and `hw.DeviceState` are two different state machines.** `PRGMSTATE` is the *session*'s state (what the GUI enables); `hw.DeviceState` is the *hardware*'s run mode, and it is the one `ModeChange` carries. Code that switches on `event.NewMode` is reading the second, never the first.

## The timer callback chain

`RunExpt.CreateTimer` builds a single MATLAB timer named `PsychTimer` (`ExecutionMode='fixedSpacing'`, `BusyMode='drop'`, default `Period` 0.01 s — configurable via `FUNCS.TimerPeriod`). Its Start/Timer/Error/Stop callbacks dispatch through `RunExpt.FUNCS.TIMERfcn`, so the actual functions are **configurable per session** via the RunExpt Customize dialog and persisted as MATLAB prefs (`ep_RunExpt_TIMER`). Defaults:

| Slot | Default | Role |
|---|---|---|
| `TIMERfcn.Start` | [`ep_TimerFcn_Start`](https://github.com/dstolz/epsych2/blob/master/runtime/timerfcns/ep_TimerFcn_Start.m) | Called once with `(RUNTIME, CONFIG)`: builds `RUNTIME.TRIALS` from each subject's compiled protocol, creates the trial selector, creates the crash-recovery `.mat` file, selects trial #1. Assigning `TRIALS` then resolves `TRIGGERS` and dispatches the first trial. |
| `TIMERfcn.RunTime` | [`ep_TimerFcn_RunTime`](https://github.com/dstolz/epsych2/blob/master/runtime/timerfcns/ep_TimerFcn_RunTime.m) | Called with `(RUNTIME)` every tick: polls `TRIGGERS(i).TrialComplete.Value`, collects data, appends to the recovery file, notifies the selector, fires `NewData`, selects the next trial, calls `dispatchNextTrial`. |
| `TIMERfcn.Stop` | [`ep_TimerFcn_Stop`](https://github.com/dstolz/epsych2/blob/master/runtime/timerfcns/ep_TimerFcn_Stop.m) | Sets all interfaces to `hw.DeviceState.Idle`, broadcasts `ModeChange(Idle)`, deletes `RUNTIME.EVENTS`, flushes the logger. |
| `TIMERfcn.Error` | [`ep_TimerFcn_Error`](https://github.com/dstolz/epsych2/blob/master/runtime/timerfcns/ep_TimerFcn_Error.m) | Logs `RUNTIME.ERROR`, stops and deletes all timers, flushes the logger, rethrows. |

A paradigm can substitute any of these with its own function of the same signature; keep the `RUNTIME` in/out contract intact.

## epsych.EventHub: the event broadcaster

[`epsych.EventHub`](https://github.com/dstolz/epsych2/blob/master/obj/+epsych/@EventHub/EventHub.m) is a minimal `handle` class declaring three public events — the only public custom EPsych events in the codebase:

| Event | Payload | Fired when | Emit site |
|---|---|---|---|
| `NewData` | `epsych.TrialsData` | A trial completed and `TRIALS(i).DATA` was updated and appended to disk | `ep_TimerFcn_RunTime` |
| `NewTrial` | `epsych.TrialsData` | The next trial's parameters were written and the new-trial trigger fired | `Runtime.dispatchNextTrial` (once per subject at start, then after every completed trial) |
| `ModeChange` | `epsych.eventModeChange` | Run mode changed (Record/Preview at start, Pause/Stop from the operator, Idle at teardown) | `RunExpt.PsychTimerStart`, `RunExpt.ExptDispatch`, `ep_TimerFcn_Stop` |

Payload classes:

- [`epsych.TrialsData`](https://github.com/dstolz/epsych2/blob/master/obj/+epsych/TrialsData.m) — properties `Data` (the full `TRIALS(i)` struct for that subject/box), `Subject`, `BoxID`.
- [`epsych.eventModeChange`](https://github.com/dstolz/epsych2/blob/master/obj/+epsych/eventModeChange.m) — property `NewMode`, a `hw.DeviceState`.

### Subscribing

```matlab
hl(1) = addlistener(RUNTIME.EVENTS, 'NewData', @(src,evt) onNewData(src,evt));
hl(2) = addlistener(RUNTIME.EVENTS, 'ModeChange', @(src,evt) onModeChange(src,evt));

function onNewData(~, evt)
    T = evt.Data;   % full TRIALS struct: DATA, NextTrialID, TrialIndex, ...
    fprintf('Box %d has %d completed trials\n', evt.BoxID, numel(T.DATA));
end

function onModeChange(~, evt)
    if evt.NewMode == hw.DeviceState.Stop
        % disable controls, tidy up
    end
end
```

Two rules for listeners:

1. `RUNTIME.EVENTS` is **deleted by `ep_TimerFcn_Stop`** — tolerate the source disappearing and clean listeners up in your GUI's destructor. `gui.BehaviorGUI` subclasses get this wiring for free ([[Building-a-Behavior-GUI]]).
2. If you need *derived* behavioral metrics rather than raw trial storage, subscribe to a psychophysics object's own `Helper.NewData` instead: `psychophysics.Psych` subclasses listen to the runtime, recompute, then rebroadcast `NewData` on a local helper ([[Psychophysics-Framework]]).

> ⚠️ **`ep_TimerFcn_Stop` deletes `RUNTIME.EVENTS`.** Any listener you added must tolerate its source disappearing, and must be cleaned up in your own destructor. `gui.BehaviorGUI` subclasses get that wiring for free — hand-rolled `addlistener` calls do not.

> 🔑 **Subscribe to the psychophysics object, not the runtime, for derived metrics.** `psychophysics` classes listen to the runtime, recompute, then rebroadcast `NewData` on their own `Helper` — so a display fed from there always renders processed results rather than a half-updated state.

### The hub is publicly notifiable, and that is load-bearing

`EventHub` declares its events `NotifyAccess = 'public'`, so anything holding the hub can fire a real `NewData` / `NewTrial` / `ModeChange` into it. No consumer can tell the difference, and none needs a replay code path.

That is what [[offline session review|Running-a-Session]] is built on. `epsych.ReviewSession` constructs a **real** `epsych.Runtime` with a real hub — required rather than tidy, since `psychophysics.Detection` is not a `Psych` subclass and has no struct-source path; it only knows how to listen to `RUNTIME.EVENTS`.

Two existing conventions make it work with no display component modified:

- **Consumers recompute from the whole array.** `psychophysics.Psych.update_data` assigns `obj.DATA = event.Data.DATA` and recomputes from scratch, and `gui.components.ParameterScatter`, `gui.components.History`, and `gui.components.SessionPerformance` do the equivalent. So **one notify carrying `Data(1:k)` is worth k notifies**, and seeking *backward* costs exactly what seeking forward costs — no replay-from-the-start, no per-component reset to maintain.
- **Controls already stand down.** `gui.components.Parameter_Control` greys out on an interface `mode` of `Idle`, so a review that moves its backends to `Idle` disables every control without asking.

The consequence for a **paradigm author**: a GUI that only *displays* needs to do nothing to be reviewable. A GUI that **drives** the rig — a reward button, a training-mode toggle — must stand down on `gui.BehaviorGUI.ReviewMode`, because the base class cannot tell a display from a contingency.

## Runtime helper APIs

All verified in [`obj/+epsych/@Runtime/`](https://github.com/dstolz/epsych2/tree/master/obj/+epsych/@Runtime):

```matlab
% Every parameter across every interface; Access default is 'Read', pass 'All' for none
P = RUNTIME.all_parameters(Access='All', asStruct=true);           % struct by validName
d = RUNTIME.all_parameters(Access='Read', asStruct=true, valueOnly=true); % value snapshot

% Resolve names ('Param' or 'Module.Param') to hw.Parameter handles, order-preserving
p = RUNTIME.find_parameter('Depth');
p = RUNTIME.find_parameter('x_TrialComplete_1', includeInvisible=true, ...
        includeTriggers=true, silenceParameterNotFound=true);      % safe optional probe

% Parameters whose property satisfies a test function
P = RUNTIME.filter_parameters('Name', 'Stim', @contains);

% Sync writable TRIALS.trials columns from live parameter values (GUI edits, phase loads)
RUNTIME.updateTrialsFromParameters(RUNTIME.all_parameters(Access='All'));

% Phase / parameter persistence — a phase file is a protocol file
RUNTIME.writeParametersProtocol('phase_A.eprot');
P = RUNTIME.readParameters('phase_A.eprot');   % logs into dynamic RUNTIME.Phase

% JSON phases also load; readParametersJSON forwards to readParameters
epsych.Runtime.createTemplateJSON('template.json');
```

`resolveTriggerParameters(subjectIdx)` locates the mandatory triggers by the naming pattern `x_<Trigger>_<BoxID>` (e.g. `x_TrialComplete_1`) and errors immediately if one is missing — every protocol run through the standard timer functions must define all three. `dispatchNextTrial(subjectIdx)` fires `ResetTrig`, writes the selected trial row's values in expression-dependency order (only parameters with `Access ~= 'Read'` and `UpdateEveryTrial = true`), fires `NewTrial` on hardware, then broadcasts the `NewTrial` event — full walkthrough in [[Trial-Lifecycle]].

> ⚠️ **Every protocol must define all three `x_<Trigger>_<BoxID>` parameters.** `resolveTriggerParameters` errors immediately if `NewTrial`, `ResetTrig`, or `TrialComplete` is missing for a subject's box — and it does so inside the timer's start callback, which is why the Self-Test checks for them first.

For interactive debugging, RunExpt's **Help → Assign RUNTIME to Command Window** puts the live object in the base workspace.

## Related pages

- [[Trial-Lifecycle]] — how the Runtime drives a session trial by trial
- [[Protocol-Internals]] — where `Interfaces` and the compiled trial table come from
- [[Hardware-Abstraction-Layer]] — the `hw.Interface` / `hw.Parameter` API underneath
- [[Building-a-Behavior-GUI]] and [[Psychophysics-Framework]] — the main event consumers
