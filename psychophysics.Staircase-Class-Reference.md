# <img src="images/icons/analysis.svg" width="26" height="26" alt=""> `psychophysics.Staircase` Class Reference

Reversal detection and threshold estimation for an adaptive staircase, with an optional self-refreshing plot: [obj/+psychophysics/@Staircase/Staircase.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bpsychophysics/%40Staircase/Staircase.m).

This page is the class card. For the operator's view of training tools, read [[Training-and-Online-Analysis]]; for the long-form workflow notes, the repo doc linked at the bottom.

## Table of contents

- [Class diagram](#class-diagram)
- [Inheritance](#inheritance)
- [Properties](#properties)
- [Results](#results)
- [How a reversal is found](#how-a-reversal-is-found)
- [Methods](#methods)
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
        +Parameter
        +ExcludedTrials
        +StimulusTrialType
        +refresh()
        #recomputeResults_()*
        #trialTypeMasks_()
    }

    class PopOut {
        <<abstract>>
        +popOut()
        #createPopOut_(container)*
        #popOutHostContainer_()
    }

    class Staircase {
        +StaircaseDirection
        +ThresholdFromLastNReversals
        +ThresholdFormula
        +ConvertToDecibels
        +LineColor
        +StepColor
        +NeutralColor
        +ReversalColor
        +ThresholdColor
        +MarkerSize
        +StepMarkerSize
        +ReversalMarkerSize
        +ShowSteps
        +ShowReversals
        +Results
        +stimulusValues
        +refresh_history()
        +Plot(ax, options)
        +disablePlot()
        +refreshPlot()
        #recomputeResults_()
        #emptyResults_()
        #afterRefresh_()
        #createPopOut_(container)
        -sessionVectors_()
        -updatePlot_()
        -updateThresholdOverlay_()
        -getPlotData_()
    }

    Psych <|-- Staircase
    PopOut <|-- Staircase

    note for Staircase "sessionVectors_ memoizes the per-trial vectors on trial count, dB conversion, exclusions and trial-type selection. recomputeResults_ clears it first -- every refresh path arrives there."
```

`Psych` and `Staircase` are in the `psychophysics` package and `PopOut` is `gui.PopOut`; the diagram drops the prefixes.

## Inheritance

```matlab
classdef Staircase < psychophysics.Psych & gui.PopOut
```

| Superclass | Buys |
|---|---|
| [[psychophysics.Psych|psychophysics.Psych-Class-Reference]] | Online/offline construction, `DATA`, `ExcludedTrials`, trial-type masks, the local `Events` hub, and the refresh lifecycle |
| [[gui.PopOut|gui.PopOut-Class-Reference]] | "Open in Separate Window" on the plot's right-click menu, and `popOut()` |

```matlab
S = psychophysics.Staircase(RUNTIME, Parameter);   % online: follows NewData
S = psychophysics.Staircase(DATA, 'Depth');        % offline: computes immediately
```

Both leading arguments are **required** — unlike the other subclasses, neither has a default.

## Properties

### Analysis

| Property | Attributes | Default | Role |
|---|---|---|---|
| `StaircaseDirection` | `SetObservable`, `"Up"` \| `"Down"` | `"Down"` | The reversal convention. `"Up"` negates the step signs before reversal detection |
| `ThresholdFromLastNReversals` | `SetObservable`, positive integer | `12` | How many of the most recent reversals the threshold averages |
| `ThresholdFormula` | `SetObservable`, `"Mean"` \| `"GeometricMean"` | `"Mean"` | Arithmetic or geometric mean of those reversal values |
| `ConvertToDecibels` | `SetObservable`, `logical` | `false` | Convert stimulus values with `20*log10(x)`, with `x <= 0` becoming `NaN`. Also on the plot's right-click menu |

`ThresholdFromLastNReversals` and `ThresholdFormula` are **properties only** — they are not in the constructor's `arguments` block. Set them after construction and call `refresh()`.

Inherited and relevant: `Parameter`, `ExcludedTrials`, `StimulusTrialType` (default `TrialType_0`), `CatchTrialType` (default `TrialType_1`), `Bits`, `BitColors`.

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

The accent colors deliberately avoid the reserved response-outcome hues — the green, red, blue and orange `epsych.BitMask` uses — so an overlay never reads as an outcome.

### Computed

| Property | Role |
|---|---|
| `Results` | `SetAccess = protected`. See below |
| `stimulusValues` | `Dependent`. The tracked parameter's value per trial, dB-converted when configured. Throws `<class>:MissingParameterField` when `DATA` lacks the field |

## Results

| Field | Contents |
|---|---|
| `StimulusTrialIdx` | Indices of the trials the staircase was computed over — `StimulusTrialType` trials, minus exclusions |
| `StepDirection` | Per-trial step sign (`-1`, `0`, `+1`, `NaN`), the length of the whole session, filled only at stimulus trials |
| `ReversalIdx` | Trial indices where the track turned |
| `ReversalDirection` | The sign the track turned *to* at each reversal |
| `ReversalCount` | `numel(ReversalIdx)` |
| `Threshold`, `ThresholdStd` | Mean (or geometric mean) and standard deviation of the last `ThresholdFromLastNReversals` reversal values |

With no `DATA`, every field is empty except `ReversalCount`, which is `0`.

## How a reversal is found

`recomputeResults_` is one pass:

1. Clear the session memo — the trials behind it, or their content, may have changed.
2. Take the stimulus-trial mask and the stimulus values from `sessionVectors_`.
3. `sd = sign(diff(stimValues))` over the stimulus trials only, negated when `StaircaseDirection` is `"Up"`.
4. Reduce to the **nonzero, non-`NaN`** steps, and mark a reversal wherever consecutive members of that reduced sequence differ.
5. Average the last N reversal values.

Step 4 is the whole subtlety. A hold (`sd == 0`) happens legitimately when the controller repeats a value after an abort or a catch outcome, and a `NaN` step arises from `ConvertToDecibels` on a nonpositive value. Neither may create a reversal, and neither may mask one. The reversal is reported at the **first** stimulus trial of the extremum, which matches the convention that held before holds were handled.

## Methods

| Method | Role |
|---|---|
| `Staircase(RUNTIME\|DATA, Parameter, ...)` | Constructor. Options: `StimulusTrialType`, `CatchTrialType`, `StaircaseDirection`, `ConvertToDecibels`, `Plot`, `PlotAxes`, `ExcludedTrials`, `ShowSteps`, `ShowReversals`. Offline it refreshes immediately |
| `refresh_history()` | Alias for `refresh()`, kept for offline code written against the older name |
| `Plot(ax, ShowSteps=, ShowReversals=)` | Enable plotting. With an empty `ax` a `uifigure`/`uiaxes` is created and **owned** |
| `disablePlot()` | Release graphics and listeners; deletes the figure only if this object created it |
| `refreshPlot()` | Re-render from current state; a no-op when plotting is off |
| `delete()` | `disablePlot()` then the base destructor |

### Protected and private

| Member | Role |
|---|---|
| `recomputeResults_()` | The reversal and threshold computation above |
| `emptyResults_()` | The cleared result struct |
| `afterRefresh_()` | Redraw when plotting is enabled |
| `createPopOut_(container)` | A **second** `Staircase` over the same trials, seeded with this one's settings and `DATA` |
| `popOutHostContainer_()` | The axes this staircase is plotted into |
| `sessionVectors_()` | The memoized per-trial vectors: values, response codes, one decode, and the stimulus and catch masks |
| `updatePlot_`, `updateThresholdOverlay_`, `updatePlotLimits_`, `updateLegend_`, `getPlotData_`, `setupPlotAxes_`, `applyAxesStyle_`, `createPlotContextMenu_`, `deletePlotGraphics_`, `updatePlotLabels_`, `yAxisLabel_`, `getTitleText_`, `directionColors_`, `responseCodeColors_`, `columnize_`, `attachPlotDestructionListeners_`, `onPlotFigureClose_` | Plot helpers, each its own file in the class folder |

## Defaults that are decisions

- **Holds and `NaN` steps are removed before reversals are looked for, not treated as steps.** A controller that repeats a value after an abort or a catch trial produces a zero step; a `ConvertToDecibels` on a nonpositive value produces a `NaN` one. Counting either as a direction would invent reversals; counting either as a *change* of direction would hide them.
- **A reversal is reported at the first stimulus trial of the extremum**, which reproduces the old convention exactly on a session with no holds.
- **`StaircaseDirection` negates the step signs rather than branching the detector.** `"Up"` and `"Down"` share one implementation, so a change to reversal detection cannot apply to one convention and not the other.
- **Only `StimulusTrialType` trials participate.** `CatchTrialType` is carried as configuration and used to build the catch mask for the plot, but step direction, reversals and thresholds are computed over the stimulus trials alone.
- **`sessionVectors_` memoizes, and `recomputeResults_` clears the memo first.** One plot update used to walk the whole session eight times — the values extracted for the points, again for the threshold, again to count trials, and the response codes decoded once per trial-type mask and once per plotted series. The key is trial count, dB conversion, exclusions, and the two trial-type selections; every refresh path arrives at the clear, so stale content cannot survive a recompute.
- **The single decode is handed to `trialTypeMasks_`.** With no explicit `TrialType` field in `DATA` the masks would otherwise pay for a second whole-session decode.
- **The accent colors avoid the outcome palette.** Green, red, blue and orange mean Hit, Miss, Correct Reject and False Alarm on these plots; a threshold band in one of them would read as an outcome.
- **A pop-out is a sibling analysis, not a second view.** Threshold reversals, formula, and the dB axis are properties of the *analysis*, so sharing one object would make a change in the pop-out rewrite the embedded plot as well. It is handed `obj.DATA` before its first refresh, since online a fresh analysis holds no trials until the next `NewData`.
- **`disablePlot` deletes the figure only when this object created it**, so a staircase drawn into a behavior GUI's axes cannot take the GUI's window with it.
- **`stimulusValues` throws rather than returning empty when the field is missing.** A staircase over a parameter the protocol never wrote is a configuration error, and `throwAsCaller` points the error at the caller.

## Usage

```matlab
S = psychophysics.Staircase(RUNTIME, Parameter, Plot=true);
S = psychophysics.Staircase(DATA, Parameter, StaircaseDirection="Up");
S = psychophysics.Staircase(DATA, 'Depth');
fprintf('Threshold: %.3f\n', S.Results.Threshold);
```

Changing the threshold rule — neither is a constructor option, so refresh afterwards:

```matlab
S.ThresholdFromLastNReversals = 6;
S.ThresholdFormula = "GeometricMean";
S.refresh();
```

Excluding trials, and plotting into an existing axes during offline review:

```matlab
S.ExcludedTrials = [1 4 7];   % triggers a refresh on its own
S.Plot(ax, ShowSteps=false, ShowReversals=true);
S.popOut();                   % the same plot, larger, in a window of its own
```

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[psychophysics.Psych Class Reference|psychophysics.Psych-Class-Reference]] — the base class
- [[psychophysics.BestPEST Class Reference|psychophysics.BestPEST-Class-Reference]] · [[psychophysics.MLP Class Reference|psychophysics.MLP-Class-Reference]] — model-based threshold seeking, when reversal averaging is not efficient enough
- [[gui.StaircaseTraining Class Reference|gui.StaircaseTraining-Class-Reference]] — the operator panel for step sizes and limits. It edits the `hw.Parameter` a staircase moves, not this analysis object
- [[gui.PopOut Class Reference|gui.PopOut-Class-Reference]] · [[epsych.BitMask Class Reference|epsych.BitMask-Class-Reference]]
- [[Training-and-Online-Analysis]] · [[Psychophysics-Framework]] · [[Trial-Selectors]]
- Repo doc: [psychophysics_Staircase.md](https://github.com/dstolz/epsych2/blob/master/documentation/psychophysics/psychophysics_Staircase.md)
