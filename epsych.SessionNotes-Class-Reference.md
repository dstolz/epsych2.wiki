# `epsych.SessionNotes` Class Reference

The operator's typed notes for one session, and the one place they live: [obj/+epsych/@SessionNotes/SessionNotes.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bepsych/%40SessionNotes/SessionNotes.m).

This page is the class card. For the operator's side — the pad on the behavior GUI — read the `gui.components.Notes` entry in [[Behavior-GUI-Components]]; for where the notes end up in a file, [[Data-and-Save-Functions]]; for the long-form rationale, the repo doc linked at the bottom.

## Class diagram

```mermaid
classDiagram
    direction LR

    class SessionNotes {
        +Records
        +Text
        +IsEdited
        +RUNTIME
        +JOURNAL_RECORD$
        +add(text, Subject, Trial, Time)
        +setText(text)
        +clear()
        +forSubject(subjectIdx)
        +render(TimeStamp, Subject)
        +currentTrial(subjectIdx)
        +log(RUNTIME, text, varargin)$
        +emptyRecords()$
        +fromSnapshot(snapshot)$
        +formatRecord(rec, stamp)$
        +formatElapsed(secs)$
        +joinLines(value)$
        +parseText(text)$
        -changed_()
        -journal_()
        -elapsedSeconds_(when)
    }

    class Runtime {
        +NOTES
        +TRIALS
        +StartTime
    }

    class Notes {
        +view over the store
    }

    class SessionSnapshot {
        +withNotes(snapshot, notes, subjectIdx)$
        +forSubject(RUNTIME, i)$
    }

    class TrialJournal {
        +append the whole log per commit
    }

    class Parameter_Update {
        +commit paths
    }

    class Parameter_Control {
        +autoCommit edits
    }

    class PhaseSelector {
        +load and save
    }

    Runtime "1" o-- "1" SessionNotes : RUNTIME.NOTES
    SessionNotes --> Runtime : back-reference, Transient
    Notes "0..*" --> "1" SessionNotes : views, listens to NotesChanged
    SessionSnapshot ..> SessionNotes : forSubject folds into Info
    SessionNotes ..> TrialJournal : one record named notes
    Parameter_Update ..> SessionNotes : SessionNotes.log
    Parameter_Control ..> SessionNotes : SessionNotes.log
    PhaseSelector ..> SessionNotes : SessionNotes.log

    note for SessionNotes "Handle class, one per session. Every commit does two things beyond storing: it rewrites the whole log into each subject's journal, and it fires NotesChanged so every view re-renders."
```

`SessionNotes`, `Runtime`, `SessionSnapshot` and `TrialJournal` are in the `epsych` package; `Notes`, `Parameter_Update`, `Parameter_Control` and `PhaseSelector` are in `gui`. The diagram drops the prefixes.

## Properties

| Property | Attributes | Role |
|---|---|---|
| `Records` | `SetAccess = private` | Struct array, one element per note: `Trial`, `Time`, `Elapsed`, `Subject`, `Text` |
| `Text` | `SetAccess = private`, char | The log as the operator last left it. `''` until the log is hand-edited |
| `IsEdited` | `SetAccess = private`, logical | True once `setText` has been called — which of `Records` and `Text` is the operator's own |
| `RUNTIME` | `Transient` | Back-reference to the session, for the trial number, the elapsed clock, and the journals. `Transient` because a saved store must not drag a runtime, its hardware, and its timer into a MAT file |
| `JOURNAL_RECORD` | `Constant` = `'notes'` | The one journal record name the whole log is rewritten under |

The back-reference is what makes `add` a one-argument call: a paradigm callback or a script holding only the store still produces a correctly stamped note.

## Methods

