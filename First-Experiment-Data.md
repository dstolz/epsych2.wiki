# First Experiment — Your Data

Part 4 of [[Your First Experiment|Your-First-Experiment]].
Example file: [explore_first_data.m](https://github.com/dstolz/epsych2/blob/master/examples/first_experiment/explore_first_data.m).

The session left two files behind; this page decodes them. The general
reference is [[Data and Save Functions|Data-and-Save-Functions]].

## The two files

- **The session file** — what you analyze. Path A saved it automatically
  under `examples/first_experiment/data/<name>/` and printed the path; Path B
  wrote it wherever you pointed **Save Data**. It holds `Data`, a struct
  array with one element per completed trial, plus `Info`, the toolbox
  version metadata.
- **The crash-recovery pair** — `RUNTIME_DATA_<name>_Box_01_<timestamp>.mat`
  and its `.epj` journal, written trial by trial *during* the session. At a
  clean stop the journal is merged into the `.mat`; after a crash,
  `epsych.TrialJournal.recover` rebuilds it. You normally never open these —
  their existence is the point.

## Look at your behavior

```matlab
explore_first_data                       % newest session under data/
explore_first_data('path\to\Me_260815T101530.mat')
```

The script prints outcome counts, hit rate and d′ per flash duration against
your catch false-alarm rate, and your median reaction times, then draws the
session: a trial-by-trial timeline with the toolbox's standard outcome
colors, your psychometric function, and reaction time versus flash duration.
Two things to look for in a real (attentive!) session: hit rate climbing with
flash duration — the psychometric function detection experiments exist to
measure — and reaction times shortening as flashes get longer.

## Decoding a trial yourself

Each element of `Data` is one trial, in **presentation order** — the array
index is chronological. Alongside the runtime's bookkeeping (`TrialIndex`,
`computerTimestamp`, `isTest`) each record carries every readable parameter
at trial end: the read-backs the behavior GUI wrote (`RespCode`, `RT_ms`,
`InTrial`) and the dispatched values (`FlashDur`, `TrialType`, the drawn
`ITI`, ...).

`RespCode` packs the whole outcome into one integer, one bit per
`epsych.BitMask` member:

```matlab
S = load(datafile);
M = epsych.BitMask.decode(uint32([S.Data.RespCode]));
mean(M.Hit([S.Data.TrialType] == 0))     % your overall hit rate
[S.Data.RT_ms]                            % reaction times; -1 = no press
```

`decode` returns one logical array per outcome (`M.Hit`, `M.Miss`,
`M.FalseAlarm`, `M.CorrectReject`, `M.TrialType_0`, ...), which makes every
analysis a matter of logical indexing.

> 🔑 **`TrialID` is a condition label, not an order.** It is the row of the
> compiled condition table that was presented. Iterate and sort by the array
> index; use `TrialID` only to ask *which condition* a trial was.

> ⚠️ **A parameter cannot hold `NaN`**, which is why "no response" is recorded
> as `-1`. Numeric writes are clamped with `max(value, Min)`, and MATLAB's
> `max` ignores `NaN` — so a `NaN` silently arrives as `Min`, `-Inf` by
> default. Nothing errors; the value is just quietly not what you wrote. Pick
> a real number as your missing-data marker and filter on it (`rt >= 0`).

## Where to go from here

You have now touched every stage of an EPsych experiment: a protocol, a box
GUI, a live session, and decoded data. Four directions:

- **The other kind of task** — [[Two-AFC Task|Two-AFC-Task]] is the follow-on
  tutorial: a two-choice discrimination where guessing scores 50%, conditions
  are crossed rather than paired, and the analysis measures your bias as well
  as your threshold.
- **Same task, more machinery** — the
  [worked detection example](https://github.com/dstolz/epsych2/blob/master/documentation/examples/Detection_Task_Walkthrough.md)
  adds a custom trial selector and online psychometrics, with a simulated
  observer standing in for you.
- **Your own GUI** — [[Building a Behavior GUI|Building-a-Behavior-GUI]] and the
  [[component parts list|Behavior-GUI-Components]].
- **Real hardware** — [[Designing Protocols|Designing-Protocols]] for
  protocols against a TDT rig, and [[Stimuli and Calibration|Stimuli-and-Calibration]]
  for making the stimulus a calibrated sound instead of a lamp.

Back to the start: [[Your First Experiment|Your-First-Experiment]]
