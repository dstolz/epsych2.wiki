# <img src="images/icons/analysis.svg" width="26" height="26" alt=""> `psychophysics.Staircase` Class Reference

Reversal detection and threshold estimation for an adaptive staircase — plus a maximum-likelihood psychometric fit to the same trials, a corrected threshold for a weighted (asymmetric-step) staircase, and an optional self-refreshing plot: [obj/+psychophysics/@Staircase/Staircase.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bpsychophysics/%40Staircase/Staircase.m).

This page is the class card. For the operator's view of training tools, read [[Training-and-Online-Analysis]]; for the long-form rationale, the three repo docs linked at the bottom.

## Table of contents

- [Class diagram](#class-diagram)
- [Inheritance](#inheritance)
- [Properties](#properties)
- [Results](#results)
- [How a reversal is found](#how-a-reversal-is-found)
- [Methods](#methods)
- [Two thresholds: reversals and a psychometric fit](#two-thresholds-reversals-and-a-psychometric-fit)
- [The weighted-staircase correction](#the-weighted-staircase-correction)
- [The plot](#the-plot)
- [Defaults that are decisions](#defaults-that-are-decisions)
- [Usage](#usage)
- [See also](#see-also)

## Class diagram

```mermaid
classDiagram
    direction TB

    class Psych {
        <<abstract>>
    }

    class PopOut {
        <<abstract>>
    }

    class Staircase {
        +StaircaseDirection
        +ThresholdFromLastNReversals
        +ThresholdFormula
        +ApplyWeightedCorrection
        +WeightedStepAfterYes
        +WeightedStepAfterNo
        +WeightedStepFieldYes
        +WeightedStepFieldNo
        +Subject
        +BoxID
        +Unit
        +ShowSteps
        +ShowReversals
        +ShowDistribution
        +DistributionSource
        +ShowSlidingThreshold
        +Results
        +stimulusValues
        +refresh_history()
        +Plot(ax, options)
        +disablePlot()
        +refreshPlot()
        +psychometricCounts(options)
        +fitPsychometric(options)
        +weightedThreshold(options)
        +fitProportions(levels, numYes, numTotal)$
        +psychometricFunction(x, alpha, beta)$
        +psychometricLevel(P, alpha, beta)$
        +correctedReversalMean(values, isAscending, stepYes, stepNo)$
        #recomputeResults_()
        #afterRefresh_()
        #createPopOut_(container)
        -sessionVectors_()
        -selectBalancedReversals_(isAscending, eligible, n)$
    }

    Psych <|-- Staircase
    PopOut <|-- Staircase

    note for Staircase "fitPsychometric and weightedThreshold RETURN their result; only weightedThreshold is ever stored, in Results.Weighted, and only under ApplyWeightedCorrection. The four statics are pure: counts or reversals in, no session, no figure."
```

`Psych` and `Staircase` are in the `psychophysics` package and `PopOut` is `gui.PopOut`; the diagram drops the prefixes and elides the base classes' members. `$` marks a static member. The plot-styling properties (`LineColor`, `MarkerSize`, …) are left out of the diagram and listed under [Plot styling](#plot-styling).

## Inheritance

```matlab
classdef Staircase < psychophysics.Psych & gui.PopOut
```

| Superclass | Buys |
|---|---|
| [[psychophysics.Psych|psychophysics.Psych-Class-Reference]] | Online/offline construction, `DATA` (changed offline through `setData`), `ExcludedTrials`, per-trial response codes, trial-type masks, the local `Events` hub, and the refresh lifecycle |
| [[gui.PopOut|gui.PopOut-Class-Reference]] | "Open in Separate Window" on the plot's right-click menu, and `popOut()` |

```matlab
S = psychophysics.Staircase(RUNTIME, Parameter);   % online: follows NewData
S = psychophysics.Staircase(DATA, 'Depth');        % offline: computes immediately
```

Both leading arguments are **required** — unlike the other subclasses, neither has a default. Online the `Parameter` must be the `hw.Parameter` itself; the base class refuses a `DATA` field name there because a staircase needs the parameter object (its `Unit`, its `validName`).

## Properties

### Analysis

Each **recomputes as it is set** (an unchanged value is not a change) — see [Defaults](#defaults-that-are-decisions).

| Property | Attributes | Default | Role |
|---|---|---|---|
| `StaircaseDirection` | `SetObservable`, `"Up"` \| `"Down"` | `"Down"` | The reversal convention. `"Up"` negates the step signs before reversal detection |
| `ThresholdFromLastNReversals` | `SetObservable`, positive integer | `12` | How many of the most recent reversals the threshold averages; also the size of each sliding block |
| `ThresholdFormula` | `SetObservable`, `"Mean"` \| `"GeometricMean"` | `"Mean"` | Arithmetic or geometric mean of those reversal values. A geometric mean over a negative value is undefined: `Threshold` is `NaN` and the reason is logged once |
| `ApplyWeightedCorrection` | `SetObservable`, `logical` | `false` | Make `Results.Threshold` the [weighted-staircase corrected](#the-weighted-staircase-correction) value — `NaN` while it cannot be computed, never the uncorrected mean |
| `WeightedStepAfterYes` / `WeightedStepAfterNo` | `SetObservable`, `double` | `NaN` | The signed steps, stated. `NaN` = find them |
| `WeightedStepFieldYes` / `WeightedStepFieldNo` | `SetObservable`, `string` | `""` | `DATA` fields holding the per-trial steps. `""` = none |

Inherited and relevant: `Parameter`, `ExcludedTrials`, `StimulusTrialType` (default `TrialType_0`), `CatchTrialType` (default `TrialType_1`), `Bits`, `BitColors`.

### Display identity

| Property | Default | Role |
|---|---|---|
| `Subject` | `""` | Title label. Empty reads the subject from `RUNTIME.TRIALS` |
| `BoxID` | `[]` | Title box. Empty reads it from `RUNTIME.TRIALS` |
| `Unit` | `""` | Y-axis unit. Empty reads `Parameter.Unit` |

An offline staircase has neither a runtime nor an `hw.Parameter`, so a review tool or a script sets these to get the same labelled plot. Setting one redraws only the labels.

### Plot styling

| Property | Default | Role |
|---|---|---|
| `LineColor` | `"#6b7a8f"` | The stimulus track |
| `StepColor` | `"#e65a1a"` | Step-direction markers |
| `NeutralColor` | `"#999999"` | Holds and unclassified points |
| `ReversalColor` | `"#b5179e"` | Reversal markers |
| `ThresholdColor` | `"#0f7c8a"` | The threshold line and band |
| `MarkerSize` / `StepMarkerSize` / `ReversalMarkerSize` | `42` / `130` / `120` | Point sizes |
| `ShowSteps` / `ShowReversals` | `true` / `true` | Overlay visibility |
| `ShowDistribution` | `false` | A small histogram axes to the right of the plot |
| `DistributionSource` | `"Reversals"` | What it histograms: `"Reversals"` (the value at every reversal) or `"SlidingThreshold"` (`Results.BlockThreshold`) |
| `ShowSlidingThreshold` | `false` | A light stepped line: the threshold over each sliding block of reversals |

The accent colors deliberately avoid the reserved response-outcome hues — the green, red, blue and orange `epsych.BitMask` uses — so an overlay never reads as an outcome.

### Computed

| Property | Role |
|---|---|
| `Results` | `SetAccess = protected`. See below |
| `stimulusValues` | `Dependent`. The tracked parameter's value per trial — one per trial, `NaN` where a trial recorded none. Throws `<class>:MissingParameterField` when `DATA` lacks the field |

## Results

| Field | Contents |
|---|---|
| `StimulusTrialIdx` | Indices of the trials the staircase was computed over — `StimulusTrialType` trials, minus exclusions |
| `StepDirection` | Per-trial step sign (`-1`, `0`, `+1`, `NaN`), the length of the whole session, filled only at stimulus trials |
| `ReversalIdx` | Trial indices where the track turned |
| `ReversalDirection` | The sign of the step leaving each reversal |
| `ReversalCount` | `numel(ReversalIdx)` |
| `Threshold`, `ThresholdStd` | The last `ThresholdFromLastNReversals` reversal values under `ThresholdFormula`, and their standard deviation. Under `ApplyWeightedCorrection`: the corrected value and the balanced reversals' spread, both `NaN` on a refusal |
| `BlockThreshold`, `BlockThresholdTrial` | The threshold of every **sliding block** of `ThresholdFromLastNReversals` consecutive reversals, and the trial at which each became known (its last reversal) |
| `MinBlockThreshold`, `MinBlockReversals` | The lowest block threshold and the `[first last]` reversal numbers of that block — the best the subject managed at any point |
| `MedianBlockThreshold`, `MeanBlockThreshold`, `MaxBlockThreshold` | Summaries over the blocks |
| `Weighted` | The [weighted-correction result](#the-weighted-staircase-correction), only under `ApplyWeightedCorrection`; empty otherwise |

With no `DATA`, every field is empty except `ReversalCount`, which is `0` — and, under `ApplyWeightedCorrection`, `Weighted` is still a result struct (with `Valid = false`) so no reader of `Results.Weighted.Valid` has to test for `[]`. The block fields are empty until one whole block exists, since a partial block is not the same estimate.

## How a reversal is found

`recomputeResults_` is one pass:

1. Clear the session memo — the trials behind it, or their content, may have changed.
2. Take the stimulus-trial mask and the stimulus values from `sessionVectors_`.
3. `sd = sign(diff(stimValues))` over the stimulus trials only, negated when `StaircaseDirection` is `"Up"`.
4. Reduce to the **nonzero, non-`NaN`** steps, and mark a reversal wherever consecutive members of that reduced sequence differ.
5. Average the last N reversal values, and every sliding block of N — or, under `ApplyWeightedCorrection`, skip that and take `weightedThreshold` instead.

Step 4 is the whole subtlety. A hold (`sd == 0`) happens legitimately when the controller repeats a value after an abort or a catch outcome, and a `NaN` step arises from a trial whose recorded value is `NaN`. Neither may create a reversal, and neither may mask one. The reversal is reported at the **first** stimulus trial of the extremum, which matches the convention that held before holds were handled.

## Methods

| Method | Role |
|---|---|
| `Staircase(RUNTIME\|DATA, Parameter, ...)` | Constructor. Options: `StimulusTrialType`, `CatchTrialType`, `StaircaseDirection`, `Plot`, `PlotAxes`, `ExcludedTrials`, `ShowSteps`, `ShowReversals`, `ShowDistribution`, `DistributionSource`, `ShowSlidingThreshold`. Offline it refreshes immediately |
| `refresh_history()` | `refresh()`. Needed only for a change the settings cannot see: `StimulusTrialType`, `CatchTrialType`, or a `DATA` field edited in place |
| `Plot(ax, ShowSteps=, ShowReversals=, ShowDistribution=, DistributionSource=, ShowSlidingThreshold=)` | Enable plotting. With an empty `ax` a `uifigure`/`uiaxes` is created and **owned**. The display options carry no defaults, so only what the caller states overrides the operator's remembered choice |
| `disablePlot()` | Release graphics and listeners; deletes the figure only if this object created it |
| `refreshPlot()` | Re-render from current state; a no-op when plotting is off |
| `psychometricCounts(IncludeAborts=, LevelTolerance=)` | The scored stimulus trials as per-level counts — see [below](#two-thresholds-reversals-and-a-psychometric-fit) |
| `fitPsychometric(...)` | Maximum-likelihood psychometric fit to those counts. Returned, never stored |
| `weightedThreshold(...)` | The corrected threshold of a weighted staircase. Returned; stored only under `ApplyWeightedCorrection` |
| `delete()` | `disablePlot()` then the base destructor |

### Static, pure

No session, no object, no figure — testable with numbers alone.

| Method | Role |
|---|---|
| `fitProportions(levels, numYes, numTotal, ...)` | The maximum-likelihood fit of `P(x) = γ + (1 − γ − λ)·F(x; α, β)` to binomial counts, by `fminsearch`. Options: `Shape` (`"Logistic"`, `"Normal"`, `"Weibull"`), `Direction`, `GuessRate`, `LapseRate`, `EstimateLapse`, `MaxLapse`, `ThresholdCriterion`, `CriterionScale` (`"relative"`, `"absolute"`), `StartAlpha`, `StartBeta`, `Bootstrap`, `ConfidenceLevel`, `RandomSeed`, `CurvePoints`, `MinResponseRange`, `MaxIterations`, `Quiet` |
| `psychometricFunction(x, alpha, beta, Shape=, GuessRate=, LapseRate=)` | Evaluate the function. Shapes and parameterization are `psychophysics.BestPEST`'s, so a threshold from either is comparable |
| `psychometricLevel(P, alpha, beta, ...)` | Its inverse: the level at an **absolute** response probability, `NaN` outside the asymptotes |
| `correctedReversalMean(values, isAscending, stepAfterYes, stepAfterNo, NumReversals=, ExpectedTarget=, TargetTolerance=)` | Hoover's (2025) estimator over a list of reversals |

### Protected and private

| Member | Role |
|---|---|
| `recomputeResults_()` | The reversal, threshold and block computation above |
| `emptyResults_()` | The cleared result struct |
| `afterRefresh_()` | When plotting is enabled, hands the redraw to `epsych.EventHub.deferFor` |
| `redrawIfEnabled_()` | The deferred half: redraws only if the plot is still enabled |
| `createPopOut_(container)` | A **second** `Staircase` over the same trials, seeded with this one's analysis settings (weighted ones included), identity, styling and `DATA` |
| `popOutHostContainer_()` | The axes this staircase is plotted into |
| `sessionVectors_()` | **Private.** The memoized per-trial vectors: values, response codes, one decode, and the stimulus and catch masks |
| `selectBalancedReversals_` | **Private static.** The balanced reversal selection both weighted paths share — and the one place the "why none were selected" sentence lives |
| `emptyFit_`, `emptyWeightedThreshold_` | **Private static.** Result skeletons, every field present, so a refusal has the same shape as a result |
| Plot helpers | `updatePlot_`, `updateThresholdOverlay_`, `updateSlidingThreshold_`, `setupDistributionAxes_`, `teardownDistributionAxes_`, `updateDistributionPlot_`, `syncDistributionYAxis_`, `updatePlotLimits_`, `updateLegend_`, `getPlotData_`, `setupPlotAxes_`, `applyAxesStyle_`, `createPlotContextMenu_`, `deletePlotGraphics_`, `updatePlotLabels_`, `yAxisLabel_`, `getTitleText_`, `directionColors_`, `responseCodeColors_`, `columnize_`, `attachPlotDestructionListeners_`, `onPlotFigureClose_` — each its own file in the class folder |

## Two thresholds: reversals and a psychometric fit

The same trials give two thresholds, and they answer different questions — **they are not redundant and should not be reconciled**:

| | `Results.Threshold` | `fitPsychometric().Threshold` |
|---|---|---|
| From | The last N reversals | Every scored trial at every level visited |
| Converges on | Whatever proportion the **step rule** targets — a symmetric 2-down-1-up settles near 70.7%, not 50% | The function's location, read at a criterion the caller names |
| Stored | On `Results`, live | **Returned, never stored** — a fit beside live trials is a stale number waiting to be read |

`psychometricCounts` is the seam that turns a session into `(Levels, NumYes, NumTotal)` — `[C.Levels' C.NumYes' C.NumTotal']` is exactly psignifit's data matrix, which is how the separate [behavior_analysis](https://github.com/dstolz/behavior_analysis) add-on's `behavior.fit.Psignifit` takes the same data. Scoring: on `StimulusTrialType` trials with exclusions removed, `Hit` is a yes and `Miss` a no; an abort is neither (counted in `NumAborted`) unless `IncludeAborts`; a code carrying both or neither is `NumUnscored`; a trial with no level is `NumUndefinedLevel`. The catch trials are counted alongside (`CatchFalseAlarmRate`), since `GuessFromCatchTrials=true` takes the lower asymptote from them.

`fitPsychometric` accepts `IncludeAborts`, `GuessFromCatchTrials` and `LevelTolerance`, and forwards every other option to `fitProportions` unchanged — 16 declarations that must repeat `fitProportions`' own, because MATLAB cannot inherit an `arguments` block. The reversal threshold joins the optimizer's starting points; it only ever *adds* a start, so a staircase with few reversals cannot drag the estimate.

The fit result carries `Alpha`, `Beta`, `Threshold`, `ThresholdCriterionAbsolute`, `ThresholdInRange`, the counts, a `Curve` (`x`, `P`), deviance and AIC, an optional bootstrap `CI`, and the flags to read **first**: `Converged`, `Identifiable`, `Separated`, `Message`.

- **A dataset that cannot support a fit is refused, not estimated.** Fewer than two distinct levels, every scored trial the same outcome, and complete separation (every "no" level below every "yes" — the slope is unbounded and the optimizer's stopping point is an artifact) set `Identifiable = false` with a `Message` naming the cause.
- **`ThresholdCriterion` is read between the asymptotes by default** (`CriterionScale = "relative"`), the only reading always reachable; `"absolute"` asks for "the 70.7% level", and is a deliberate `NaN` when that proportion lies outside the asymptotes.
- **Read the slope with care.** Levels a staircase visits are chosen in response to the subject, so a fit to adaptive data overstates the slope, and no Hessian standard error is offered at all.
- **A seeded bootstrap leaves the global random stream as it found it**, since a trial selector may be drawing from it.

Standing proof [tmp/smoke_test_staircase_fit.m](https://github.com/dstolz/epsych2/blob/master/tmp/smoke_test_staircase_fit.m), whose group 9 parses both `arguments` blocks.

## The weighted-staircase correction

A **weighted** (asymmetric-step, Kaernbach 1991) staircase steps a different distance after a yes than after a no — `cl_AppetitiveStimDetect` runs one whenever `Depth_StepOnHit` and `Depth_StepOnMiss` differ in magnitude. Its reversal mean is biased toward the tail of the psychometric function. `weightedThreshold` (the seam) over `correctedReversalMean` (the pure estimator) returns Hoover's (2025) balanced mean plus `(δ₋ − δ₊)/4`.

| Option | Default | Meaning |
|---|---|---|
| `StepAfterYes`, `StepAfterNo` | the `WeightedStepAfter*` properties | Stated steps, signed; `NaN` = find them |
| `StepFieldYes`, `StepFieldNo` | the `WeightedStepField*` properties | `DATA` fields holding the per-trial steps |
| `NumReversals` | `ThresholdFromLastNReversals` | Start from the last N, then balance |
| `LastReversal` | `Inf` | Treat the session as ending here — how each sliding block is corrected by the steps behind *its own* reversals |
| `StepTolerance` | `NaN` (one millionth of the largest step) | Two step samples within this are one step |
| `ExpectedTarget`, `TargetTolerance` | `NaN`, `0.01` | An assertion about the probability the steps target |

The result (`T`) has `Threshold`, `ReversalMean`, `Correction`, `ReversalStd`; the steps (`StepAfterYes`, `StepAfterNo`, `StepSource`, `StepConsistency`, `StepsConsistent`, `NumStepsYes/No`); the paper's quantities named for it (`StepDown` = δ₋, `StepUp` = δ₊, `StepRatio` = r, `TargetProbability` = ψ, `ExpectedTarget`, `TargetMatchesExpected`); the reversals (`NumReversals`, `NumAscending`, `NumDescending`, `NumUndefinedReversals`, `ReversalValues`, `ReversalUsed`, `ReversalIdx`); and `Valid` and `Message`. **Check `Valid` before reading `Threshold`.**

- **Steps are signed and named by the response that preceded them.** Written that way the correction is `-(stepAfterYes + stepAfterNo)/4` whichever way the parameter runs — mirroring the axis flips steps and correction together — so there is no `Direction` option.
- **Balance is enforced, not assumed.** On a ψ = 0.75 track the peaks alone sit near p = 0.86 and the troughs near 0.60, so one surplus reversal costs about what the correction removes; `selectBalancedReversals_` keeps the most recent k of each direction.
- **Steps are stated, read from a named field, or inferred — never auto-detected.** A guessed field name silently reads the wrong column. Inference takes the **mode** of the non-zero steps, so a step clamped at `Min`/`Max` cannot drag it, and reads only the steps behind the reversals used, so a coarse-then-fine track reports the fine steps.
- **Inconsistent steps are flagged, never refused.** Refusals are reserved for an impossible number — a zero or same-signed step, no reversals, one direction only, no way to find a step — and too little data is a refusal naming its cause, never a throw.
- **`ExpectedTarget` never moves the threshold.** It is there to catch a ratio wired backwards (0.25 for 0.75).
- Not for mAFC with few alternatives, lapse rates above 1/10, asymmetric psychometric functions (Weibull), or `gui.AdaptiveTraining`'s warped-space ladders.

Under `ApplyWeightedCorrection` the correction reaches **every** threshold the plot shows: `Results.Threshold`, and each sliding block, corrected by the steps behind its own reversals. The blocks are memoized on an unchanged input prefix (a block reads nothing past the next reversal's trial), or a 300-trial session paid about 60 ms a trial; the memo's prefix test is what makes it safe for a review seeking backward. A refusal is logged once at debug level, not once a trial. Standing proof [tmp/smoke_test_weighted_staircase.m](https://github.com/dstolz/epsych2/blob/master/tmp/smoke_test_weighted_staircase.m), whose Monte Carlo moves ψ = 0.75 from p = 0.794 to 0.759.

## The plot

`Plot` draws the stimulus track with step and reversal markers, the threshold line and band, and a title of the subject and box, the reversal count, and the latest threshold with the sliding blocks' min/median/mean/max. Under the weighted correction the title says so — `Corrected threshold (n/N rev, +corr)`, so a screenshot pasted into a notebook describes itself — and a refused correction reads `Corrected threshold: unavailable` rather than the threshold silently vanishing. The title keys on `Results.Weighted`, not on the flag, since the flag can be set before its recompute has run. It redraws on every refresh; during a session with deferral on, the redraw runs after the next trial is dispatched rather than while the subject waits (see [[Runtime-Performance]]).

The right-click menu:

| Item | Sets |
|---|---|
| Threshold Reversals ▸ N / Custom... | `ThresholdFromLastNReversals` |
| Threshold Formula ▸ Mean / Geometric Mean | `ThresholdFormula` |
| Apply Weighted Correction | `ApplyWeightedCorrection` |
| Show Steps / Show Reversals | the overlays |
| Show Sliding Threshold | `ShowSlidingThreshold` |
| Show Reversal Distribution / Show Sliding Threshold Distribution | `ShowDistribution` with `DistributionSource` |
| Open in Separate Window | `popOut()` |

**The distribution axes** is a horizontal histogram to the right of the track, on the track's own value axis (limits, ticks, direction and scale copied across after every redraw, not recomputed), with the mean and median as lines and the range as a capped bar. It is built by wrapping the staircase axes in a `[1 2]` grid that takes over its cell, and torn down by handing the axes back to its original parent and position — the host layout is never edited, which is what keeps it safe inside a paradigm's own GUI.

**Menu choices persist** per hosting figure and parameter (preference group `epsych2_psychophysics_Staircase`). Only a menu action saves, so a programmatic setting is never persisted. Display choices are restored for every staircase; the three **analysis** choices — reversal count, formula, weighted correction — are restored only for a staircase that follows a runtime, never over an offline caller's settings, which are the record of the analysis.

## Defaults that are decisions

- **Every analysis setting recomputes as it is set**, as `SessionMetrics`' do, so `Results` can never be stale beside the setting that defines it. `refresh_history` remains for `StimulusTrialType`, `CatchTrialType`, and a `DATA` field edited in place.
- **Holds and `NaN` steps are removed before reversals are looked for, not treated as steps.** Counting either as a direction would invent reversals; counting either as a *change* of direction would hide them.
- **A reversal is reported at the first stimulus trial of the extremum**, which reproduces the old convention exactly on a session with no holds.
- **`StaircaseDirection` negates the step signs rather than branching the detector.** `"Up"` and `"Down"` share one implementation.
- **Only `StimulusTrialType` trials participate.** `CatchTrialType` builds the catch mask for the plot and the fit's guess rate; steps, reversals and thresholds come from the stimulus trials alone.
- **An empty level reads `NaN`, one per trial.** `[DATA.(f)]` silently drops an empty value, sliding every later level onto the wrong trial and throwing from the `NewData` listener; a missing response code reads `0` (unscored), so that trial moves neither step.
- **Sliding blocks slide by one reversal**, so a best stretch is not split across two fixed blocks. The last-N threshold follows the track wherever it drifts late (fatigue, satiety); `MinBlockThreshold` is the best the subject managed at any point.
- **The weighted correction skips the uncorrected path rather than overwriting it**, or `GeometricMean` would log "threshold not shown" beside a threshold that is shown.
- **`sessionVectors_` memoizes, and `recomputeResults_` clears the memo first.** One plot update used to walk the whole session eight times; every refresh path arrives at the clear, so stale content cannot survive a recompute.
- **A pop-out is a sibling analysis, not a second view.** Threshold reversals, formula and the weighted settings are properties of the *analysis*; they are copied across, or a pop-out would show the uncorrected threshold beside a corrected embedded plot. It is handed `obj.DATA` before its first refresh, since online a fresh analysis holds no trials until the next `NewData`.
- **`disablePlot` deletes the figure only when this object created it**, so a staircase drawn into a behavior GUI's axes cannot take the GUI's window with it.
- **`stimulusValues` throws rather than returning empty when the field is missing.** A staircase over a parameter the protocol never wrote is a configuration error.

## Usage

```matlab
S = psychophysics.Staircase(RUNTIME, Parameter, Plot=true);
S = psychophysics.Staircase(DATA, Parameter, StaircaseDirection="Up");
S = psychophysics.Staircase(DATA, 'Depth');
fprintf('Threshold: %.3f\n', S.Results.Threshold);
```

Changing the threshold rule — each assignment recomputes on its own:

```matlab
S.ThresholdFromLastNReversals = 6;
S.ThresholdFormula = "GeometricMean";
```

Labelling an offline plot, excluding trials, and showing the distribution:

```matlab
S.Subject = "M7"; S.BoxID = 2; S.Unit = "dB";
S.ExcludedTrials = [1 4 7];   % triggers a refresh on its own
S.Plot(ax, ShowSteps=false, ShowDistribution=true, DistributionSource="SlidingThreshold");
S.popOut();                   % the same plot, larger, in a window of its own
```

The fitted threshold beside the reversal one:

```matlab
F = S.fitPsychometric(ThresholdCriterion=0.707, CriterionScale="absolute");
if F.Converged && F.Identifiable
    fprintf('reversal %.2f dB, fitted %.2f dB\n', S.Results.Threshold, F.Threshold);
end
C = S.psychometricCounts();
data = [C.Levels' C.NumYes' C.NumTotal'];     % psignifit's data matrix
```

A weighted staircase, read from the step fields the paradigm records:

```matlab
T = S.weightedThreshold(StepFieldYes='Depth_StepOnHit', StepFieldNo='Depth_StepOnMiss');
fprintf('corrected %.2f dB (reversal mean %.2f), targets p = %.3f\n', ...
    T.Threshold, T.ReversalMean, T.TargetProbability);

S.WeightedStepFieldYes = "Depth_StepOnHit";
S.WeightedStepFieldNo  = "Depth_StepOnMiss";
S.ApplyWeightedCorrection = true;             % Results.Threshold is now corrected
```

The pure estimator, with no session at all:

```matlab
T = psychophysics.Staircase.correctedReversalMean( ...
    [-18 -22 -19 -23 -20 -24], logical([1 0 1 0 1 0]), -2, 6);
T.Threshold          % -21 - (-2 + 6)/4 = -22
T.TargetProbability  % 0.75
```

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[psychophysics.Psych Class Reference|psychophysics.Psych-Class-Reference]] — the base class
- [[psychophysics.BestPEST Class Reference|psychophysics.BestPEST-Class-Reference]] · [[psychophysics.MLP Class Reference|psychophysics.MLP-Class-Reference]] — model-based threshold seeking; `psychometricFunction` shares BestPEST's shapes and parameterization
- [[psychophysics.Metrics Class Reference|psychophysics.Metrics-Class-Reference]] — `rateDenominator`, the aborts convention the fit and the counts follow
- [[gui.AdaptiveTraining Class Reference|gui.AdaptiveTraining-Class-Reference]] — the training window that steps an `hw.Parameter` after each outcome. It edits the parameter, not this analysis object
- [[gui.PopOut Class Reference|gui.PopOut-Class-Reference]] · [[epsych.BitMask Class Reference|epsych.BitMask-Class-Reference]]
- [[Training-and-Online-Analysis]] · [[Psychophysics-Framework]] · [[Trial-Selectors]]
- Offline analysis of many sessions: [behavior_analysis](https://github.com/dstolz/behavior_analysis), a separate repository
- Repo docs: [psychophysics_Staircase.md](https://github.com/dstolz/epsych2/blob/master/documentation/psychophysics/psychophysics_Staircase.md), [psychophysics_StaircaseFit.md](https://github.com/dstolz/epsych2/blob/master/documentation/psychophysics/psychophysics_StaircaseFit.md), [psychophysics_WeightedStaircase.md](https://github.com/dstolz/epsych2/blob/master/documentation/psychophysics/psychophysics_WeightedStaircase.md)
