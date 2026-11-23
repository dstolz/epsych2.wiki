# `epsych.SessionFiles` Class Reference

Find a subject's saved sessions on disk and describe each in one row — the headless half of `gui.SessionBrowser`: [obj/+epsych/@SessionFiles/SessionFiles.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bepsych/%40SessionFiles/SessionFiles.m).

This page is the class card. To reopen a session it finds, see [[epsych.ReviewSession|epsych.ReviewSession-Class-Reference]]; for where sessions are saved in the first place, [[Data-and-Save-Functions]]. The long-form notes are the repo's [epsych_SessionFiles.md](https://github.com/dstolz/epsych2/blob/master/documentation/epsych/epsych_SessionFiles.md).

## Table of contents

- [Class diagram](#class-diagram)
- [Why it gathers roots](#why-it-gathers-roots)
- [Methods](#methods)
- [What a row says](#what-a-row-says)
- [Defaults that are decisions](#defaults-that-are-decisions)
- [Usage](#usage)
- [See also](#see-also)

## Class diagram

Everything below is in the `epsych` package except `SessionBrowser` (`gui`); the diagram drops the prefixes. `$` marks a static member.

```mermaid
classDiagram
    direction LR

    class SessionFiles {
        +RECOVERY_PREFIX
        +VIDEO_EXTENSIONS
        +locations(subjectName, Roster, RunExpt)$
        +scan(names, options)$
        +summarize(file, UseCache, Extra)$
        +blank()$
        +clearCache()$
    }

    class SubjectRoster {
    }

    class RunExpt {
    }

    class TrialJournal {
    }

    class SessionSnapshot {
    }

    class SessionBrowser {
    }

    SessionFiles ..> SubjectRoster : locations reads paths and NameHistory
    SessionFiles ..> RunExpt : locations reads DefaultDataPath and PATHS
    SessionFiles ..> TrialJournal : summarize reads an .epj with
    SessionFiles ..> SessionSnapshot : fromInfo normalizes Info
    SessionBrowser ..> SessionFiles : lists with

    note for SessionFiles "Static only - not constructible. No figures, no runtime"
```

## Why it gathers roots

A session leaves its data at `<DataPath>/<Subject>/<Subject>_<stamp>.mat` (`epsych.RunExpt.defaultFilename`), and a crash-recovery copy in the runtime's temporary data folder, `RUNTIME_DATA_<Subject>_Box_NN_<stamp>.mat`, with its `.epj` journal beside it. **Nothing records which `DataPath` a session used** — the rig's preference, a project's session defaults, one membership's — so `locations` collects every one the roster and the session window know about, under every name the subject has had, and `scan` looks in each. A root that does not exist is kept and reported as missing by `scan`, which is how an unmounted share shows up rather than looking like a subject with no sessions.

## Methods

All static. The constructor throws `epsych:SessionFiles:Static`.

| Method | Returns |
|---|---|
| `L = locations(subjectName, Roster=[], RunExpt=[])` | `Names` (the name, then its `NameHistory`), `Roots` (the `RunExpt/DataPath` preference, the RunExpt window's `DefaultDataPath`, and every membership's and project's `DefaultDataPath` for this subject), `VideoRoots` (the matching recording roots), `RecoveryDir` (`RUNTIME.TempDataDir` when a session set one, else `<EPsych parent>/DATA`) |
| `[T, report] = scan(names, Roots=, VideoRoots=, IncludeRecovery=false, RecoveryDir="", Progress=[], UseCache=true)` | A table, one row per session file, newest first (no start time sorts last), and `report`: `Folders` searched, `Missing` roots, `NumFiles` read, `NumSkipped` (`.mat` files that were not sessions), `Cancelled` |
| `s = summarize(file, UseCache=true, Extra=[])` | One file — saved `.mat`, recovery `.mat`, or `.epj` — as one row (scalar struct) |
| `s = blank()` | A row with every field at its "unknown" value; the single authority for the field set |
| `clearCache()` | Forget every cached summary |

| Constant | Value |
|---|---|
| `RECOVERY_PREFIX` | `'RUNTIME_DATA_'` — `ep_TimerFcn_Start`'s recovery file prefix |
| `VIDEO_EXTENSIONS` | `.ts .avi .mp4 .mkv .mov` |

`scan` options worth knowing:

- **`IncludeRecovery`** is off because every session that saved normally also has a recovery copy, which would double the list — but a Preview, a crash, or a declined save exists *only* as one.
- **`Progress`** is `@(k, n)`, called before each file is read; returning `false` stops with the rows read so far.
- It **does not recurse**: a subfolder of a subject's folder is somebody's analysis, not a session.

`summarize`'s **`Extra`** is `@(Data, info)` returning a scalar struct, called during the one load `summarize` already makes, so a caller that needs more of the file than a summary does not load it twice. `Data` is the filled trial records (`numel(Data) == s.Trials`) and `info` the normalized snapshot (`epsych.SessionSnapshot.fromInfo`); the result lands in `s.Extra`. A callback that throws is reported in `s.Error` as `"Extra: ..."`. Giving `Extra` turns the cache off for that call, because the cache is keyed by file alone. The offline-analysis add-on ([behavior_analysis](https://github.com/dstolz/behavior_analysis)) is the caller this exists for.

## What a row says

| Field | Meaning |
|---|---|
| `File`, `Folder`, `FileName` | Where it is |
| `Source` | `"Saved"` (a saving function wrote it) or `"Recovery"` (the crash-recovery copy or its journal) |
| `IsSession` | False for a `.mat` that is not session data |
| `IsTest` | A Preview run |
| `StartTime`, `EndTime`, `Duration` | Session start, the last trial's completion, and the difference |
| `Trials` | Completed trials recorded |
| `BoxID`, `Paradigm`, `ProtocolVersion` | |
| `SessionUID` | The session's identity, the same in every copy of the file; `""` before 2026-11 |
| `HasSnapshot` | The file carries its protocol, so a review rebuilds the paradigm's controls and not only its data displays |
| `VideoFile` | The recording made alongside it, or `""` |
| `NotesText`, `NumNotes` | The operator's session notes |
| `EPsychVersion`, `Bytes`, `Modified` | |
| `Error` | Why the file could not be read, or `""` |
| `Extra` | What `summarize`'s `Extra` callback returned; an empty struct when none was given |

## Defaults that are decisions

- **A session is decided from `whos` alone** — a struct named `Data` (saved) or a scalar struct named `info` (a recovery seed). Anything else in a subject's folder is skipped and counted, never loaded.
- **Only what the summary needs is loaded.** A recovery seed loads `info` plus only its first and last `data_NNNN`; the count comes from `whos`.
- **`summarize` never throws for a file that exists.** A damaged file comes back with `Error` set and `IsSession` true, because "this file is damaged" is what someone browsing a subject's sessions needs to see.
- **An all-empty `Data` record is zero trials**, not one — older saving functions wrote that placeholder for a session that completed nothing.
- **`StartTime`** is the snapshot's session start (files since 2026-08), else the time in the file name, else the first trial's completion — so the oldest files' durations are short by one trial. Three name generations are parsed: `_yyMMddTHHmmss`, the recovery stamp (read to the **minute**: seeds written before 2026-09-25 carry hundredths in the last two digits), and `_dd-MMM-yyyy`.
- **An unmerged recovery seed is replaced by its `.epj`.** A seed whose journal was never merged back — MATLAB killed mid-session — holds no trials; `scan` describes the journal instead, which is also the file `epsych.ReviewSession` must open.
- **Recovery copies are matched by the whole name**: `M1` never finds `M10`'s.
- **Roots are deduplicated** after trimming a trailing separator and, on Windows, ignoring case.
- **Recordings** are matched the way RunExpt names them, `<videoRoot>/<subjectFolder>/<dataFileName>.<ext>`, with a suffixed conversion (`_conv.mp4`) accepted; every data root is searched for video too, since an empty recording root falls back to the data path.
- **Summaries are cached** per file on size and modification time, so a rescan re-reads only what changed.
- **`locations` creates no preferences.** It reads behind `ispref`, because `getpref(group, pref, default)` creates a missing one — an empty `RunExpt/DataPath` planted that way would replace RunExpt's fallback to `cd`.

## Usage

```matlab
L = epsych.SessionFiles.locations("M001", Roster = epsych.SubjectRoster);
T = epsych.SessionFiles.scan(L.Names, Roots = L.Roots, VideoRoots = L.VideoRoots);
T(T.Trials > 0, {'StartTime','Duration','Trials','FileName'})

s = epsych.SessionFiles.summarize("D:\data\M001\M001_260925T090520.mat");
```

Listing reads every file on the MATLAB thread, which is why `gui.SessionBrowser` refuses to open while a session runs. Standing proof: `tmp/smoke_test_session_browser.m`.

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[gui.SessionBrowser|gui.SessionBrowser-Class-Reference]] — the window over it
- [[epsych.ReviewSession|epsych.ReviewSession-Class-Reference]] — opens what this finds
- [[epsych.TrialJournal|epsych.TrialJournal-Class-Reference]] — the `.epj` format
- [[epsych.SessionSnapshot|epsych.SessionSnapshot-Class-Reference]] — the `Info` a saved file carries
- [[epsych.SubjectRoster|epsych.SubjectRoster-Class-Reference]] — the data paths and former names `locations` reads
- [[epsych.ParameterDefaults|epsych.ParameterDefaults-Class-Reference]] — `latestDataFile` is built on `scan`
- [[Data-and-Save-Functions]]
- Repo docs: [epsych_SessionFiles.md](https://github.com/dstolz/epsych2/blob/master/documentation/epsych/epsych_SessionFiles.md), [gui_SessionBrowser.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/gui_SessionBrowser.md)