| Method | Role |
|---|---|
| `add(text, Subject=, Trial=, Time=)` | Commit one note and return the record stored. Blank text is ignored — an operator who taps `Enter` in an empty field meant nothing by it. Multi-line text becomes **one** record with its newlines flattened to spaces, because a record is one line by contract and a stamp belongs to a line. `Trial` and `Time` override the stamps; by default they are the current trial and now |
| `setText(text)` | Replace the log with hand-edited text. Stores it verbatim, re-parses `Records` from it, and sets `IsEdited` |
| `clear()` | Discard every note, and the edited text with it |
| `forSubject(subjectIdx)` | The records that belong in one subject's data file: the notes tagged with that subject, **plus** every session-wide (`Subject == 0`) note. With `0`, or no index, every record |
| `render(TimeStamp=, Subject=)` | The log as a cellstr, one line per note. Once the text has been hand-edited it is returned as it stands — the operator's version *is* the log — and `TimeStamp` then describes only how later notes are stamped |
| `currentTrial(subjectIdx)` | Completed trials for one subject, or the **furthest along any subject is** for a session-wide note on a multi-box rig. Zero before the first trial completes, and zero with no runtime at all |
| `log(RUNTIME, text, ...)` | Static. The entry point for **automatic** session-record entries — a parameter commit, a phase load. `RUNTIME` may be an `epsych.Runtime`, a store directly, or a legacy struct carrying a `NOTES` field. With values after `text` it is a printf format string, matching `vprintf`'s format policy. **Never throws**, and records nothing when there is no live store or the runtime is in `ReviewMode` |
| `emptyRecords()` | Static. The empty struct array with the right fields, so an empty store has the same shape as a full one |
| `fromSnapshot(snapshot)` | Static. Rebuilds a store from a saved file's `Info`, for `epsych.ReviewSession`. A file that predates notes yields an **empty store rather than an error** |
| `formatRecord(rec, stamp)` | Static. One record as a stamped line |
| `formatElapsed(secs)` | Static. Seconds as `HH:MM:SS`, or `--:--:--` when the session had not started |
| `joinLines(value)` | Static. Flattens multi-line input to one line |
| `parseText(text)` | Static. Records back out of hand-edited text |

## Events

| Event | Fired by |
|---|---|
| `NotesChanged` | Any `add`, `setText`, or `clear` |

This is the whole synchronisation mechanism: any number of `gui.components.Notes` views — an embedded panel, its pop-out, a second GUI — listen and re-render, so all of them show one log without any of them owning it.

## Stamp formats

`render`'s `TimeStamp` picks how the trial stamp is decorated:

| Value | Line |
|---|---|
| `"elapsed"` (default) | `[T042 00:17:05] ear plug slipped` — time since the session started |
| `"clock"` | `[T042 09:31:07] ear plug slipped` — wall clock |
| `"none"` | `[T042] ear plug slipped` |

## Automatic session-record entries

The store does not only hold what the operator types. The stock commit paths record what the operator changed through the never-throwing static `epsych.SessionNotes.log`, so those actions are in every data file whether or not the behavior GUI shows a `gui.components.Notes` component:

| Action | Recorded by | Entry |
|---|---|---|
| Update Parameters commit (immediate) | `gui.components.Parameter_Update` | `Updated StimDelay: 1000 -> 1500` — one per changed parameter |
| Update Parameters commit (deferred) | `gui.components.Parameter_Update` | `Staged StimDelay = 1500 for the next trial` |
| autoCommit control edit | `gui.components.Parameter_Control` | `Updated Depth.Min: 5 -> 10` — the bound property is named when it is not `Value` |
| `StimType` selection | `gui.components.Parameter_Control` | `Updated Stim: stimgen.Tone` |
| Phase load / save | `gui.components.PhaseSelector` | `Loaded phase "Stage2"; updated: Depth, P_Catch` · `Saved phase "Stage2"` |
| Debugger hand-write | `gui.ParameterDebugger` | `Parameter Debugger wrote StimDelay = 1200` |

