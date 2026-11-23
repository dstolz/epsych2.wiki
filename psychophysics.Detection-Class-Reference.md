# <img src="images/icons/analysis.svg" width="26" height="26" alt=""> `psychophysics.Detection` Class Reference

Yes/no (Go/No-Go) detection analysis by stimulus value — hit rate and, against one pooled false-alarm rate, d', A', criterion c and B'' for each value: [obj/+psychophysics/@Detection/Detection.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bpsychophysics/%40Detection/Detection.m).

This page is the class card. For how the package fits together, read [[Psychophysics-Framework]]; for the plots built on it, [[gui.components.PsychPlot|gui.components.PsychPlot-Class-Reference]] and [[gui.components.SlidingWindowPerformancePlot|gui.components.SlidingWindowPerformancePlot-Class-Reference]]; for the long-form rationale, the repo doc linked at the bottom.

## Table of contents

- [Class diagram](#class-diagram)
- [Inheritance](#inheritance)
- [Properties](#properties)
- [Results](#results)
- [Methods](#methods)
- [Settings recompute and broadcast](#settings-recompute-and-broadcast)
- [Online: one box, seeded](#online-one-box-seeded)
- [Defaults that are decisions](#defaults-that-are-decisions)
- [Changes from the pre-Psych class](#changes-from-the-pre-psych-class)
- [Usage](#usage)
- [See also](#see-also)

## Class diagram

```mermaid
classDiagram
    direction TB

    class Psych {
        <<abstract>>
        +Parameter
        +StimulusTrialType
        +CatchTrialType
        +ExcludedTrials
        +DATA
        +Events
        +refresh()
        +setData(DATA)
    }

    class Detection {
        +TrialWindow
        +IncludeAborts
        +CorrectionMode
        +infCorrection
        +BoxID
        +Subject
        +Results
        +SourceSubject
        +SourceBoxID
        +ParameterField
        +ROW_COLORS
        +metric(name)
        +summary()
        +windowed(windowSize)
        +candidateParameters()
        +sourceLabel()
        +update_data(src, event)
        +metricNames()$
        #recomputeResults_()
        #normalizeParameter_(P)
    }

    class Metrics {
        +fromCounts()$
        +rate()$
        +rateDenominator()$
    }
    class TrialWindow

    class PsychPlot
    class SlidingWindowPerformancePlot
    class Performance
    class History

    Psych <|-- Detection
    Detection --> TrialWindow : TrialWindow
    Detection ..> Metrics : every formula, via fromCounts
    PsychPlot --> Detection : Values and metric(PlotType)
    SlidingWindowPerformancePlot --> Detection : windowed(w)
    Performance --> Detection : Results
    History --> Detection : DATA, BitColors

    note for Detection "Every setting recomputes Results and broadcasts Events.NewData once. Reading a result never changes anything."
```

`Psych`, `Detection`, `Metrics` and `TrialWindow` are in the `psychophysics` package; the four displays are in `gui.components`. The diagram drops the prefixes. `$` marks a static member; `Psych`'s members are abridged to the ones this class leans on.

## Inheritance

```matlab
classdef Detection < psychophysics.Psych
```

A [[psychophysics.Psych|psychophysics.Psych-Class-Reference]] subclass since 2026-11-17. It used to stand alone (`handle & matlab.mixin.SetGet`) with its own listener, `DATA` unwrapping and `Events` hub, which is where most of its defects came from (see [Changes from the pre-Psych class](#changes-from-the-pre-psych-class)). From the base it now inherits:

- **online or offline.** Constructed with an `epsych.Runtime` it follows `NewData`; constructed with a saved `DATA` struct array it computes once and changes only through `setData`.
- `ExcludedTrials`, `responseCodes` (one per trial, never dropped), the trial-type masks (from `DATA.TrialType`, else the `TrialType_*` bits), and its own `Events` hub.

It overrides two members:

| Override | Why |
|---|---|
| `normalizeParameter_` | Accepts a `DATA` field **name** as `Parameter` online as well as offline. The analysis reads only the field; the base refuses a name online because a `Staircase` needs the `hw.Parameter` itself. This is how a plot switches its independent variable mid-session |
| `update_data` | Drops another box's `NewData` when `BoxID` is set, records `SourceSubject`/`SourceBoxID`, then defers to the base |

## Properties

### Settings

All `SetObservable`. Each one recomputes and broadcasts when it changes — see [below](#settings-recompute-and-broadcast).

| Property | Type | Default | Role |
|---|---|---|---|
| `Parameter` | inherited | `[]` | `hw.Parameter` or `DATA` field name; stimulus trials are grouped by its value |
| `StimulusTrialType` | inherited, `epsych.BitMask` | `TrialType_0` | Trials grouped by value |
| `CatchTrialType` | inherited, `epsych.BitMask` | `TrialType_1` | Trials pooled for the false-alarm rate |
| `ExcludedTrials` | inherited | none | Logical mask or 1-based indices to drop |
| `TrialWindow` | `psychophysics.TrialWindow` | all | Trials included; the setter takes anything `TrialWindow.parse` takes (`"last 20"`, `50`, `[20 100]`) |
| `IncludeAborts` | `(1,1) logical` | `false` | Count aborts against both rates as failures to respond |
| `CorrectionMode` | `"none"`, `"clamp"`, `"halfcell"`, `"loglinear"` | `"clamp"` | Handling of rates of 0 and 1 before the z-transform behind d' and c. A' and B'' take the observed rates under every mode |
| `infCorrection` | `(1,2) double`, exclusive of 0 and 1 | `[0.05 0.95]` | Rate bounds for `"clamp"` |
| `BoxID` | scalar or empty | `[]` | Follow only this box's `NewData`. Empty follows every box |
| `Subject` | `string` | `""` | Title label; empty uses the subject the session names |

### State

| Property | Attributes | Role |
|---|---|---|
| `Results` | `SetAccess = protected` | The computed analysis — see [Results](#results) |
| `SourceSubject` | `SetAccess = private` | Subject named by the last accepted `NewData` (or the seeded `TRIALS` entry) |
| `SourceBoxID` | `SetAccess = private` | Box of the same |
| `ParameterField` | `Dependent` | The `DATA` field the analysis reads, as a string; `""` with no `Parameter` |
| `ROW_COLORS` | `Constant, Hidden` | Five pastel hexes assigned to `BitColors`, in `epsych.BitMask.getResponses` order (Hit, Miss, CR, FA, Abort), so `gui.components.History` rows keep readable text |
| `BOOKKEEPING_FIELDS` | `Constant, Hidden` | `RespCode`, `ResponseCode`, `TrialType`, `TrialIndex`, `TrialID`, `computerTimestamp`, `isTest` — never offered as an independent variable |

## Results

Recomputed on every trial and every setting change. Every field is present from construction, so a display can read `Results.X` before the first trial.

| Field | Shape | Meaning |
|---|---|---|
| `Parameter` | string | The `DATA` field grouped by |
| `Values` | 1×K | Stimulus values, ascending |
| `N.Trials`, `N.Hit`, `N.Miss`, `N.Abort` | 1×K | Per value |
| `N.Scored` | 1×K | The hit rate's denominator: `Hit+Miss`, plus `Abort` under `IncludeAborts` |
| `Catch.Trials`, `.FalseAlarm`, `.CorrectReject`, `.Abort`, `.Scored` | scalars | The pooled catch trials |
| `Rate.Hit`, `Rate.Miss` | 1×K | Over `N.Scored` |
| `Rate.FalseAlarm`, `Rate.CorrectReject` | scalars | Over `Catch.Scored` |
| `DPrime`, `APrime`, `Criterion`, `BPrimePrime` | 1×K | Each value's hit rate against the pooled false-alarm rate |
| `NumNoValue` | scalar | Stimulus trials left out because they recorded no numeric value for `Parameter` |
| `TrialIndex` | 1×n | Trials included (`TrialWindow` minus `ExcludedTrials`) |
| `Window` | `TrialWindow` | The window applied |
| `Message` | string | Why `Values` is empty — no trials, no `Parameter`, no such field, no stimulus trial with a value yet — or `""` |

With no catch trials the false-alarm rate is `NaN`, and so are d' and c; the hit rates are still defined. With no stimulus trials `Values` is empty and `Message` says so; the false-alarm rate is still computed.

## Methods

| Method | Returns |
|---|---|
| `Detection(source, Parameter, Name=Value)` | Constructor. Options: every setting in the table above |
| `metric(name)` | One metric as a row over `Results.Values`, for plotting. `name` is one of `HitRate`, `MissRate`, `FARate`, `CRRate`, `DPrime`, `APrime`, `Criterion`, `BPrimePrime`; the pooled `FARate` and `CRRate` are repeated once per value so every metric lines up with `Values` |
| `summary()` | A table, one row per value: `Value`, `Trials`, `Hits`, `Misses`, `Aborts`, `HitRate`, `DPrime`, `APrime`, `Criterion`. The pooled catch side is in `Results.Catch` |
| `windowed(windowSize)` | Every metric as a curve over trials: row t is computed from the window ending at trial t — all trials so far when `windowSize` is 0 (default), else the last `windowSize`. Fields: `TrialIndex` (n×1), `Values` (1×K), `WindowSize`, `HitRate`, `DPrime`, `APrime`, `Criterion`, `BPrimePrime`, `NScored` (n×K), `FARate`, `CatchScored` (n×1). Honours `ExcludedTrials` but **not** `TrialWindow` — the window is its own |
| `candidateParameters()` | `DATA` fields that could be the independent variable: every field holding a numeric value on at least one trial, `BOOKKEEPING_FIELDS` left out. What `gui.components.PsychPlot`'s abscissa picker offers |
| `sourceLabel()` | `"Subject [box]"` for a title — `Subject`, else `SourceSubject`; `BoxID`, else `SourceBoxID`. `""` when neither is known |
| `metricNames()` | **Static.** Every name `metric` accepts, for a plot's type picker |
| `update_data(src, event)` | The `NewData` listener — box filter, then the base class |
| `delete()` | Releases the settings listener; the base releases the runtime one |

## Settings recompute and broadcast

`Parameter`, `StimulusTrialType`, `CatchTrialType`, `TrialWindow`, `ExcludedTrials`, `IncludeAborts`, `CorrectionMode` and `infCorrection` each recompute `Results` and broadcast `Events.NewData` **once** when set. The three declared by `Psych` have no setter this class can define, so they are caught with a `PostSet` listener; the rest have setters. During construction nothing recomputes until the end, so the constructor's options cost one computation, not eight.

That is how `gui.components.PsychPlot`'s abscissa picker works: it sets `Parameter`, and the plot, the sliding-window curve and the history table over the same object all move together.

## Online: one box, seeded

- **One box.** On a multi-box rig `NewData` arrives for every box. `BoxID` restricts the analysis to one; empty follows every box, which is right for a single-box rig and mixes subjects on a multi-box one (the `gui.components.ParameterScatter` convention). Changing `BoxID` on an online analysis takes that box's trials from the runtime at once.
- **Seeding.** An online analysis constructed mid-session — a pop-out, a review, a second analysis built after the first trials — takes its box's trials from `RUNTIME.TRIALS` at construction rather than reading empty until the next trial. With no `BoxID` only a single-subject runtime is unambiguous; a multi-box one waits for its `NewData`.

## Defaults that are decisions

- **Reading never writes.** The pre-Psych getters set `targetTrialType` as a side effect, so a `PsychPlot` sharing the object with a sliding-window plot read its values over one set of trials and its rates over another. Every result is now computed once into `Results`; `metric` and `windowed` only read.
- **Every catch trial goes into one pool**, whatever value it recorded. A catch trial carries no stimulus, so there is nothing meaningful to group it by; each stimulus value is scored against the same false-alarm rate.
- **`psychophysics.Metrics` owns every formula.** A row of per-value counts is handed to `Metrics.fromCounts` against the pooled catch counts and broadcasts to one value per stimulus level, so for a single stimulus value the result agrees exactly with [[psychophysics.SessionMetrics|psychophysics.SessionMetrics-Class-Reference]].
- **Aborts are excluded from both rates by default** (`IncludeAborts = false`), so the rates describe the trials the subject answered — `Metrics.rateDenominator`'s rule, followed by `gui.components.SlidingWindowPerformancePlot` from its analysis object.
- **A' is never corrected.** It is the nonparametric index (Grier 1971): chance is 0.5, and it is defined at rates of 0 and 1, so it takes the observed rates under every `CorrectionMode` — correcting them would only bias it toward chance. B'' likewise.
- **`infCorrection` defaults to `[0.05 0.95]`**, not the `[0.01 0.99]` `Metrics` uses for `"clamp"` — this class's historic bounds, kept.
- **An unlabeled paradigm is all stimulus trials.** When neither `DATA.TrialType` nor the `TrialType_*` bits mark a single stimulus or catch trial, every trial is both, with false alarms counted wherever they were scored — the rule `SessionMetrics` applies.
- **Stimulus values are read per trial.** A trial with an empty value reads `NaN` and is counted in `NumNoValue`, rather than being dropped and sliding every later value onto the wrong trial.
- **The displays declare `psychTypes = "psychophysics.Detection"`**, so a behavior GUI whose analysis is a `Staircase` skips `PsychPlot`, `Performance` and `SlidingWindowPerformancePlot` at debug level instead of failing.

## Changes from the pre-Psych class

Nothing was kept for compatibility. What replaced what:

| Before | Now |
|---|---|
| `Detection(RUNTIME, P, epsych.BitMask.TrialType_0)` | `Detection(RUNTIME, P)` — the stimulus trial type is the `StimulusTrialType` option |
| `uniqueValues`, `Count`, `countUniqueValues` | `Results.Values`, `Results.N` |
| `Hit_Rate`, `FA_Rate`, `Miss_Rate`, `CR_Rate` | `Results.Rate`, or `metric("HitRate")` … |
| `DPrime`, `APrime`, `Bias` | `Results.DPrime`, `.APrime`, `.Criterion` |
| `Rate` (proportion of all trials at a value) | gone: every rate uses the aborts policy |
| `Hit_Ind`, `FA_Ind`, … | `epsych.BitMask.decode(D.responseCodes)` |
| `NumTrials`, `Trial_Index`, `trialIndex` | `trialCount` |
| `targetTrialType`, `ttStimulus`, `ttCatch` | `StimulusTrialType`, `CatchTrialType` |
| `ParameterName = …`, `ValidParameters` | `Parameter = "Field"`, `candidateParameters()` |
| `TRIALS`, `SUBJECT`, `M`, `N` | `DATA`, `sourceLabel()` |
| statics `d_prime`, `a_prime`, `bias`, `norminv` | `psychophysics.Metrics.dprime`, `.aprime`, `.criterion`, `.z` |
| `PsychPlot.PlotType` `'Hit_Rate'`, `'FA_Rate'`, `'Bias'` | `'HitRate'`, `'FARate'`, `'Criterion'` (and `'BPrimePrime'`) |
| `SlidingWindowPerformancePlot.plotType` `"dPrime"`, `"aPrime"`, `"Bias"` | `"DPrime"`, `"APrime"`, `"Criterion"` |
| `Performance.TargetTrialType` | the analysis's `StimulusTrialType` |

The defects this fixed are listed in the repo doc; each is checked by [tmp/smoke_test_detection.m](https://github.com/dstolz/epsych2/blob/master/tmp/smoke_test_detection.m). The two that changed numbers: d', A' and bias used the false-alarm rate at the **lowest catch-trial value only**, and ignored the aborts policy that `Hit_Rate` applied — one session, two hit rates.

## Usage

```matlab
D = psychophysics.Detection(RUNTIME, RUNTIME.find_parameter('ToneLevel'));   % online
D = psychophysics.Detection(RUNTIME, "ToneLevel", BoxID=2);                  % online, by field name, one box
D = psychophysics.Detection(S.Data, "ToneLevel", TrialWindow="last 100");    % offline

D.Results.Values        % the stimulus levels presented
D.Results.Rate.Hit      % Hit/(Hit+Miss) at each level
D.Results.Rate.FalseAlarm  % the pooled catch-trial false-alarm rate
D.metric("DPrime")      % d' per level, a row over Values
D.summary()             % one row per level
```

Switching the independent variable and the aborts policy — each line recomputes and broadcasts:

```matlab
D.candidateParameters()        % fields that could be the x axis
D.Parameter = "ToneFreq";
D.IncludeAborts = true;        % score aborts as failures to respond
D.CorrectionMode = "loglinear";
```

A sliding-window curve, and listening to the analysis rather than the runtime:

```matlab
W = D.windowed(50);            % last-50-trial window ending at every trial
plot(W.TrialIndex, W.DPrime)
addlistener(D.Events, 'NewData', @(src,evt) disp(D.Results.DPrime));
```

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[psychophysics.Psych Class Reference|psychophysics.Psych-Class-Reference]] — the base class
- [[psychophysics.Metrics Class Reference|psychophysics.Metrics-Class-Reference]] — the arithmetic every result comes from
- [[psychophysics.SessionMetrics Class Reference|psychophysics.SessionMetrics-Class-Reference]] — the same arithmetic collapsed over every stimulus value, over a trial window
- [[psychophysics.TrialWindow Class Reference|psychophysics.TrialWindow-Class-Reference]] — `TrialWindow`
- [[gui.components.PsychPlot Class Reference|gui.components.PsychPlot-Class-Reference]] · [[gui.components.Performance Class Reference|gui.components.Performance-Class-Reference]] · [[gui.components.SlidingWindowPerformancePlot Class Reference|gui.components.SlidingWindowPerformancePlot-Class-Reference]] · [[gui.components.History Class Reference|gui.components.History-Class-Reference]] — the displays
- [[epsych.BitMask Class Reference|epsych.BitMask-Class-Reference]] · [[epsych.EventHub Class Reference|epsych.EventHub-Class-Reference]] · [[epsych.ReviewSession Class Reference|epsych.ReviewSession-Class-Reference]]
- [[Psychophysics-Framework]] · [[Training-and-Online-Analysis]]
- Repo docs: [psychophysics_Detection.md](https://github.com/dstolz/epsych2/blob/master/documentation/psychophysics/psychophysics_Detection.md), [psychophysics_Metrics.md](https://github.com/dstolz/epsych2/blob/master/documentation/psychophysics/psychophysics_Metrics.md), [psychophysics_APrime.md](https://github.com/dstolz/epsych2/blob/master/documentation/psychophysics/psychophysics_APrime.md)
