# <img src="images/icons/analysis.svg" width="26" height="26" alt=""> `psychophysics.BestPEST` Class Reference

Maximum-likelihood threshold estimation by the Best PEST procedure — refits the psychometric function after every trial and places the next stimulus at the current estimate: [obj/+psychophysics/@BestPEST/BestPEST.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bpsychophysics/%40BestPEST/BestPEST.m).

This page is the class card. For the tuning guide and the pipeline walkthrough, read the repo doc linked at the bottom; for how the package fits together, [[Psychophysics-Framework]].

## Table of contents

- [Class diagram](#class-diagram)
- [Inheritance](#inheritance)
- [Properties](#properties)
- [Results](#results)
- [Methods](#methods)
- [The estimation pipeline](#the-estimation-pipeline)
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
        #parameterFieldName_()
        #bitMaskToTrialTypeValue_()
    }

    class BestPEST {
        +Range
        +PsychometricFunction
        +Slope
        +EstimateSlope
        +SlopeRange
        +SlopeGridResolution
        +TargetProbability
        +GuessRate
        +LapseRate
        +GridResolution
        +ConfidenceLevel
        +PositiveResponseBit
        +Results
        +ResetCount
        +reset()
        #recomputeResults_()
        #emptyResults_()
        -evaluatePsychFn_(x, theta, slope)
        -computeLogLikelihood_(levels, responses)
        -invertPsychFn_(Ptarget, theta, slope)
        -resolveRespCodeField_(data)
    }

    class BitMask {
        <<enumeration>>
        Hit
        TrialType_0
    }
    class TrialSelector {
        <<abstract>>
    }

    Psych <|-- BestPEST
    BestPEST ..> BitMask : PositiveResponseBit, StimulusTrialType
    TrialSelector ..> BestPEST : reads Results.NextLevel

    note for BestPEST "Every trial informs the estimate, not only reversals. The next stimulus goes at the ML threshold -- the point of maximum Fisher information."
```

`Psych` and `BestPEST` are in the `psychophysics` package, `BitMask` and `TrialSelector` in `epsych`; the diagram drops the prefixes.

## Inheritance

```matlab
classdef BestPEST < psychophysics.Psych
```

From [[psychophysics.Psych|psychophysics.Psych-Class-Reference]] it inherits the online/offline split, `DATA`, `ExcludedTrials`, `StimulusTrialType`/`CatchTrialType`, the parameter field resolution, and the refresh lifecycle. It has no plot of its own and does not adopt `gui.PopOut`.

```matlab
bp = psychophysics.BestPEST(RUNTIME, Parameter, Range=[-40 0]);  % online
bp = psychophysics.BestPEST(DATA, 'Depth', Range=[-40 0]);       % offline, computes now
```

## Properties

### The stimulus range

| Property | Default | Role |
|---|---|---|
| `Range` | `[0 1]` | `[min max]` of the independent variable. In practice **required** — the default is a placeholder, and a range too narrow to bracket the true threshold biases the estimate against its boundary |

### The psychometric model

| Property | Default | Role |
|---|---|---|
| `PsychometricFunction` | `"Logistic"` | `"Logistic"`, `"Normal"`, or `"Weibull"`. For Weibull, θ is the **scale** parameter (≈63% of the base CDF), not the 50% point |
| `Slope` | `1` | Fixed steepness; ignored when `EstimateSlope` is true |
| `EstimateSlope` | `false` | Estimate θ and slope jointly on a 2-D grid |
| `SlopeRange` | `[0.1 10]` | Slope search range; used only when `EstimateSlope` is true |
| `SlopeGridResolution` | `50` | Slope grid points; used only when `EstimateSlope` is true |
| `GuessRate` | `0` | Lower asymptote γ. Set `0.5` for 2AFC |
| `LapseRate` | `0` | Upper asymptote offset λ |

### Estimation control

| Property | Default | Role |
|---|---|---|
| `TargetProbability` | `0.5` | The probability `ThresholdAtTarget` reports. `0.75` is the standard 2AFC threshold |
| `GridResolution` | `1000` | Threshold grid points for the MLE |
| `ConfidenceLevel` | `0.95` | Coverage of the profile log-likelihood interval |

### Trial classification

| Property | Default | Role |
|---|---|---|
| `PositiveResponseBit` | `epsych.BitMask.Hit` | The bit that counts as a detected stimulus |
| `StimulusTrialType` / `CatchTrialType` | `TrialType_0` / `TrialType_1` | Inherited; only stimulus trials enter the estimate |

### Read-only

| Property | Role |
|---|---|
| `Results` | `SetAccess = protected`. See below |
| `ResetCount` | `Dependent`. The trial watermark set by the last `reset()`; trials at or below it are excluded |

## Results

| Field | Meaning |
|---|---|
| `NextLevel` | The next recommended stimulus level — the ML threshold estimate, clamped into `Range` |
| `ThresholdEstimate` | The ML estimate of the location/scale parameter θ |
| `ThresholdAtTarget` | The stimulus level yielding `TargetProbability`, from the analytic inverse |
| `SlopeEstimate` | The jointly estimated slope, or `[]` when `EstimateSlope` is false |
| `ConfidenceInterval`, `ConfidenceIntervalWidth` | Profile log-likelihood bounds on θ, and their width |
| `Grid`, `LogLikelihood` | The θ grid and the normalized log-likelihood over it (`max = 0`) |
| `TrialCount`, `StimulusLevels`, `Responses` | The trials the estimate was built from |

## Methods

| Method | Role |
|---|---|
| `BestPEST(source, Parameter, ...)` | Constructor. Every property above is a name-value option, plus `StimulusTrialType`, `CatchTrialType` and `ExcludedTrials`. Offline it refreshes immediately |
| `reset()` | Restart estimation without deleting `DATA`: watermark every current trial and set `NextLevel` to `max(Range)`. Other result fields are left as they were |

### Protected and private

| Member | Role |
|---|---|
| `recomputeResults_()` | The full pipeline below; its own file |
| `emptyResults_()` | The cleared result struct, with `NextLevel = max(Range)` |
| `evaluatePsychFn_(x, theta, slope)` | P(x; θ, slope) with γ and λ applied; broadcast-compatible |
| `computeLogLikelihood_(levels, responses)` | Grid MLE — 1-D on θ, or 2-D on θ×slope — plus the profile CI |
| `invertPsychFn_(Ptarget, theta, slope)` | Analytic inverse: the x at a target probability |
| `resolveRespCodeField_(data)` | `'RespCode'`, `'ResponseCode'`, or `''` |

## The estimation pipeline

`recomputeResults_` runs on every `NewData` event:

```text
DATA
 └─ drop trials at or below resetCount_
     └─ keep StimulusTrialType trials
         └─ extract stimLevels (Value containers unwrapped) and binary responses
             └─ computeLogLikelihood_  ->  logL, thetaGrid, slopeGrid, ci
                 └─ argmax(logL)       ->  ThresholdEstimate [, SlopeEstimate]
                     ├─ clamp to Range ->  NextLevel
                     └─ invertPsychFn_ ->  ThresholdAtTarget
```

The stimulus mask comes from an explicit `TrialType` field when `DATA` has one, and from `epsych.BitMask.decode` of the response codes otherwise. Any step that cannot proceed — nothing past the watermark, no stimulus trials, no parameter field, no response-code field — assigns the empty result and returns, so `NextLevel` falls back to `max(Range)` rather than to a stale estimate.

`logL` is shifted so `max(logL) = 0`. That improves numerical stability and makes the CI threshold a fixed value, `-chi2inv(ConfidenceLevel,1)/2`.

## Defaults that are decisions

- **`NextLevel` is always the ML threshold θ, whatever `TargetProbability` says.** θ is the point of maximum Fisher information — the most informative place to spend the next trial. `ThresholdAtTarget` is a reporting output only, and the two are different numbers whenever the target is not the 50% point.
- **`NextLevel` is clamped into `Range`, and the empty result seeds it at `max(Range)`.** Before any trial the procedure starts at the loudest, easiest end.
- **`reset()` is a watermark, not a deletion.** `resetCount_` is a lower-bound index into `DATA`; the trials before it stay in the file and in every other analysis, and the watermark cannot be moved backward. Repeated resets are additive — only the most recent one applies.
- **`reset()` does not refresh.** It sets the watermark and `NextLevel` and returns, leaving the other result fields as they were until the next `NewData`. ([[psychophysics.MLP|psychophysics.MLP-Class-Reference]]'s `reset` does call `refresh`, because it also has staircase state to rebuild.)
- **A missing prerequisite yields the empty result, not an error.** No trials past the watermark, no stimulus trials, no parameter field, no response code — each returns `NextLevel = max(Range)`, so a misconfigured session restarts at the easy end rather than throwing inside a trial callback.
- **The positive response is one named bit.** `PositiveResponseBit` defaults to `Hit`, so a paradigm that scores detection differently names its own bit rather than teaching the estimator about outcomes.
- **`EstimateSlope` is off by default.** A fixed slope converges faster but assumes a value; estimating it jointly makes no assumption and costs trials. The 2-D grid is `GridResolution × SlopeGridResolution`, so turning it on multiplies the work per trial.
- **`GuessRate` is a property rather than an inference.** A 2AFC subject is right half the time by chance, and nothing in the trial record says which paradigm this is.
- **There is no automatic stopping.** `ConfidenceIntervalWidth` narrows as trials accumulate and is the intended stopping criterion — "stop when the CI is under 2 dB" — but the decision belongs to the caller.

## Usage

```matlab
bp = psychophysics.BestPEST(RUNTIME, Parameter, Range=[-40 0]);
nextLevel = bp.Results.NextLevel;
```

2AFC, reporting the 75% point rather than θ:

```matlab
bp = psychophysics.BestPEST(DATA, 'Depth', Range=[-40 0], ...
    GuessRate=0.5, TargetProbability=0.75);
bp.Results.ThresholdAtTarget
bp.Results.ConfidenceIntervalWidth      % a stopping criterion
```

Restarting mid-session without losing the record:

```matlab
bp.reset();              % watermark; NextLevel returns to max(Range)
bp.ResetCount            % how many trials are now excluded
```

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[psychophysics.Psych Class Reference|psychophysics.Psych-Class-Reference]] — the base class
- [[psychophysics.MLP Class Reference|psychophysics.MLP-Class-Reference]] — the three-parameter Bayesian alternative, which also estimates slope and lapse
- [[psychophysics.Staircase Class Reference|psychophysics.Staircase-Class-Reference]] — reversal averaging, when no psychometric model is wanted
- [[epsych.TrialSelector Class Reference|epsych.TrialSelector-Class-Reference]] — where `NextLevel` is consumed
- [[epsych.BitMask Class Reference|epsych.BitMask-Class-Reference]]
- [[Trial-Selectors]] · [[Training-and-Online-Analysis]] · [[Psychophysics-Framework]]
- Repo doc: [psychophysics_BestPEST.md](https://github.com/dstolz/epsych2/blob/master/documentation/psychophysics/psychophysics_BestPEST.md)

Pentland A (1980). Maximum likelihood estimation: the best PEST. *Perception & Psychophysics* 28(4):377–379.
