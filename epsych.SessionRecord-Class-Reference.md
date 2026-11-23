# `epsych.SessionRecord` Class Reference

What one subject's finished session was, as plain data, for whoever records sessions outside EPsych — a lab's subject registry: [obj/+epsych/@SessionRecord/SessionRecord.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bepsych/%40SessionRecord/SessionRecord.m).

This page is the class card. The record exists for [[epsych.SubjectRegistry|epsych.SubjectRegistry-Class-Reference]]; the long-form account is the `epsych.SessionRecord` section of the repo's [epsych_SubjectRegistry.md](https://github.com/dstolz/epsych2/blob/master/documentation/epsych/epsych_SubjectRegistry.md#epsychsessionrecord).

## Class diagram

The diagram drops the package prefixes: everything is in `epsych` except `SessionBundle`, which is in `labdb`. `$` marks a static member.

```mermaid
classDiagram
    direction LR

    class SessionRecord {
        +blank()$
        +fromRun(RUNTIME, CONFIG, i, FUNCS)$
    }

    class Runtime {
        +TRIALS
        +SessionUID
        +StartTime
        +ERROR
        +isTest
    }

    class SubjectRoster {
    }

    class SubjectRegistry {
    }

    class SessionBundle {
    }

    SessionRecord ..> Runtime : reads TRIALS(i) and SessionInfo
    SessionRecord ..> SubjectRoster : reads the subject's links now
    SubjectRegistry ..> SessionRecord : notifySessionSaved builds one per subject
    SessionBundle ..> SessionRecord : behavior maps one to an event

    note for SessionRecord "Not constructible: two static functions returning a scalar struct"
```

## Why it is built in RunExpt

A saving function receives only `RUNTIME`, which knows neither the protocol file nor the roster subject the animal came from. `epsych.SubjectRegistry.notifySessionSaved(RUNTIME, CONFIG, FUNCS)`, called by `RunExpt.SaveDataCallback` **after** the saving function returns, has both — so building the record there is what makes it work with every saving function, a lab's own included.

`fromRun` reads no hardware and **never throws**: whatever it cannot determine is left at its empty value and named in `Problems`. A failure inside the fill is caught, logged, and recorded as one `Problems` entry over a blank record.

## Methods

| Method | Returns |
|---|---|
| `SessionRecord()` | Throws `epsych:SessionRecord:NotConstructible` — the class is a namespace for the two statics |
| `blank()` | The record with every field at its empty value (`""`, `NaN`, `NaT` zoned to local, `0`, `false`, `strings(1,0)`) |
| `fromRun(RUNTIME, CONFIG, i, FUNCS=struct())` | The record of subject `i` of the run `RUNTIME` just finished. `CONFIG` is `RunExpt.CONFIG` (protocol file and roster link per subject); `FUNCS` is `RunExpt.FUNCS`, for the behavior GUI and saving function |

## Fields

Every field is present and scalar.

| Field | Source | Notes |
|---|---|---|
| `SessionUID` | `TRIALS(i).SessionInfo.SessionUID`, else `RUNTIME.SessionUID(i)` | Minted by `ExptDispatch` per subject per Run (`epsych.newUUID`). A missing one is a `Problem` |
| `Subject`, `Sex`, `Species` | `TRIALS(i).Subject` | As the session's subject carried them |
| `SubjectID`, `ProjectID`, `Project`, `RosterFile` | The roster | `""` when the subject did not come from one |
| `RegistryID`, `ProjectRegistryID` | The roster | The links to the lab's subject registry |
| `BoxID` | `TRIALS(i).BoxID`, else the subject's | `NaN` when neither is a numeric scalar |
| `DataFile` | `DataFilename`, with `.mat` appended when it has no extension (`ep_SaveDataFcn`'s rule) | Absolute, and **only if the file exists**; `""` otherwise, which is a `Problem` |
| `DataFileExpected` | `TRIALS(i).DataFilename` | The path the saving function was handed |
| `StartTime` | Snapshot `StartTime`, else `RUNTIME.StartTime` | Zoned to this computer |
| `EndTime` | The last trial's `computerTimestamp` | `NaT` with no trials |
| `NumTrials` | `numel(DATA)` | An all-empty placeholder record counts as **zero**, the way `epsych.SessionFiles` reads it |
| `ProtocolFile`, `ProtocolName` | `CONFIG(i).protocol_fn` | Name is the file's base name |
| `ProtocolVersion`, `Paradigm` | Snapshot `Protocol.protocolVersion`, `Protocol.Options.trialFunc` | |
| `SelectorClass` | Snapshot `SelectorClass` | |
| `BehaviorGUI`, `SavingFcn` | `FUNCS` | Function handles become their `func2str` text |
| `NotesText` | `epsych.SessionSnapshot.withNotes` | The operator's notes as they go into this subject's file |
| `Host`, `User` | `COMPUTERNAME`/`HOSTNAME`, `USERNAME`/`USER` | |
| `EPsychVersion`, `EPsychChecksum`, `StimgenChecksum` | Snapshot `EPsychMeta` | |
| `EndedWithError`, `ErrorMessage` | `RUNTIME.ERROR` | |
| `IsTest` | `RUNTIME.isTest` | RunExpt never records a Preview; kept so a caller building one by hand can tell |
| `Problems` | — | `(1,:) string`, what could not be determined |

## Defaults that are decisions

- **The roster is read now, not at commit.** The link on `CONFIG(i).ROSTER` (file, subject and project IDs) is used to open the roster and look the subject up, so a subject linked to the registry after it was added to the session still counts. A session not built from the roster (`AddSubject`) falls back to finding the subject by name in the configured roster, and to nothing when no roster can be read.
- **`DataFile` is checked on disk.** It is filled only when a file exists at the path the saving function was handed (with or without the appended `.mat`); otherwise it stays `""`, `DataFileExpected` still says where it should have been, and `Problems` says it was not found. `labdb.SessionBundle` attaches a file only when `DataFile` is set.

## Usage

```matlab
% What notifySessionSaved does for each subject of a finished, non-Preview run
recs = repmat(epsych.SessionRecord.blank(), 1, numel(RUNTIME.TRIALS));
for i = 1:numel(RUNTIME.TRIALS)
    recs(i) = epsych.SessionRecord.fromRun(RUNTIME, CONFIG, i, FUNCS = FUNCS);
end
recs(1).Problems        % anything it could not find
```

`tmp/smoke_test_subject_registry.m` covers it.

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[epsych.SubjectRegistry|epsych.SubjectRegistry-Class-Reference]] — the consumer
- [[labdb.SessionBundle|labdb.SessionBundle-Class-Reference]] — how the lab database adapter turns a record into a behavior event
- [[epsych.SessionSnapshot|epsych.SessionSnapshot-Class-Reference]] — where `SessionUID`, the protocol and the provenance are captured
- [[epsych.RunExpt|epsych.RunExpt-Class-Reference]] — builds it after the save
- Repo doc: [epsych_SubjectRegistry.md](https://github.com/dstolz/epsych2/blob/master/documentation/epsych/epsych_SubjectRegistry.md)