Deliberately *not* recorded: automatic per-trial writes (a staircase stepping a parameter, the dispatcher re-applying the trial table — the paradigm running, already in the trial record), `addButton` toggles and triggers, and a commit of the value the parameter already held.

**No call site reads the parameter back to build its note.** `hw.Parameter.get.Value` is a device round trip that rethrows whatever the backend throws, so a read the commit was not already making would let the record of a successful write fail the write that had already landed. Every entry is built from values the caller already holds, which means an entry names the value **requested** — what the device holds after clamping, an `Expression`, or `isRandom` is the trial record's job.

## Defaults that are decisions

- **The trial number, not just a timestamp.** A wall clock has to be reconciled against the session's own start before it means anything; the trial index is already the axis the data is on. The clock is carried in the record regardless, so choosing `"elapsed"` loses nothing.
- **`Subject = 0` — session-wide — is the default.** There is one behavior GUI per session, not one per subject, so one log is what an operator is actually keeping. `Subject = i` is for a multi-box rig where a remark is about one animal rather than the room, and such a note is filtered into that subject's file alone.
- **A note before the first trial is trial 0**, and its elapsed time renders `--:--:--` rather than `00:00:00` when the session has not started. Both are true statements about a note typed during setup.
- **Hand-edited text wins.** An operator who turns on *Editable* and fixes a line meant the fix. A line whose stamp is gone parses with `Trial = NaN` rather than being dropped, because discarding what someone deliberately typed is the worse failure — and `IsEdited` (`Info.NotesEdited` in the file) is what tells a later reader which version is theirs.
- **The whole log is rewritten per journal record.** Notes are typed at human rates and run to a few hundred bytes; rewriting them costs nothing next to the certainty of never having to stitch fragments together after a crash. The journal reader resolves records last-wins, so the recovery file always holds the newest complete log.
- **`fromSnapshot` leaves the store unbound to a runtime.** A review has no journal to write to and no trial count to stamp with; `gui.components.Notes` refuses new notes in a review anyway.
- **Nothing throws.** `currentTrial` logs and returns 0 rather than failing, and the static `log` swallows everything at verbosity 3, because a note must never be the thing that takes a session down — least of all the note recording a write that already landed.
- **`log` no-ops in a review.** What a review shows is the log the file was saved with; replaying a commit must not append to it.

## Where the notes end up

Two channels, and neither costs a saving function an edit:

1. **`Info`, at save time.** `epsych.SessionSnapshot.withNotes` — called by `forSubject`, **not** by `capture`, since notes are typed long after the start-of-session snapshot is frozen — folds `Notes`, `NotesText`, and `NotesEdited` into the `Info` variable every saving function already writes.
2. **The journal, at commit time.** One record named `notes`, rewritten in full on every change.

## Usage

```matlab
RUNTIME.NOTES.add('animal off task');                 % stamped with the current trial
RUNTIME.NOTES.add('box 2 lever sticking', Subject=2); % into subject 2's file only

recs  = RUNTIME.NOTES.forSubject(1);                  % what subject 1's file will carry
lines = RUNTIME.NOTES.render(TimeStamp="clock");
```

From a commit path, where the record of the action must not be able to break the action:

```matlab
epsych.SessionNotes.log(RUNTIME, 'Updated %s: %s -> %s', name, oldStr, newStr);
```

Reading them back out of a saved file:

```matlab
S = load('MOUSE_2026_08_21.mat');
{S.Info.Notes.Text}'            % what was typed
[S.Info.Notes.Trial]            % the trial each was typed on
S.Info.NotesEdited              % true if the operator rewrote the log by hand
```

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[Behavior-GUI-Components]] — `gui.components.Notes`, the operator-facing end of this store
- [[Data-and-Save-Functions]] — the `Info` fields the notes arrive in, and the journal
- [[Running-a-Session]] — notes during a run, and in an offline review
- Repo doc: [gui_Notes.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/gui_Notes.md)
