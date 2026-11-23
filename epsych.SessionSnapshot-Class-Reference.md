# `epsych.SessionSnapshot` Class Reference

The description of a session that a saved data file has to carry for the session to be reviewable later: [obj/+epsych/@SessionSnapshot/SessionSnapshot.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bepsych/%40SessionSnapshot/SessionSnapshot.m).

This page is the class card. For writing it from a saving function, read [[Data-and-Save-Functions]]; for the review it enables, [[Running-a-Session]] and the repo doc linked at the bottom.

## Class diagram

```mermaid
classDiagram
    direction LR

    class SessionSnapshot {
        +FORMAT_VERSION$
        +forSubject(RUNTIME, subjectIdx)$
        +capture(RUNTIME, subjectIdx, trialsStruct)$
        +withNotes(S, RUNTIME, subjectIdx)$
        +fromInfo(info, Quiet)$
        +isSnapshot(info)$
        -SessionSnapshot()
    }

    class Runtime {
        +TRIALS
        +NOTES
        +Protocol
    }

    class ReviewSession {
        +Snapshot
    }

    class Replay {
        +Position
        +get_parameter(name)
    }

    class SessionNotes {
        +fromSnapshot(snapshot)$
    }

    class SessionFiles {
        +summarize(file)$
    }

    Runtime <.. SessionSnapshot : capture reads
    SessionSnapshot ..> ReviewSession : fromInfo rebuilds a review from
    ReviewSession ..> Replay : one per serialized interface
    SessionSnapshot ..> SessionNotes : withNotes folds the log in
    SessionFiles ..> SessionSnapshot : fromInfo Quiet per file

    note for SessionSnapshot "Not instantiable — the private constructor makes it a static namespace. Its product is a PLAIN STRUCT: no handles, no hardware, nothing needing a live session to load."
```

`SessionSnapshot`, `Runtime`, `ReviewSession`, `SessionNotes` and `SessionFiles` are in the `epsych` package and `Replay` is `hw.Replay`; the diagram drops the prefixes.

## What problem it solves

A saved `.mat` holds `Data`: one struct per trial, fields named after the parameters that were recorded. That is enough to **re-plot** behaviour, and the `examples/*/explore_*_data.m` scripts do exactly that.

It is not enough to **reopen the paradigm's own behavior GUI**, because a `build()` method asks for parameters by name and nothing in `Data` says what those parameters were — their type, units, bounds, design-time levels, or which module they belonged to. Neither is the compiled trial table there, so nothing can say what the next trial *would* have been.

## The snapshot struct

| Field | Holds |
|---|---|
| `FormatVersion` | `FORMAT_VERSION`, the discriminator `fromInfo` reads |
| `EPsychMeta` | `EPsychInfo().meta` — the toolbox version and commit that ran the session |
| `Subject`, `BoxID`, `isTest`, `DataFilename` | Which animal, which box, whether it was a test run, where it was written |
| `SessionUID` | The per-subject, per-Run identifier `epsych.RunExpt` mints beside the reserved filename (`RUNTIME.SessionUID(i)`); `''` for a scripted runtime that minted none, and for a file that predates it |
| `StartTime` | Session start |
| `SelectorClass` | The trial selector's class name |
| `Protocol` | The serialized protocol (`epsych.Protocol.toStruct`), **with buffer contents blanked** |
| `TrialTable`, `WriteParams`, `WriteParamIdx` | The compiled trial table and the column map that names its columns |
| `RecordBuffers`, `RecordStimulusSettings` | Which of `epsych.Runtime`'s trial-record settings the session ran under — whether a buffer has a field in `Data` at all, and whether a stimulus is recorded as a settings struct or as the live object. A file that predates the fields reads `true`/`false`, which is what every session recorded before they existed |
| `Notes`, `NotesText`, `NotesEdited` | The operator's [[session notes|epsych.SessionNotes-Class-Reference]] — folded in by `withNotes` |

## Methods

Every method is static; the private constructor makes the class a namespace rather than something to instantiate.

