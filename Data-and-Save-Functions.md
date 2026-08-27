# <img src="images/icons/data-saving.svg" width="26" height="26" alt=""> Data and Save Functions

What EPsych saves during and after a session, how to read the per-trial data structure, how to decode trial outcomes, and how to substitute your lab's own save function. Written for experimenters analyzing their data or customizing how it is stored.

## Table of contents

- [Two files, two purposes](#two-files-two-purposes)
  - [Why the journal exists, and how to read one](#why-the-journal-exists-and-how-to-read-one)
- [The per-trial DATA struct array](#the-per-trial-data-struct-array)
  - [TrialID is not chronological order](#trialid-is-not-chronological-order)
- [Decoding trial outcomes with epsych.BitMask](#decoding-trial-outcomes-with-epsychbitmask)
- [Save functions](#save-functions)
  - [The default: ep_SaveDataFcn](#the-default-ep_savedatafcn)
  - [Substituting your own](#substituting-your-own)
  - [Write the session snapshot, in one line](#write-the-session-snapshot-in-one-line)
  - [Example: cl_SaveDataFcn](#example-cl_savedatafcn)
- [Where things are configured](#where-things-are-configured)
- [See also](#see-also)

## Two files, two purposes

EPsych writes data in two stages:

1. **A crash-recovery journal, appended every trial.** At session start, a seed `.mat` named `RUNTIME_DATA_<SubjectName>_Box_<NN>_<timestamp>.mat` is created in the runtime's temp data directory holding an `info` struct (subject, start timestamp, EPsych version metadata), and a journal of the same name with the extension `.epj` is created beside it. As each trial completes, that trial's data is appended to the journal as a `data_0001`, `data_0002`, ... record. When the session stops, the journal is merged back into the `.mat`, which ends up with the same `info + data_NNNN` layout it always had.
2. **The final data file, written by the save function at session end.** When you stop the session, the configured saving function consolidates `RUNTIME.TRIALS(i).DATA` into a permanent `.mat` file per subject.

> 🔑 **Mid-run, the `.mat` holds only `info` — the trials are in the `.epj`.** The journal is merged into the `.mat` at **Stop**; after a crash, `epsych.TrialJournal.recover` does the merge. Reading a journal does not disturb a running session, because it is closed between appends.

The Self-Test's "Data saving" group proves both paths work before you run — it writes, reads back, and deletes probe files, and exercises the same seed → append → merge chain against your configured data directory. See [[Troubleshooting]].

### Why the journal exists, and how to read one

Appending to a MAT file with `save(..., '-append')` rewrites the file's variable index every time, so the cost grows with the session — 6.9 ms over the first fifty trials, 22.7 ms by trial 600, most of a 10 ms timer tick spent on one line. Worse, it rewrites that index *in place*, so a crash during the rewrite can take the whole file rather than one trial.

`epsych.TrialJournal` keeps the same promise at a flat ~2 ms: each record is serialized and appended as a length-prefixed block, and the file is opened, written, and closed every time. Earlier bytes are never touched, so a crash can tear at most the record in flight — and the reader detects a torn tail and stops there. (An asynchronous writer was measured and rejected: after a hard process kill it recovered one record out of thousands, because queued writes die with the process.)

Two things follow for anyone reading data:

```matlab
% Mid-run: the .mat holds only info until the session stops — the trials are here
S = epsych.TrialJournal.read('...\RUNTIME_DATA_M001_Box_01_260813084500.epj');

% After a crash: rebuild the .mat from the orphaned journal
epsych.TrialJournal.recover('...\RUNTIME_DATA_M001_Box_01_260813084500.epj')
```

Reading a journal does not disturb a running session, since it is closed between appends. The `.epj` is deliberately left in place after the merge — it costs a second copy in the temp directory and buys a recovery path if the merge itself is interrupted; delete it along with the `.mat` when you clear that directory.

A journal write that fails logs once and falls back to appending directly to the `.mat` for the rest of the session, and a custom Start function that never opens a journal keeps that path throughout — losing the recovery channel must never abort a live experiment. Full reference: [epsych_TrialJournal.md](https://github.com/dstolz/epsych2/blob/master/documentation/epsych/epsych_TrialJournal.md).

## The per-trial DATA struct array

`RUNTIME.TRIALS(i).DATA` is a struct array with one element per completed trial for subject `i`. Each element contains:

- **One field per readable parameter** — every `hw.Parameter` with `Access = 'Read'` (or `'Any'`) is read from hardware at trial end and stored under its valid field name. This typically includes the response code (`RespCode` or `ResponseCode`), response latency, and any latched sensor values your protocol exposes.
- **`TrialIndex`** — the chronological counter of completed trials (1, 2, 3, ...).
- **`TrialID`** — the row index into the compiled trials matrix that was presented on this trial.
- **`computerTimestamp`** — a `datetime` recorded when the trial data was collected.
- **`isTest`** — whether the session was run in test mode.

### TrialID is not chronological order

> ⚠️ **`TrialID` is the schedule row, not the trial number.** This is the most common analysis mistake on this page. Chronological order is the `DATA` array index (equivalently `TrialIndex`); `TrialID` values repeat and appear out of order, because they name *which condition* ran.

This is the most common analysis mistake. **`DATA(k).TrialID` identifies the schedule row — the stimulus condition — not when the trial happened.** The trial selector picks a row of the compiled trials matrix for each trial, so `TrialID` values repeat and appear out of order across a session.

Chronological order is the DATA array index itself (equivalently, `TrialIndex`):

```matlab
load('mysession.mat');            % loads the Data struct array
n = numel(Data);                  % number of completed trials, in order
conditions = [Data.TrialID];      % which schedule row ran on each trial
% Data(5) is the 5th trial run; Data(5).TrialID tells you WHICH condition it was
```

See [[Trial-Lifecycle]] for how `NextTrialID` is selected and dispatched each trial, and [[Trial-Selectors]] for the selection strategies.

## Decoding trial outcomes with epsych.BitMask

Trial outcomes are stored as a single `uint32` response code where each bit position is a named flag. `epsych.BitMask` is the enumeration that names the bits — outcome flags `Hit (1)`, `Miss (2)`, `CorrectReject (3)`, `FalseAlarm (4)`, `Abort (5)`; contingencies `Reward (6)`, `Punish (7)`; response-window phases; `TrialType_0..5`; `Choice_0..5`; and generic `Option_A..I`.

Note that the enum values are **bit indices** (1-based positions), not powers of two: `Hit = 1` means bit position 1, contributing 2^0 = 1 to the mask.

> ⚠️ **`epsych.BitMask` values are bit *positions*, not powers of two.** `Hit = 1` means bit position 1, contributing 2^0 = 1 to the mask. Comparing a response code against the enum value directly gives wrong answers — decode it with `epsych.BitMask.decode`.

The easiest decode for analysis is `epsych.BitMask.decode`, which turns a vector of response codes into a struct of named logical arrays:

```matlab
rc = uint32([Data.RespCode]);          % one code per trial, chronological
M  = epsych.BitMask.decode(rc);        % struct of logical vectors

hitRate = sum(M.Hit) / sum(M.Hit | M.Miss);
faRate  = sum(M.FalseAlarm) / sum(M.FalseAlarm | M.CorrectReject);
```

> 🔑 **What the outcome bits mean depends on the task family.** The rates above
> are a *detection* reading: `Hit`/`Miss` on stimulus trials, `FalseAlarm`/
> `CorrectReject` on catch trials. In an **N-alternative forced choice** every
> alternative is a response, so the side is carried by `Choice_k` — the only bit
> that says which alternative was picked — while `Hit` means that choice was
> correct and `Miss` means it was wrong. `CorrectReject` and `FalseAlarm` are
> never set, an early response is an `Abort`, and a trial the subject never
> answered carries no outcome bit at all (**Undefined**). Use
> `epsych.BitMask.getResponses()` rather than a hardcoded name list when asking
> how a trial was scored. See [[Two-AFC Task|Two-AFC-Task]].

Other useful tools:

```matlab
epsych.BitMask.list();                       % print all names and bit indices
[bits, flags] = epsych.BitMask.Mask2Bits(rc);% active flags per code
mask = epsych.BitMask.Bits2Mask(uint32([epsych.BitMask.Hit epsych.BitMask.Reward]));
fig = epsych.BitMask.GUI();                  % interactive bitmask builder
```

The online analysis classes (`psychophysics.Detection` and friends) read the same codes at runtime — see [[Psychophysics-Framework]] for offline reuse of those classes, and the full reference in [epsych_BitMask.md](https://github.com/dstolz/epsych2/blob/master/documentation/epsych/epsych_BitMask.md).

## Save functions

### The default: ep_SaveDataFcn

The default saving function, [runtime/savefcns/ep_SaveDataFcn.m](https://github.com/dstolz/epsych2/blob/master/runtime/savefcns/ep_SaveDataFcn.m), runs at session end. For each subject it shows a confirmation dialog, opens a file-save dialog seeded with the subject's default data filename, and saves the subject's trials as a variable named `Data`:

```matlab
Data = RUNTIME.TRIALS(i).DATA;
save(fileloc,'Data')
```

If you cancel the file dialog, that subject's data is *not* saved to a final file (the crash-recovery `.mat` and its journal still exist in the temp directory).

> ⚠️ **Cancelling the file dialog means that subject gets no final file.** The crash-recovery `.mat` and its journal are still in the temp directory, so nothing is lost — but nothing is saved where you will look for it either. Clear that directory only once the final files exist.

### Substituting your own

A save function is any function on the MATLAB path with the signature:

```matlab
function MySaveDataFcn(RUNTIME)
```

one input, no outputs. Name it on the **project** that uses it: **Subjects → Subjects & Projects → Project → Edit Project... → Session Defaults → Saving Function**, or per animal in **Subject → Session Settings...**. Committing that project's animals is what puts the name on `FUNCS.SavingFcn`, so a rig alternating between paradigms saves each one the way that paradigm expects. See [[Subjects-and-Projects]].

Inside the function you have the full `RUNTIME` structure: `RUNTIME.NSubjects`, and for each subject `RUNTIME.TRIALS(i).Subject` (name, box ID), `RUNTIME.TRIALS(i).DATA`, and `RUNTIME.TRIALS(i).DataFilename` (the pre-computed default save path).

### Write the session snapshot, in one line

A file holding only `Data` can be re-plotted but not *reopened*: nothing in it says what the protocol's parameters were, so [[offline review|Running-a-Session]] gets the data displays and no controls. One line fixes that:

```matlab
Data = RUNTIME.TRIALS(i).DATA;
Info = epsych.SessionSnapshot.forSubject(RUNTIME, i);   % <- add this
save(fileloc, 'Data', 'Info')
```

`ep_TimerFcn_Start` captures the snapshot at session start and parks it on `TRIALS(i).SessionInfo`, so the crash-recovery file is reviewable too and `forSubject` is just handing it over. It is a plain struct — no handles, no hardware — carrying the serialized protocol, the compiled trial table and its column map, the subject, and the provenance. `forSubject` never throws: with no snapshot captured it describes the runtime as it stands, and failing that returns a blank, so the file reviews as a legacy file rather than the save failing.

It **blanks buffer contents** (`Buffer`, `Coefficient Buffer`) while keeping the metadata. `toStruct` serializes both `Values` and `Value`, and one 131072-sample calibration buffer measured 245× the whole rest of a protocol — 16 MB into every session `.mat` and every `.epj` info record. Nothing a review can show is lost, which is why `gui.ParameterDebugger` already refuses to read those two types.

The same one line is also what carries the **session's notes** into the file. `forSubject` — not `capture`, since notes are typed long after the start-of-session snapshot is frozen — folds them in:

| Field | Holds |
|---|---|
| `Info.Notes` | struct array, one per note: `Trial`, `Time`, `Elapsed`, `Subject`, `Text` |
| `Info.NotesText` | the whole log as one char block, as the operator last saw it |
| `Info.NotesEdited` | true when the operator hand-edited the log, so a reader knows which of the two above is theirs |

`ep_SaveDataFcn`, `cl_SaveDataFcn`, and any lab's own saving function get this without being touched, because none of them names the fields it writes inside `Info`. Reading them back is `{S.Info.Notes.Text}'` and `[S.Info.Notes.Trial]`. Notes tagged to one subject (`Subject=i`) go into that subject's file alone; untagged ones go into every file. See [[gui.components.Notes|Behavior-GUI-Components]].

The log holds more than what somebody typed. The stock commit paths record the operator's actions into the same store through `epsych.SessionNotes.log` — an **Update Parameters** commit (`gui.components.Parameter_Update`), an edit to an auto-committing parameter control, a phase load or save (`gui.components.PhaseSelector`), a hand-write in the [[Parameter Debugger|Running-a-Session]] — each stamped with the completed trial count. A saving function that writes `Info` therefore carries the session's record of operator intervention for free, on a rig whose behavior GUI shows no notes component at all:

```matlab
S = load('MOUSE_2026_08_21.mat');
[S.Info.Notes.Trial]        % the completed-trial count each entry was stamped with
{S.Info.Notes.Text}'        % 'Updated StimDelay: 1000 -> 1500', 'Loaded phase "Stage2"; ...'
```

Two things about how those entries read. Each names the value **requested**, because no commit path reads the parameter back to build a note — a read is a device round trip that rethrows what the backend throws, and the record of a write must not be able to fail the write that already landed — so a deferred commit records `Staged StimDelay = 1500 for the next trial` rather than a before-and-after it has not earned, and what the hardware held after clamping or an `Expression` is `Data`'s job. And automatic per-trial writes are absent: a staircase stepping a parameter or the dispatcher re-applying the trial table is the paradigm running, already in `Data`, and logging it would bury the operator's own entries.

### Example: cl_SaveDataFcn

[paradigms/SaveDataFcns/cl_SaveDataFcn.m](https://github.com/dstolz/epsych2/blob/master/paradigms/SaveDataFcns/cl_SaveDataFcn.m) is a working lab-customized example ([docs](https://github.com/dstolz/epsych2/blob/master/documentation/paradigms/cl_SaveDataFcn.md)). Beyond the default behavior it:

- checks whether there is any data to save and exits quietly if not;
- shows a modal reminder to update the lab's WATER/FOOD log (opening a Google Sheets link);
- uses a lab-standard default save directory, using `DataFilename` when already set and prompting otherwise;
- retries the save prompt if writing fails.

Copy it as a starting point for your own lab conventions (directory layout, filename schemes, database uploads, log prompts).

## Where things are configured

| What | Where |
|---|---|
| Saving function | The project or membership: **Subjects & Projects → Session Defaults** (built-in default `ep_SaveDataFcn`) |
| Data/save paths | The project or membership, falling back to this rig's **Customize > Paths > Data Save Path** |
| Crash-recovery `.mat` + `.epj` journal | Created automatically in `RUNTIME.TempDataDir` at run start |
| Default final filename | `RUNTIME.TRIALS(i).DataFilename`, built from subject name at run start |

## See also

- [documentation/examples/Detection_Task_5_Data.md](https://github.com/dstolz/epsych2/blob/master/documentation/examples/Detection_Task_5_Data.md) — a runnable worked example of everything on this page: [`explore_saved_data.m`](https://github.com/dstolz/epsych2/blob/master/examples/detection_task/explore_saved_data.m) loads a session `.mat`, decodes `RespCode` through `epsych.BitMask`, and computes hit rate, false-alarm rate, and d′ per level
- [[Trial-Lifecycle]] — when in the trial loop data is collected and appended
- [[Psychophysics-Framework]] — offline analysis with the Detection/Staircase classes
- [[Running-a-Session]] — the session GUI where saving is triggered
- [Trial lifecycle reference](https://github.com/dstolz/epsych2/blob/master/documentation/epsych/epsych_TrialLifecycle.md)
