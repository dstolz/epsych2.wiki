# `epsych.ReviewSession` Class Reference

Reopens a finished session in the paradigm's own behavior GUI, with a scrubber: [obj/+epsych/@ReviewSession/ReviewSession.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bepsych/%40ReviewSession/ReviewSession.m).

This page is the class card. For the operator's side, read [[Running-a-Session]]; for why no display component had to change, the repo doc linked at the bottom.

## Table of contents

- [Class diagram](#class-diagram)
- [Properties](#properties)
- [Methods](#methods)
- [How `seek` works](#how-seek-works)
- [Defaults that are decisions](#defaults-that-are-decisions)
- [Usage](#usage)
- [See also](#see-also)

## Class diagram

```mermaid
classDiagram
    direction TB

    class ReviewSession {
        +DataFile
        +Data
        +Snapshot
        +RUNTIME
        +Interfaces
        +GUI
        +Transport
        +Position
        +BehaviorGUIName
        +SubjectIndex
        +NumTrials
        +IsDegraded
        +seek(k, Notify)
        +step(n)
        +jumpToStart()
        +jumpToEnd()
        +play(rate)
        +pause()
        +isPlaying()
        +showTransport()
        +describe()
        +pickFile(startPath)$
        -buildRuntime_()
        -launchGUI_(guiName)
        -load_(datafile, protocolFile)
        -positionBackends_(k)
        -setIdle_()
    }

    class Runtime {
        +ReviewMode
        +EVENTS
        +NOTES
    }

    class Replay {
        +Position
        +IsConnected
        +get_parameter(name)
    }

    class SessionSnapshot {
        +fromInfo(info)$
    }

    class BehaviorGUI {
        +ReviewMode
    }

    class ReviewTransport {
        +the scrubber
    }

    ReviewSession "1" o-- "1" Runtime : offline, ReviewMode true
    ReviewSession "1" o-- "0..*" Replay : Interfaces
    ReviewSession ..> SessionSnapshot : fromInfo normalizes the file
    ReviewSession ..> BehaviorGUI : launches the paradigm's own
    ReviewSession "1" o-- "0..1" ReviewTransport : Transport

    note for ReviewSession "Handle class. Every window it opens anchors it in appdata (epsych_ReviewSession) — load-bearing, since the no-output call ends in clear obj."
```

`ReviewSession`, `Runtime` and `SessionSnapshot` are in `epsych`; `Replay` is `hw.Replay`, `BehaviorGUI` and `ReviewTransport` are in `gui`.

## Properties

| Property | Attributes | Role |
|---|---|---|
| `DataFile` | `SetAccess = private` | The file being reviewed |
| `Data` | `SetAccess = private` | The per-trial records, in chronological order |
| `Snapshot` | `SetAccess = private` | What the file said about the session, normalized through `epsych.SessionSnapshot.fromInfo` |
| `RUNTIME` | `SetAccess = private` | The offline `epsych.Runtime` the GUI is attached to, with `ReviewMode` true |
| `Interfaces` | `SetAccess = private` | The `hw.Replay` array backing the parameters |
| `GUI` | `SetAccess = private` | The behavior GUI object, or `[]` when it returned none |
| `Transport` | `SetAccess = private` | The `gui.ReviewTransport` scrubber, or `[]` |
| `Position` | `SetAccess = private` | The trial being shown; `0` is before the first |
| `BehaviorGUIName`, `SubjectIndex` | `SetAccess = private` | What was launched, and for which subject |
| `NumTrials` | `Dependent` | Trials in the file |
| `IsDegraded` | `Dependent` | True when the file carried no protocol, so there are no controls |

## Methods

| Method | Role |
|---|---|
| `seek(k, Notify=)` | Move to trial k — the whole player, below |
| `step(n)` | Relative seek |
| `jumpToStart()` / `jumpToEnd()` | The ends |
| `play(rate)` / `pause()` / `isPlaying()` | Timed playback, at trials per second |
| `showTransport()` | Reopen the scrubber window after it has been closed |
| `describe()` | A summary of what was loaded |
| `pickFile(startPath)` | **Static.** The file dialog |

## How `seek` works

Three steps, and the order matters:

1. set `Position = k` on every `hw.Replay`, so every parameter read — a `gui.components.Parameter_Monitor` poll, `gui.ParameterDebugger`'s Read, a paradigm hook — reports what the rig held on trial k;
2. build the `TRIALS` struct;
3. notify `NewData` then `NewTrial`, in that order, because that is the order `ep_TimerFcn_RunTime` uses.

The two notifies carry deliberately **different** trials, matching the live meanings. `NewData` describes the trial that just completed (`TrialIndex == k`, `numel(DATA) == k`); `NewTrial` describes the one that would run *next*, so `gui.components.NextTrial` shows the trial that actually followed rather than repeating the one being looked at. At the last trial there is no next, so `NewTrial` repeats trial k rather than inventing one.

## Defaults that are decisions

- **The runtime is a real `epsych.Runtime` with a real `epsych.EventHub`**, not a fake. That is required rather than tidy: `psychophysics.Detection` is not a `psychophysics.Psych` subclass and has no struct-source path — it only knows how to listen to `RUNTIME.EVENTS`.
- **The session is seated before the window is built.** The constructor runs `seek(NumTrials, Notify=false)` *before* launching the GUI, because two components read state at construction rather than waiting for an event: `gui.components.Parameter_Control` seats once and then waits for a `PostSet` a review never fires, so it must seat from the trial the session **ended on**; and `gui.components.NextTrial.seedFromRuntime_` indexes the trial table with `NextTrialID`, which yields zero elements and throws when empty.
- **The interfaces go `Standby → Idle` only AFTER `build` returns.** `mode` is `AbortSet`, so a control built at `Idle` would never see the transition and would never grey itself out.
- **`RUNTIME.ReviewMode` suppresses the one-shot dispatch in `set.TRIALS`**, which would otherwise write every parameter through `set.Value` — clamping, re-evaluating expressions, re-randomising the very numbers being reviewed — and fire the hardware triggers.
- **Monitors and the debugger follow the scrubber; the controls deliberately do not.** The controls show what the rig was set to when the session finished — not something a review may change.
- **Every window a review opens anchors it in appdata** (`epsych_ReviewSession`). This is load-bearing, not tidiness: the no-output call `epsych.ReviewSession(file)` ends in `clear obj`, and an unanchored handle object is deleted the instant the constructor returns — closing the very windows it just opened. It survived by accident only while a transport happened to be open.
- **A file with no snapshot still opens.** `gui.BehaviorGUI.addControl` already skips parameters it cannot resolve, so the data displays work and the controls are simply absent. `IsDegraded` says so, and so does the window title; `Protocol=` supplies the `.eprot` and gets the controls back.
- **A GUI that DRIVES the rig must stand down on `gui.BehaviorGUI.ReviewMode` itself.** The base class cannot tell a display from a contingency, so a paradigm running its own timer and handing trials back has to check the flag.
- **It never touches the running session**, which is why the menu item and the toolbar tool stay enabled during a run.

## Usage

```matlab
epsych.ReviewSession                        % pick a file
R = epsych.ReviewSession('session.mat');    % opens at the last trial
R.seek(42);
R.step(-1);
R.play(4);                                  % 4 trials per second
R.pause();
```

Supplying a protocol for a file that predates the snapshot:

```matlab
R = epsych.ReviewSession('old_session.mat', Protocol="MyProtocol.eprot");
R.IsDegraded    % now false — the controls are back
```

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[epsych.SessionSnapshot Class Reference|epsych.SessionSnapshot-Class-Reference]] — what a file has to carry
- [[hw.Replay Class Reference|hw.Replay-Class-Reference]] — the read-only backend
- [[gui.ReviewTransport Class Reference|gui.ReviewTransport-Class-Reference]] — the scrubber
- [[epsych.Runtime Class Reference|epsych.Runtime-Class-Reference]] · [[epsych.EventHub Class Reference|epsych.EventHub-Class-Reference]]
- [[Running-a-Session]] · [[Data-and-Save-Functions]]
- Repo doc: [epsych_ReviewSession.md](https://github.com/dstolz/epsych2/blob/master/documentation/epsych/epsych_ReviewSession.md)