| Method | Role |
|---|---|
| `forSubject(RUNTIME, subjectIdx)` | **The one a saving function should call.** Normally a field read — `ep_TimerFcn_Start` captured the snapshot at session start — falling back to `capture` for a scripted session that filled `TRIALS` itself. It also folds in the notes |
| `capture(RUNTIME, subjectIdx, trialsStruct=[])` | Build the snapshot for one subject of a live runtime. `trialsStruct` describes a `TRIALS` element the caller holds but has not assigned yet — `ep_TimerFcn_Start` builds the whole array locally and assigns it last, because assigning it is what dispatches the first trial |
| `withNotes(S, RUNTIME, subjectIdx)` | Fold the notes into a snapshot. A custom saving function that builds its own snapshot with `capture` should call it too |
| `fromInfo(info, Quiet=false)` | Normalize whatever a file carries as `Info` into a snapshot, reporting what it could not supply rather than guessing. `Quiet=true` drops the debug line a legacy file otherwise logs — for a caller reading many files at once ([[epsych.SessionFiles|epsych.SessionFiles-Class-Reference]]), where one line per file would bury the log |
| `isSnapshot(info)` | Whether a struct is a snapshot rather than legacy metadata |

## Defaults that are decisions

- **`forSubject` never throws.** A file with no usable `Info` reviews as a legacy file, which is what it is; losing the session over describing it would be the worse trade. A protocol that cannot be serialized logs and is omitted — the review then shows the data displays and no controls, because `gui.BehaviorGUI.addControl` already skips parameters it cannot resolve.
- **`withNotes` is called by `forSubject`, not by `capture`.** Notes are typed long after the start-of-session snapshot is frozen, so folding them in at capture time would save an empty log.
- **Buffer contents are blanked** (`Buffer`, `Coefficient Buffer`) while the metadata is kept. `toStruct` serializes both `Values` and `Value`, and one 131072-sample calibration buffer measured **245× the whole rest of a protocol** — 16 MB into every session `.mat` and every `.epj` info record. Nothing a review can show is lost, which is why `gui.ParameterDebugger` already refuses to read those two types.
- **The trial table is the one the session STARTED with.** A mid-session recompile outdates it, and that is the intended answer: a review of a recompiled session should say what it began as rather than show a table only the last few trials ran against.
- **`FORMAT_VERSION` is bumped only when an existing field changes meaning.** Adding a field is additive — `fromInfo` fills in what an older file does not carry — so **a reader must treat every absent field as "this session did not record it" rather than as a corrupt file**.
- **`fromInfo` accepts the shapes that predate the class**: a flat `EPsychInfo.meta` struct (what `cl_SaveDataFcn` used to write as `Info`), the older recovery `info` record, and no `Info` at all.
- **Captured at session start, and into two places** — `RUNTIME.TRIALS(i).SessionInfo` for the saving function, and the crash-recovery file's `info` record — so a session that ended in a crash and was rebuilt by `epsych.TrialJournal.recover` is just as reviewable as one that saved normally.

## Usage

In any saving function, one line:

```matlab
Data = RUNTIME.TRIALS(i).DATA;
Info = epsych.SessionSnapshot.forSubject(RUNTIME, i);   % <- this one
save(fileloc, 'Data', 'Info')
```

Reading one back:

```matlab
S    = load('MOUSE_2026_08_21.mat');
snap = epsych.SessionSnapshot.fromInfo(S.Info);
snap.SelectorClass
{snap.Notes.Text}'
```

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[epsych.ReviewSession Class Reference|epsych.ReviewSession-Class-Reference]] — what reads it
- [[epsych.TrialJournal Class Reference|epsych.TrialJournal-Class-Reference]] — the `info` record it is written into
- [[epsych.SessionFiles Class Reference|epsych.SessionFiles-Class-Reference]] — reads it from every file it lists
- [[epsych.SessionNotes Class Reference|epsych.SessionNotes-Class-Reference]] · [[hw.Replay Class Reference|hw.Replay-Class-Reference]]
- [[Data-and-Save-Functions]] · [[Running-a-Session]]
- Repo doc: [epsych_ReviewSession.md](https://github.com/dstolz/epsych2/blob/master/documentation/epsych/epsych_ReviewSession.md)
