# <img src="images/icons/analysis.svg" width="26" height="26" alt=""> `psychophysics.SessionMetrics` Class Reference

Session-level behavioral summary — counts, outcome rates, d', A' and criterion — over a configurable window of trials: [obj/+psychophysics/@SessionMetrics/SessionMetrics.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bpsychophysics/%40SessionMetrics/SessionMetrics.m).

This page is the class card. For the panel built on it, read [[gui.components.SessionPerformance|gui.components.SessionPerformance-Class-Reference]]; for the long-form rationale, the repo doc linked at the bottom.

> ⚠️ **This is a detection summary.** Hit rate over stimulus trials, false-alarm rate over catch trials, and the d' and criterion built on the pair all assume a stimulus/catch split. An N-alternative forced choice has neither a catch trial nor a yes-response and never sets `CorrectReject` or `FalseAlarm` — score it with [[psychophysics.NAFC|psychophysics.NAFC-Class-Reference]] instead. That is why the 2AFC tutorial's behavior GUI has no `gui.components.SessionPerformance` panel.

## Table of contents

- [Class diagram](#class-diagram)
- [Inheritance](#inheritance)
- [Properties](#properties)
- [Results](#results)
- [Methods](#methods)
- [The metric catalogue](#the-metric-catalogue)
- [Defaults that are decisions](#defaults-that-are-decisions)
- [Usage](#usage)
- [See also](#see-also)

## Class diagram

```mermaid
classDiagram
    direction TB

    class Psych {
        <<abstract>>
        +DATA
        +ExcludedTrials
        +StimulusTrialType
        +CatchTrialType
        +refresh()
        #recomputeResults_()*
    }

    class SessionMetrics {
        +TrialWindow
        +infCorrection
        +CorrectionMode
        +IncludeAborts
        +Results
        +summary()
        +metric(name)
        +summaryText(names)
        +catalogue()$
        +metricNames()$
        +defaultMetrics()$
        #recomputeResults_()
        -responseMasks_(n)
        -fraction_(tag, num, den)$
        -supportText_(support)$
        -emptyResults_()$
        -formatValue_(value, fmt)$
    }

    class TrialWindow {
        +Mode
        +N
        +Range
        +resolve(nTrials)
        +label(nTrials)
    }

    class Metrics {
        +fromCounts(...)$
        +rate(num, den)$
        +rateDenominator(...)$
    }

    class SessionPerformance

    Psych <|-- SessionMetrics
    SessionMetrics "1" o-- "1" TrialWindow : the trials included
    SessionMetrics ..> Metrics : fromCounts, once per recompute
    SessionPerformance --> SessionMetrics : lays out metric()'s support

    note for SessionMetrics "Four setters recompute: TrialWindow, infCorrection, CorrectionMode, IncludeAborts. A listener observing any of them sees Results already up to date."
```

`Psych`, `SessionMetrics`, `TrialWindow` and `Metrics` are in the `psychophysics` package and `SessionPerformance` is in `gui.components`; the diagram drops the prefixes. `$` marks a static member.

## Inheritance

```matlab
classdef SessionMetrics < psychophysics.Psych
```

From [[psychophysics.Psych|psychophysics.Psych-Class-Reference]] it inherits the online/offline construction split, `DATA`, `ExcludedTrials`, `StimulusTrialType`/`CatchTrialType`, the decoded response codes, and the local `Events` hub. It contributes `recomputeResults_` and the display layer on top.

```matlab
S = psychophysics.SessionMetrics(RUNTIME);   % online: follows NewData
S = psychophysics.SessionMetrics(Data);      % offline: a saved DATA struct array
```

It takes no `Parameter` — the base constructor is called with `[]`. There is no independent variable in a session summary; grouping by stimulus value is [[psychophysics.Detection|psychophysics.Detection-Class-Reference]]'s job.

## Properties

| Property | Attributes | Default | Role |
|---|---|---|---|
| `TrialWindow` | `SetObservable` | `psychophysics.TrialWindow` (all trials) | Trials included in the summary. **Declared without a class constraint on purpose**: property validation runs ahead of the setter, and the setter is where `"last 20"`, `50` and `[20 100]` become a `TrialWindow` |
| `infCorrection` | `SetObservable`, `(1,2) double`, exclusive of 0 and 1 | `[0.05 0.95]` | Rate bounds before the z-transform. Used by the `"clamp"` mode **only** |
| `CorrectionMode` | `SetObservable`, `string` | `"clamp"` | `"none"`, `"clamp"`, `"halfcell"`, `"loglinear"` — see [[psychophysics.Metrics|psychophysics.Metrics-Class-Reference]] |
| `IncludeAborts` | `SetObservable`, `logical` | `false` | Count aborts against the hit and false alarm rates, as failures to respond |
| `Results` | `SetAccess = protected` | filled by the constructor | The computed summary — see below |

Inherited and relevant: `ExcludedTrials`, `StimulusTrialType` (`TrialType_0`), `CatchTrialType` (`TrialType_1`).

Every one of the four configuration setters calls `recomputeResults_` before returning.

## Results

Rates are fractions, not percentages.

| Field | Contents |
|---|---|
| `Window` | The `TrialWindow` these results were computed with |
| `TrialIndex`, `FirstTrial`, `LastTrial` | The trials actually included |
| `N` | `Total`, `Stimulus`, `Catch`, `Hit`, `Miss`, `CorrectReject`, `FalseAlarm`, `Abort`, `AbortStimulus`, `AbortCatch`, `Scored`, `CatchScored` |
| `Rate` | `Hit`, `Miss`, `FalseAlarm`, `CorrectReject`, `Abort`, `Correct` |
| `DPrime`, `Criterion` | From the corrected rates; `NaN` when either rate is undefined |
| `APrime`, `BPrimePrime` | From the **uncorrected** rates |

`N.Scored` and `N.CatchScored` always report the denominator actually used, so a result is self-describing whichever way `IncludeAborts` is set. `emptyResults_` builds the whole skeleton with zero counts and `NaN` rates, so every field exists before the first trial and no display has to guard.

Denominators follow the paradigm: hit and miss over scored stimulus trials, false alarm and correct reject over scored catch trials, abort rate over **every** included trial, percent correct as `(Hit + CR)/(Scored + CatchScored)`.

## Methods

| Method | Role |
|---|---|
| `summary()` | Every metric in catalogue order as a table: `Name`, `Label`, `Group`, `Kind`, `Value`, `Text`, `Detail` |
| `metric(name)` | `[value, text, detail, support]` for one named metric — see [What a value rests on](#what-a-value-rests-on). An unknown name raises `psychophysics:SessionMetrics:UnknownMetric` |
| `summaryText(names)` | Plain text, the window label followed by one aligned line per metric, for a log or the clipboard. Defaults to `defaultMetrics()` |

### Protected and private

| Member | Role |
|---|---|
| `recomputeResults_()` | Window ∩ exclusions → trial-type masks → counts → one `Metrics.fromCounts` call |
| `responseMasks_(n)` | The decoded response bits, padded or trimmed to the trial count so every mask combines with the window mask |
| `fraction_(tag, num, den)` | **Static.** One supporting count as a struct — `Tag`, `Num`, `Den` |
| `supportText_(support)` | **Static.** The plain-text form: `"18/25"`, or `"H 18/25, FA 3/12"`. A zero denominator is stated (`"0/0"`), not blanked |
| `emptyResults_()` | **Static.** The result skeleton |
| `formatValue_(value, fmt)` | **Static.** Formats one metric; `"--"` for empty, non-scalar, or `NaN`. A `%%`-terminated format multiplies by 100 |

### What a value rests on

`metric` returns, beside the value and its formatted `text` (`"--"` when undefined), **the trials the value rests on**, in two forms:

| Output | Form |
|---|---|
| `detail` | Text: `"18/25"` for one fraction, `"H 18/25, FA 3/12"` for a sensitivity index. Every metric has one; with nothing to count it reads `"0/0"`, which says why the value is `"--"` |
| `support` | The same counts, structured: a struct array of one or two elements with fields `Tag` (`""`, or the `"H"`/`"FA"` naming a fraction of a sensitivity index), `Num`, `Den`. [[gui.components.SessionPerformance|gui.components.SessionPerformance-Class-Reference]] lays these out in aligned numerator/denominator columns rather than parsing `detail` |

The denominator is **what the metric was actually divided by**, not the number of trials in the window: a hit rate over the stimulus trials the subject answered (aborts left out unless `IncludeAborts`), a false-alarm rate over answered catch trials, the abort rate over every included trial, percent correct over both. A sensitivity index (`DPrime`, `APrime`, `Criterion`, `BPrimePrime`) rests on a hit **and** a false-alarm rate, so both fractions are given — how far to trust it is set by the smaller denominator. `Trials` is the window's count over the whole session's, so a windowed summary says so.

## The metric catalogue

The metric definitions are a static method, so adding a metric is one row in one place — and the GUI picks it up without registering anything.

```matlab
psychophysics.SessionMetrics.catalogue()       % Name/Label/Group/Kind/Format
psychophysics.SessionMetrics.metricNames()     % every metric, in display order
psychophysics.SessionMetrics.defaultMetrics()  % Trials, HitRate, FARate, AbortRate, DPrime
```

| Group | Metrics |
|---|---|
| Counts | `Trials`, `StimulusTrials`, `CatchTrials`, `Hits`, `Misses`, `CorrectRejects`, `FalseAlarms`, `Aborts` |
| Rates | `HitRate`, `MissRate`, `FARate`, `CRRate`, `AbortRate`, `PercentCorrect` |
| Sensitivity | `DPrime`, `APrime`, `Criterion`, `BPrimePrime` |

`Kind` names the outcome family — `count`, `hit`, `miss`, `cr`, `fa`, `abort`, `neutral`, `sensitivity` — which [[gui.components.SessionPerformance|gui.components.SessionPerformance-Class-Reference]] maps to a display color. `Format` is the `sprintf` template: `"%d"` for counts, `"%.1f%%"` for rates, `"%.2f"` for d' and criterion, `"%.3f"` for the nonparametric pair.

## Defaults that are decisions

- **`TrialWindow` is declared with no class constraint.** MATLAB runs property validation *before* the setter, so a constrained property would reject `"last 20"` and `50` before the setter could parse them — and the shorthand is the form a caller actually writes.
- **Every configuration setter recomputes before returning.** A listener on `TrialWindow`'s `PostSet` sees `Results` that already match the new window, so no display has to sequence two assignments. They call `recomputeResults_`, not `refresh`, so a setting change does **not** broadcast `Events.NewData` — unlike [[psychophysics.Detection|psychophysics.Detection-Class-Reference]], whose settings do. `ExcludedTrials` (inherited) goes through `refresh` and does.
- **A paradigm that never labels trial types scores every outcome over the whole window.** When neither a `TrialType` field nor `TrialType_*` bits produce a stimulus or a catch mask, both masks fall back to the included trials, so a single-trial-type paradigm reports sensible rates instead of all zeros.
- **Aborts are split by trial type.** `N.AbortStimulus` and `N.AbortCatch` let `IncludeAborts` charge each abort to the rate it belongs to; an abort on neither still counts toward the session `AbortRate`, which is unaffected by the policy either way.
- **Counts, not rates, are handed to `Metrics`.** The trial-count dependent corrections need the trial numbers, and un-dividing a rate to recover them is exactly the kind of second source of truth this avoids. It is also why `"halfcell"` and `"loglinear"` are available here and not on the rate-only entry points.
- **`infCorrection` applies to `"clamp"` alone.** The N-dependent modes derive their own bounds from the counts, so leaving `infCorrection` at `[0.05 0.95]` while selecting `"loglinear"` is not a contradiction — the property is simply unused.
- **A' and B'' ignore `infCorrection` entirely.** Both are defined at rates of 0 and 1; clamping would only pull them toward chance. `tmp/smoke_test_aprime.m` asserts that moving `infCorrection` moves d' and criterion and never A'.
- **Each fraction is named once in `metric`.** A count row (`Hits`) and the rate built from it (`HitRate`) share one `fraction_` value, so the two can never disagree about what they were divided by.
- **The window and the exclusions are intersected, not merged.** The window is what you are looking at; exclusions are trials that should never count. Changing one does not touch the other.
- **A window selecting nothing gives `NaN` rates, not zeros.** "No trials in this window" and "the subject got none right" must not read the same on a panel.
- **The catalogue is static.** `gui.components.SessionPerformance` generates its *Show Metric* menu from it, which is why `APrime` and `BPrimePrime` appeared there with nothing registered — and why neither shows by default, since `defaultMetrics` is unchanged.

## Usage

```matlab
S = psychophysics.SessionMetrics(RUNTIME, TrialWindow="last 20");

% ... trials run; the object follows NewData ...

S.Results.Rate.Hit        % 0.727
S.Results.DPrime          % 1.84
S.TrialWindow = "all";    % recompute over the whole session
S.ExcludedTrials = 1:5;   % ignore the warm-up trials

vprintf(1, S.summaryText())
```

One metric, with its supporting counts, and the whole table:

```matlab
[v, txt, detail] = S.metric("HitRate");    % 0.727, "72.7%", "18/25"
[~, ~, detail, support] = S.metric("DPrime");  % "H 18/25, FA 3/12", 1x2 struct
T = S.summary();
```

Offline, sweeping the window over a saved session:

```matlab
load('SUBJ_2026-08-12.mat','Data')
S = psychophysics.SessionMetrics(Data);
for w = [10 20 50]
    S.TrialWindow = psychophysics.TrialWindow.lastN(w);
    fprintf('last %3d: d'' = %.2f\n', w, S.Results.DPrime);
end
```

Changing how extreme rates are handled:

```matlab
S.CorrectionMode = "loglinear";   % the correction shrinks as trials accumulate
S.infCorrection  = [0.01 0.99];   % applies to "clamp" only
S.IncludeAborts  = true;          % score aborts as failures to respond
```

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[psychophysics.Psych Class Reference|psychophysics.Psych-Class-Reference]] — the base class (`DATA`, `ExcludedTrials`, `NewData`)
- [[psychophysics.Metrics Class Reference|psychophysics.Metrics-Class-Reference]] — the arithmetic behind every metric here
- [[psychophysics.TrialWindow Class Reference|psychophysics.TrialWindow-Class-Reference]] — the window object and its shorthand
- [[psychophysics.NAFC Class Reference|psychophysics.NAFC-Class-Reference]] — the forced-choice analysis this class does not apply to
- [[psychophysics.Detection Class Reference|psychophysics.Detection-Class-Reference]] — per-stimulus-value psychometric analysis
- [[gui.components.SessionPerformance Class Reference|gui.components.SessionPerformance-Class-Reference]] — the display component
- [[epsych.BitMask Class Reference|epsych.BitMask-Class-Reference]] — response codes
- [[Psychophysics-Framework]] · [[Training-and-Online-Analysis]]
- Repo docs: [psychophysics_SessionMetrics.md](https://github.com/dstolz/epsych2/blob/master/documentation/psychophysics/psychophysics_SessionMetrics.md), [psychophysics_APrime.md](https://github.com/dstolz/epsych2/blob/master/documentation/psychophysics/psychophysics_APrime.md)
