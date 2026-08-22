# `epsych.TrialJournal` Class Reference

The append-only, crash-safe on-disk journal per-trial data is written to during a run: [obj/+epsych/@TrialJournal/TrialJournal.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bepsych/%40TrialJournal/TrialJournal.m).

This page is the class card. For where the journal sits among a session's files, read [[Data-and-Save-Functions]]; for the format and the durability argument, the repo doc linked at the bottom.

## Class diagram

```mermaid
classDiagram
    direction LR

    class TrialJournal {
        +FilePath
        +FallbackMatFile
        +Faulted
        +MAGIC$
        +TrialJournal(filepath, FallbackMatFile)
        +append(name, data)
        +read(filepath)$
        +mergeToMat(filepath, matpath)$
        +recover(filepath)$
        -appendFallback_(name, data)
    }

    class Runtime {
        +Journal
        +DataFile
    }

    class SessionNotes {
        +JOURNAL_RECORD
    }

    Runtime "1" o-- "0..*" TrialJournal : one per subject
    SessionNotes ..> TrialJournal : rewrites the whole log per commit

    note for TrialJournal "Handle class. Every append opens, writes one length-prefixed record, and closes — so a completed trial is durable the moment append returns."
```

`TrialJournal`, `Runtime` and `SessionNotes` are in the `epsych` package; the diagram drops the prefix.

## Why it exists

It replaces the per-trial `save('-append')` in `ep_TimerFcn_RunTime`, whose cost **grows with file size** because every call rewrites the MAT variable index — measured at 4.9 ms rising to 19.7 ms over 300 trials, and to roughly 40 ms by trial 600. A journal append is a flat ~2 ms: open for append, write one length-prefixed byte-stream record, close.

The durability argument matters more than the speed one. Because earlier bytes are **never rewritten**, a crash can tear at most the trailing record, which `read` detects and skips. `save('-append')` rewrites its index in place, so a crash mid-rewrite can lose the whole file.

## Properties

| Property | Attributes | Role |
|---|---|---|
| `FilePath` | `SetAccess = private` | The `.epj` path. Empty in a default-constructed element — that shape exists only for array preallocation |
| `FallbackMatFile` | `SetAccess = private` | The `save('-append')` target used after a journal write fails |
| `Faulted` | `SetAccess = private` | Latched true by the **first** failed journal write |
| `MAGIC` | `Constant, Hidden` = `uint8('EPJ1')` | The file signature. Bump the digit on a format change |

## Methods

| Method | Role |
|---|---|
| `TrialJournal(filepath, FallbackMatFile=)` | Create or truncate the journal file and write its signature |
| `append(name, data)` | Durably write one named record. Synchronous, and returns whether it succeeded |
| `read(filepath)` | **Static.** Every complete record as a struct, plus a torn-tail flag |
| `mergeToMat(filepath, matpath)` | **Static.** Merge journal records into a MAT-file (`-v6`) |
| `recover(filepath)` | **Static.** Crash-recovery convenience wrapper over `mergeToMat` |

## Record names

Each record is one named variable, and the reader resolves records **last-wins by name** (`S.(rec.name) = rec.data` over a forward pass).

| Name | Written by | Cardinality |
|---|---|---|
| `info` | `ep_TimerFcn_Start` — the [[session snapshot|epsych.SessionSnapshot-Class-Reference]] | once |
| `data_%04d` | `ep_TimerFcn_RunTime`, one per completed trial | one per trial |
| `notes` | `epsych.SessionNotes`, the **whole** log rewritten on every commit | once per note typed |

The per-trial writer relies on the last-wins rule never firing, since each trial gets a name of its own; `notes` relies on it deliberately, which is what removes any need to stitch fragments together after a crash.

## Defaults that are decisions

- **Synchronous write, file closed after every record.** That is the whole crash guarantee — the same one the `save` it replaced offered, at a fraction of the cost. Buffering would be faster and would give it up.
- **A torn trailing record is skipped, not an error.** It is the expected shape of a crash, so `read` reports it through a flag and returns everything before it.
- **`Faulted` latches on the first failure** and diverts to `FallbackMatFile`. A journal that has started failing is unlikely to recover mid-session, and the alternative — retrying every trial — would put the trial loop at the mercy of the filesystem.
- **The `.epj` is left in place after the merge.** It costs a second copy of the trial records in the temporary data directory and buys a recovery path if the merge *itself* is interrupted.
- **The merge preserves the legacy `info + data_NNNN` layout**, so every downstream consumer of the recovery artifact is unchanged.

> ⚠️ **Durability here is guarded by a hard-kill harness, not a throughput benchmark.** Run [tmp/crash_test_trialjournal.m](https://github.com/dstolz/epsych2/blob/master/tmp/crash_test_trialjournal.m) after any change to this class.

## Usage

```matlab
J = epsych.TrialJournal('RUNTIME_DATA_x.epj', FallbackMatFile='RUNTIME_DATA_x.mat');
J.append('info', info);
J.append('data_0001', data);

[S, torn] = epsych.TrialJournal.read('RUNTIME_DATA_x.epj');
```

After a crash:

```matlab
matpath = epsych.TrialJournal.recover('RUNTIME_DATA_x.epj');
```

A journal is readable **while its session is still running**, so a second MATLAB can watch a run in progress.

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[epsych.Runtime Class Reference|epsych.Runtime-Class-Reference]] — holds one journal per subject
- [[epsych.SessionSnapshot Class Reference|epsych.SessionSnapshot-Class-Reference]] — what the `info` record carries
- [[epsych.SessionNotes Class Reference|epsych.SessionNotes-Class-Reference]] — the `notes` record
- [[Data-and-Save-Functions]] · [[Trial-Lifecycle]]
- Repo doc: [epsych_TrialJournal.md](https://github.com/dstolz/epsych2/blob/master/documentation/epsych/epsych_TrialJournal.md)
