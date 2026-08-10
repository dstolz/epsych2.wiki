# <img src="images/icons/data-saving.svg" width="26" height="26" alt=""> Data and Save Functions

What EPsych saves during and after a session, how to read the per-trial data structure, how to decode trial outcomes, and how to substitute your lab's own save function. Written for experimenters analyzing their data or customizing how it is stored.

## Two files, two purposes

EPsych writes data in two stages:

1. **A crash-recovery file, appended every trial.** At session start, a temporary `.mat` file named `RUNTIME_DATA_<SubjectName>_Box_<NN>_<timestamp>.mat` is created in the runtime's temp data directory. It starts with an `info` struct (subject, start timestamp, EPsych version metadata). As each trial completes, that trial's data is appended as a uniquely named variable (`data_0001`, `data_0002`, ...) using `save(..., '-append')` — previously saved trials are never rewritten, so a MATLAB crash loses at most the trial in progress.
2. **The final data file, written by the save function at session end.** When you stop the session, the configured saving function consolidates `RUNTIME.TRIALS(i).DATA` into a permanent `.mat` file per subject.

The Self-Test's "Data saving" group proves both paths work before you run — it writes, reads back, and deletes probe files, and replicates the exact per-trial append pattern. See [[Troubleshooting]].

## The per-trial DATA struct array

`RUNTIME.TRIALS(i).DATA` is a struct array with one element per completed trial for subject `i`. Each element contains:

- **One field per readable parameter** — every `hw.Parameter` with `Access = 'Read'` (or `'Any'`) is read from hardware at trial end and stored under its valid field name. This typically includes the response code (`RespCode` or `ResponseCode`), response latency, and any latched sensor values your protocol exposes.
- **`TrialIndex`** — the chronological counter of completed trials (1, 2, 3, ...).
- **`TrialID`** — the row index into the compiled trials matrix that was presented on this trial.
- **`computerTimestamp`** — a `datetime` recorded when the trial data was collected.
- **`isTest`** — whether the session was run in test mode.

### TrialID is not chronological order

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

The easiest decode for analysis is `epsych.BitMask.decode`, which turns a vector of response codes into a struct of named logical arrays:

```matlab
rc = uint32([Data.RespCode]);          % one code per trial, chronological
M  = epsych.BitMask.decode(rc);        % struct of logical vectors

hitRate = sum(M.Hit) / sum(M.Hit | M.Miss);
faRate  = sum(M.FalseAlarm) / sum(M.FalseAlarm | M.CorrectReject);
```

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

If you cancel the file dialog, that subject's data is *not* saved to a final file (the crash-recovery file still exists in the temp directory).

### Substituting your own

A save function is any function on the MATLAB path with the signature:

```matlab
function MySaveDataFcn(RUNTIME)
```

one input, no outputs. Configure it in the session GUI: **Customize > Customize...** (Ctrl+U) opens the Customize Settings dialog, where the Saving Function field defaults to `ep_SaveDataFcn`. Enter your function's name; the choice persists across sessions via MATLAB preferences.

Inside the function you have the full `RUNTIME` structure: `RUNTIME.NSubjects`, and for each subject `RUNTIME.TRIALS(i).Subject` (name, box ID), `RUNTIME.TRIALS(i).DATA`, and `RUNTIME.TRIALS(i).DataFilename` (the pre-computed default save path).

### Example: cl_SaveDataFcn

[cl/cl_SaveDataFcn.m](https://github.com/dstolz/epsych2/blob/master/cl/cl_SaveDataFcn.m) is a working lab-customized example ([docs](https://github.com/dstolz/epsych2/blob/master/documentation/cl/cl_SaveDataFcn.md)). Beyond the default behavior it:

- checks whether there is any data to save and exits quietly if not;
- shows a modal reminder to update the lab's WATER/FOOD log (opening a Google Sheets link);
- uses a lab-standard default save directory, using `DataFilename` when already set and prompting otherwise;
- retries the save prompt if writing fails.

Copy it as a starting point for your own lab conventions (directory layout, filename schemes, database uploads, log prompts).

## Where things are configured

| What | Where |
|---|---|
| Saving function | RunExpt **Customize > Customize...** dialog (default `ep_SaveDataFcn`) |
| Data/save paths | RunExpt **Customize > Paths** |
| Crash-recovery temp file | Created automatically in `RUNTIME.TempDataDir` at run start |
| Default final filename | `RUNTIME.TRIALS(i).DataFilename`, built from subject name at run start |

## See also

- [documentation/examples/Detection_Task_5_Data.md](https://github.com/dstolz/epsych2/blob/master/documentation/examples/Detection_Task_5_Data.md) — a runnable worked example of everything on this page: [`explore_saved_data.m`](https://github.com/dstolz/epsych2/blob/master/examples/detection_task/explore_saved_data.m) loads a session `.mat`, decodes `RespCode` through `epsych.BitMask`, and computes hit rate, false-alarm rate, and d′ per level
- [[Trial-Lifecycle]] — when in the trial loop data is collected and appended
- [[Psychophysics-Framework]] — offline analysis with the Detection/Staircase classes
- [[Running-a-Session]] — the session GUI where saving is triggered
- [Trial lifecycle reference](https://github.com/dstolz/epsych2/blob/master/documentation/epsych/epsych_TrialLifecycle.md)
