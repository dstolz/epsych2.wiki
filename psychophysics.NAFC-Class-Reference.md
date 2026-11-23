# <img src="images/icons/analysis.svg" width="26" height="26" alt=""> `psychophysics.NAFC` Class Reference

N-alternative forced choice analysis — choice functions, proportion correct against 1/N, and a confusion matrix — with customizable, self-refreshing plotting: [obj/+psychophysics/@NAFC/NAFC.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bpsychophysics/%40NAFC/NAFC.m).

This page is the class card. For the worked paradigm, read [[Two-AFC-Task]]; for the long-form rationale, the repo doc linked at the bottom.

## Table of contents

- [Class diagram](#class-diagram)
- [Inheritance](#inheritance)
- [The forced-choice bit encoding](#the-forced-choice-bit-encoding)
- [Where the per-trial facts come from](#where-the-per-trial-facts-come-from)
- [Properties](#properties)
- [Results](#results)
- [Methods](#methods)
- [Plotting](#plotting)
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
        +refresh()
        #recomputeResults_()*
        #afterRefresh_()
    }

    class PopOut {
        <<abstract>>
        +popOut()
        #createPopOut_(container)*
        #popOutHostContainer_()
    }

    class NAFC {
        +NumAlternatives
        +ChoiceField
        +CorrectField
        +ChoiceLabels
        +ChoiceColors
        +PerformanceColor
        +ChanceColor
        +MarkerSize
        +LineWidth
        +ShowChance
        +PlotType
        +Results
        +Plot(ax, options)
        +disablePlot()
        +refreshPlot()
        +alternativeLabels()
        +alternativeColors()
        #recomputeResults_()
        #afterRefresh_()
        #redrawIfEnabled_()
        #createPopOut_(container)
        -choiceValues_(n)
        -correctValues_(n)
        -abortMask_(n)
        -bitIndexValues_(n, bits)
        -stimulusValues_(n)
        -resolveNumAlternatives_(choice, correct)
        -updatePlot_()
        -drawChoicePlot_(ax, R)
        -drawPerformancePlot_(ax, R)
        -drawConfusionPlot_(ax, R)
    }

    class BitMask {
        <<enumeration>>
        Choice_0
        Hit
        Miss
        Abort
        TrialType_0
    }

    Psych <|-- NAFC
    PopOut <|-- NAFC
    NAFC ..> BitMask : decodes Choice_* and TrialType_*

    note for NAFC "Correctness is choice == correct, NEVER re-derived from the Hit/Miss bits -- which is what lets it score a rig that wrote only Choice_*."
```

`Psych` and `NAFC` are in the `psychophysics` package, `PopOut` in `gui`, `BitMask` in `epsych`; the diagram drops the prefixes.

## Inheritance

```matlab
classdef NAFC < psychophysics.Psych & gui.PopOut
```

| Superclass | Buys |
|---|---|
| [[psychophysics.Psych|psychophysics.Psych-Class-Reference]] | Online/offline construction, `DATA` (changed offline through `setData`), `ExcludedTrials`, per-trial response-code decoding, the local `Events` hub, and the `refresh` → `recomputeResults_` → `afterRefresh_` lifecycle |
| [[gui.PopOut|gui.PopOut-Class-Reference]] | "Open in Separate Window" on the plot's right-click menu, and `popOut()` |

```matlab
A = psychophysics.NAFC(RUNTIME, Parameter);      % online: follows NewData
A = psychophysics.NAFC(Data, 'SignedContrast');  % offline: a saved DATA struct array
```

## The forced-choice bit encoding

This class **defines** the encoding, and it is not the detection one. Every alternative is a response, so no outcome name may carry the side.

| Bit | Meaning |
|---|---|
| `Choice_k` | Which alternative was chosen, `k = 0..5`. Set on every trial the subject answered, and only those — the **only** bit carrying which one |
| `Hit` | That choice was the correct alternative |
| `Miss` | The subject chose, and chose wrong |
| `Abort` | A response arrived **before** the response window opened |
| *(no outcome bit)* | No response at all: **Undefined**. The absence is the encoding — it is what separates "never chose" from `Miss` |
| `TrialType_k` | The trial's category — stimulus, catch, remind, whatever the paradigm defines. A property of the trial, independent of the response |
| `Reward` / `Punish` | The contingency the paradigm delivered. Experimental design, not scoring: include them when one was given, omit them otherwise |

A rightward choice is `Choice_1 + Hit` when right was correct and `Choice_1 + Miss` when it was not. Correct is `Hit` and only `Hit`, which is what makes proportion correct read the same for a 2AFC and a 4AFC.

`CorrectReject` and `FalseAlarm` name what a subject does when there is nothing to respond to. They belong to detection and are **never used in an N-AFC** — which is also why [[psychophysics.SessionMetrics|psychophysics.SessionMetrics-Class-Reference]] does not apply here, and why `TwoAFCBehaviorGUI` has no `gui.components.SessionPerformance` panel.

## Where the per-trial facts come from

Each trial needs three things; each has a default route and an override.

| Fact | Default route | Override |
|---|---|---|
| Chosen alternative | `Choice_0`..`Choice_5` decoded from `RespCode` | `ChoiceField` names a `DATA` field holding the 0-based choice; negative means no answer |
| Correct alternative | the `TrialType` `DATA` field | `CorrectField` names another field; with no such field, `TrialType_*` bits from `RespCode` |
| Stimulus value | the tracked `Parameter`, as in every `psychophysics.Psych` | may be empty — session totals and the confusion matrix need no value, only the by-value curves do |

The bit route stops at **6 alternatives**; a `ChoiceField` supports any N. The `TrialType_*` fallback for the correct alternative is valid **only where the trial's category IS the correct alternative** — as in `examples/two_afc`, whose trials are left-target or right-target. A paradigm whose types are stimulus/catch/remind must name a `CorrectField`.

## Properties

| Property | Attributes | Default | Role |
|---|---|---|---|
| `NumAlternatives` | `SetObservable`, nonnegative integer | `0` | `0` auto-detects N from the data; `>= 2` pins it |
| `ChoiceField` | `SetObservable`, `string` | `""` | `DATA` field with the chosen alternative; empty decodes the `Choice_*` bits |
| `CorrectField` | `SetObservable`, `string` | `"TrialType"` | `DATA` field with the correct alternative |
| `ChoiceLabels` | `SetObservable`, `string` array | empty | Display names per alternative; padded with `"Choice k"` |
| `ChoiceColors` | `SetObservable`, `string` array | empty | Hex color per alternative; padded from the toolbox `Choice_*` palette, cycled |
| `PerformanceColor` | `SetObservable` | `"#0f7c8a"` | The proportion-correct curve |
| `ChanceColor` | `SetObservable` | `"#999999"` | The 1/N reference line |
| `MarkerSize` / `LineWidth` | `SetObservable` | `42` / `1.5` | Curve styling |
| `ShowChance` | `SetObservable`, `logical` | `true` | Draw the 1/N reference on the curve plots |
| `PlotType` | `SetObservable, AbortSet`, one of `"choice"`, `"performance"`, `"confusion"` | `"choice"` | Which picture. Its setter redraws a live plot |
| `Results` | `SetAccess = protected` | skeleton | See below |

Inherited and relevant: `Parameter`, `ExcludedTrials`, `StimulusTrialType`, `CatchTrialType`, `Bits`, `BitColors`.

## Results

Recomputed on every refresh — each `NewData` event online.

| Field | Meaning |
|---|---|
| `NumAlternatives`, `ChanceLevel` | N and 1/N |
| `NumTrials`, `NumAnswered`, `NumUnanswered`, `NumInvalid` | Session counts over included trials |
| `NumAborted`, `AbortRate` | Trials carrying the `Abort` bit — answered before the window opened. Zero when the rig recorded no response codes |
| `NumNoResponse`, `NoResponseRate` | The rest of the unanswered trials: no outcome bit at all |
| `PercentCorrect` | Fraction correct over answered trials with a known correct alternative |
| `Choice`, `CorrectAlternative`, `IsCorrect`, `Included` | Per-trial vectors; `NaN` = no answer or unscored |
| `ChoiceTotals`, `ChoiceProportion`, `ChoiceBias` | Per-alternative totals; bias is proportion − 1/N |
| `ConfusionCount`, `ConfusionRate` | N×N, rows = correct alternative, columns = chosen; rates row-normalized |
| `Values`, `NumByValue` | Unique tracked-parameter values with an answer, and answered counts |
| `CorrectCount`, `CorrectRate` | Proportion correct per value |
| `ChoiceCount`, `ChoiceRate` | N×V: P(chose k) per value — for a 2AFC over a signed stimulus, the psychometric choice functions |

`emptyResults_` fills every field before the first trial, so a display can read `Results.ChanceLevel` immediately.

## Methods

| Method | Role |
|---|---|
| `NAFC(source, Parameter, ...)` | Constructor. Options mirror the properties, plus `ExcludedTrials`, `Plot`, `PlotAxes`, `PlotType`, `ShowChance`. Calls `refresh()` before optionally plotting |
| `Plot(ax, PlotType=, ShowChance=)` | Enable plotting. With an empty `ax` a `uifigure`/`uiaxes` is created and **owned** |
| `disablePlot()` | Release graphics and listeners; deletes the figure only if this object created it |
| `refreshPlot()` | Re-render from current results; a no-op when plotting is off. Call it after changing a style property outside the context menu |
| `alternativeLabels()` | 1×N display names — `ChoiceLabels` padded with `"Choice k"` |
| `alternativeColors()` | 1×N hex colors — `ChoiceColors` padded from `epsych.BitMask.getDefaultColors(getChoices)`, cycled past its end |
| `delete()` | `disablePlot()` then the base destructor |

### Protected and private

| Member | Role |
|---|---|
| `recomputeResults_()` | The whole computation: exclusions, choice, correct, value, N resolution, invalid drop, counts, confusion, by-value curves |
| `afterRefresh_()` | When plotting is enabled, hands the redraw to `epsych.EventHub.deferFor` rather than drawing at once |
| `redrawIfEnabled_()` | The deferred half: redraws only if the plot is still enabled when its turn comes |
| `createPopOut_(container)` | A **second** `NAFC` over the same trials, seeded with this one's settings and this one's `DATA` |
| `popOutHostContainer_()` | The axes this analysis is plotted into |
| `choiceValues_`, `correctValues_`, `stimulusValues_` | The three per-trial fact routes |
| `abortMask_(n)` | Trials carrying the `Abort` bit, padded to n |
| `bitIndexValues_(n, bits)` | 0-based index from a family of one-hot bits; the **lowest set bit wins**, no bit set stays `NaN` |
| `resolveNumAlternatives_` | The property when `>= 2`, else `max(2, largest alternative mentioned + 1)` |
| `updatePlot_`, `drawChoicePlot_`, `drawPerformancePlot_`, `drawConfusionPlot_`, `drawChanceLine_`, `applyAxesStyle_`, `createPlotContextMenu_`, `attachPlotDestructionListeners_`, `onPlotFigureClose_` | Plot helpers, each its own file in the class folder |

## Plotting

Plotting is optional, and once enabled the plot redraws itself on every refresh. The redraw is **display work**: during a session with deferral on, the hub runs it once the next trial has been dispatched rather than while the subject waits through the trial boundary; offline, or outside a boundary, it runs at once. The analysis itself — `Results` — is never deferred (see [[Runtime-Performance]]).

| `PlotType` | Draws |
|---|---|
| `"choice"` (default) | One curve per alternative: P(chose k) against the tracked value, with the 1/N chance line. For a 2AFC over a signed stimulus this **is** the psychometric function |
| `"performance"` | Proportion correct against the tracked value |
| `"confusion"` | The confusion matrix as a heatmap, row-normalized color with raw counts in the cells; never-presented alternatives render transparent rather than as fake zeros |

The right-click menu switches type and offers **Open in Separate Window**. An embedded axes being destroyed disables the plot automatically.

## Defaults that are decisions

- **Correctness is `choice == correct`, never the `Hit`/`Miss` bits.** That is what lets this class score a session whose rig wrote only the `Choice_*` bits — an on-board state machine that cannot see which alternative was correct, as `teensy.Templates.twoAFC_` cannot.
- **`NumAlternatives = 0` auto-detects; a fixed N drops out-of-range trials rather than growing.** With N pinned, a trial mentioning an alternative outside `0..N-1` is a recording error, not an extra alternative: it goes into `Results.NumInvalid`, is dropped, and the chance level stays 1/N. Auto-detection never returns fewer than 2.
- **Aborts and no-responses are counted apart.** An `Abort` is a response that came too early, so the bit is the only record of it; a trial that simply lapsed carries no outcome bit at all. A session whose rig wrote no response codes reports every unanswered trial as a no-response, which is the safe reading.
- **`Parameter` may be empty.** The session totals and the confusion matrix need no tracked value; only the by-value curves do, and they simply come back empty.
- **The `Choice_*` bit route caps at 6 alternatives.** A `ChoiceField` is the route for anything wider, and for a rig that records the choice as a number rather than a bit.
- **A pop-out is a sibling analysis, not a second view.** The plot's settings — type, chance line, colors — are properties of the *analysis*, so sharing one object would make a change in the pop-out rewrite the embedded plot as well.
- **The pop-out is handed `obj.DATA` before its first refresh.** Online, a fresh analysis holds no trials until the next `NewData`, so the window would otherwise open on an empty axes.
- **`PlotType` is `AbortSet`.** `Plot` assigns through the property to keep the setter's redraw path, and an unchanged type falls through to the explicit `updatePlot_` that follows.
- **`disablePlot` deletes the figure only when this object created it.** An analysis drawn into a behavior GUI's axes must not take the GUI's window with it.

## Usage

Offline, from a saved 2AFC session file:

```matlab
S = load(datafile);
A = psychophysics.NAFC(S.Data, 'SignedContrast', ...
    NumAlternatives=2, ChoiceField="ChoiceSide", ChoiceLabels=["Left","Right"]);
disp(A.Results.PercentCorrect)
A.Plot();                          % choice functions in a window of its own
A.PlotType = "confusion";          % which side gets confused with which
```

Online, inside a [[gui.BehaviorGUI|gui.BehaviorGUI-Class-Reference]] subclass:

```matlab
function p = createPsych(obj, R)
    p = psychophysics.NAFC(R, obj.P.SignedContrast, NumAlternatives=2, ...
        ChoiceField="ChoiceSide", ChoiceLabels=["Left","Right"]);
end
% ...and in build():
obj.Psych.Plot(ax, PlotType="choice");
```

Everything in one call, with the plot up from construction:

```matlab
A = psychophysics.NAFC(RUNTIME, Parameter, NumAlternatives=2, ...
    ChoiceField="ChoiceSide", ChoiceLabels=["Left","Right"], Plot=true);
A.popOut();                        % a second window over the same trials
```

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[psychophysics.Psych Class Reference|psychophysics.Psych-Class-Reference]] — the base class
- [[psychophysics.SessionMetrics Class Reference|psychophysics.SessionMetrics-Class-Reference]] — the detection summary that does *not* apply to a forced choice
- [[psychophysics.Detection Class Reference|psychophysics.Detection-Class-Reference]] — the detection counterpart
- [[gui.PopOut Class Reference|gui.PopOut-Class-Reference]] · [[gui.BehaviorGUI Class Reference|gui.BehaviorGUI-Class-Reference]]
- [[epsych.BitMask Class Reference|epsych.BitMask-Class-Reference]] — `getChoices`, `getResponses`, `getTrialTypes`
- [[Two-AFC-Task]] · [[Psychophysics-Framework]] · [[Behavior-GUI-Components]]
- Repo doc: [psychophysics_NAFC.md](https://github.com/dstolz/epsych2/blob/master/documentation/psychophysics/psychophysics_NAFC.md)
