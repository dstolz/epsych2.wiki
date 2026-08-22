# <img src="images/icons/analysis.svg" width="26" height="26" alt=""> `psychophysics.MLP` Class Reference

Three-parameter Bayesian maximum-likelihood estimation of a psychometric function — threshold, slope and lapse rate — placing each trial at a sweet point: [obj/+psychophysics/@MLP/MLP.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bpsychophysics/%40MLP/MLP.m).

This page is the class card. For the tuning guide and the sweet-point derivation, read the repo doc linked at the bottom; for how the package fits together, [[Psychophysics-Framework]].

## Table of contents

- [Class diagram](#class-diagram)
- [Inheritance](#inheritance)
- [Properties](#properties)
- [Results](#results)
- [Sweet points and how the next level is chosen](#sweet-points-and-how-the-next-level-is-chosen)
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
        #parameterFieldName_()
    }

    class MLP {
        +AlphaRange
        +BetaRange
        +LapseRange
        +AlphaResolution
        +BetaResolution
        +LapseResolution
        +AlphaPriorMean
        +AlphaPriorStd
        +BetaPriorMean
        +BetaPriorStd
        +LapsePriorMean
        +LapsePriorStd
        +PsychometricFunction
        +GuessRate
        +MaxSignalStrength
        +SweetPointRule
        +UpDownRule
        +SweetPointGridResolution
        +PositiveResponseBit
        +Results
        +ResetCount
        +reset()
        #recomputeResults_()
        #emptyResults_()
        -evaluatePsychFn_(x, alpha, beta, lapse)
        -computePosterior_(levels, responses)
        -computeSweetPoints_(aML, bML, lML)
        -selectNextLevel_(sweetPoints, responses)
        -resolveRespCodeField_(data)
    }

    class TrialSelector {
        <<abstract>>
    }
    class BitMask {
        <<enumeration>>
        Hit
        TrialType_0
    }

    Psych <|-- MLP
    MLP ..> BitMask : PositiveResponseBit, StimulusTrialType
    TrialSelector ..> MLP : reads Results.NextLevel

    note for MLP "Estimates alpha, beta and lambda jointly from a 3-D posterior. The guess rate gamma is fixed -- nothing in the trial record says whether the task is 2AFC."
```

`Psych` and `MLP` are in the `psychophysics` package, `TrialSelector` and `BitMask` in `epsych`; the diagram drops the prefixes.

## Inheritance

```matlab
classdef MLP < psychophysics.Psych
```

From [[psychophysics.Psych|psychophysics.Psych-Class-Reference]] it inherits the online/offline split, `DATA`, `ExcludedTrials`, `StimulusTrialType`/`CatchTrialType`, the parameter field resolution, and the refresh lifecycle. Like [[psychophysics.BestPEST|psychophysics.BestPEST-Class-Reference]] it has no plot of its own.

```matlab
mlp = psychophysics.MLP(RUNTIME, Parameter, AlphaRange=[-10 10]);  % online
mlp = psychophysics.MLP(DATA, 'Level', AlphaRange=[-5 5]);         % offline
```

## Properties

### Parameter grids

| Property | Default | Role |
|---|---|---|
| `AlphaRange` | `[0 1]` | `[min max]` for the threshold α. In practice **required**. For Weibull this is the range of the scale parameter *k* (0 < k < 1), not a level |
| `BetaRange` | `[0.2 2]` | Slope β search range; must be positive |
| `LapseRange` | `[0 0.2]` | Lapse rate λ range; must be non-negative |
| `AlphaResolution` / `BetaResolution` / `LapseResolution` | `21` / `10` / `5` | Grid points per axis — the values used in Shen & Richards (2012) |

### Priors

| Property | Default | Role |
|---|---|---|
| `AlphaPriorMean` | `NaN` → `mean(AlphaRange)` | Gaussian prior mean on α |
| `AlphaPriorStd` | `NaN` → `diff(AlphaRange)/4` | Gaussian prior width on α |
| `BetaPriorMean` / `BetaPriorStd` | `1` / `0.75` | Prior on the slope |
| `LapsePriorMean` / `LapsePriorStd` | `0` / `0.1` | Prior on the lapse rate |

The three `NaN` defaults are resolved **in the constructor**, from `AlphaRange`, so they are never `NaN` on a constructed object.

### Model and placement

| Property | Default | Role |
|---|---|---|
| `PsychometricFunction` | `"Logistic"` | `"Logistic"` (four sweet points) or `"Weibull"` (three) |
| `GuessRate` | `0` | Fixed lower asymptote γ. Set `0.5` for 2AFC |
| `MaxSignalStrength` | `NaN` → `AlphaRange(2)` | Ceiling for the sweet-point search, and the λ-sweet proxy. **Must be set explicitly for Weibull**, where it cannot be inferred from a *k* range |
| `SweetPointRule` | `"Random"` | `"Random"` or `"UpDown"` |
| `UpDownRule` | `[4 1]` | `[N M]` for the N-down M-up rule |
| `SweetPointGridResolution` | `1000` | x-grid points for the numerical sweet-point search |
| `PositiveResponseBit` | `epsych.BitMask.Hit` | The bit counted as a correct response |

### Read-only

| Property | Role |
|---|---|
| `Results` | `SetAccess = protected`. See below |
| `ResetCount` | `Dependent`. The trial watermark set by the last `reset()` |

## Results

| Field | Meaning |
|---|---|
| `NextLevel` | The recommended signal strength for the next trial |
| `AlphaEstimate`, `BetaEstimate`, `LapseEstimate` | ML estimates of threshold, slope and lapse |
| `SweetPoints`, `SweetPointPcorrect` | Sweet-point signal strengths (4×1 Logistic, 3×1 Weibull) and P(correct) at each |
| `CurrentSweetPointIndex` | Which sweet point the `"UpDown"` rule is sitting on |
| `Posterior` | The normalized 3-D posterior over (α, β, λ) |
| `FittedPsychFn` | Struct with `x` and `P` for the fitted curve |
| `TrialCount`, `StimulusLevels`, `Responses` | The trials the estimate was built from |

## Sweet points and how the next level is chosen

A **sweet point** is the signal strength that minimizes the expected estimation variance for one parameter — the level at which a trial is most informative about it.

| Logistic | Purpose | Weibull | Purpose |
|---|---|---|---|
| 1 — lower β-sweet | constrains slope, below threshold | 1 — k-sweet | constrains the scale parameter |
| 2 — α-sweet | constrains threshold | 2 — β-sweet | constrains slope |
| 3 — upper β-sweet | constrains slope, above threshold | 3 — λ-sweet | constrains lapse (`= MaxSignalStrength`) |
| 4 — λ-sweet | constrains lapse (`= MaxSignalStrength`) | | |

They are recomputed after every trial as the estimates refine.

`SweetPointRule` decides which one the next trial goes to:

- **`"Random"`** draws uniformly from the sweet points each trial, sampling every parameter proportionally.
- **`"UpDown"`** runs a generalized N-down M-up staircase over the sweet points ordered low to high signal: N consecutive correct steps *down* one sweet point, M consecutive incorrect steps *up* one. It starts at the highest — the λ-sweet — which front-loads suprathreshold trials that anchor the lapse estimate before the procedure moves inward.

The `"UpDown"` state (`sweetPointIdx_`, `correctStreak_`, `incorrectStreak_`, `lastResponseCount_`) lives on the object and persists across calls.

## Methods

| Method | Role |
|---|---|
| `MLP(source, Parameter, ...)` | Constructor. Every property above is a name-value option, plus `StimulusTrialType`, `CatchTrialType` and `ExcludedTrials`. Resolves the three `NaN` defaults, then refreshes immediately in offline mode |
| `reset()` | Restart estimation without deleting `DATA`: watermark every current trial, clear the `"UpDown"` tracking state, and `refresh()` |

### Protected and private

| Member | Role |
|---|---|
| `recomputeResults_()` | Posterior, ML estimates, sweet points, next level; its own file |
| `emptyResults_()` | The cleared result struct, with `NextLevel = AlphaPriorMean` |
| `evaluatePsychFn_(x, alpha, beta, lapse)` | The psychometric function, broadcast-compatible |
| `computePosterior_(levels, responses)` | The 3-D Bayesian log-posterior from the trial history |
| `computeSweetPoints_(aML, bML, lML)` | Numerical sweet-point search from the current ML estimates |
| `selectNextLevel_(sweetPoints, responses)` | Applies `SweetPointRule` |
| `resolveRespCodeField_(data)` | `'RespCode'`, `'ResponseCode'`, or `''` |

## Defaults that are decisions

- **The empty result seeds `NextLevel` at `AlphaPriorMean`**, not at the loudest level. Before any trial the prior *is* the best estimate of the threshold, which is where a Bayesian procedure should spend its first trial. ([[psychophysics.BestPEST|psychophysics.BestPEST-Class-Reference]], which has no prior, starts at `max(Range)` instead.)
- **`"UpDown"` starts at the λ-sweet, the highest sweet point.** Anchoring the lapse rate first is what stops an inattentive early trial from being read as insensitivity, and it gives the subject an easy start.
- **The `"UpDown"` state advances only when a new response has arrived.** `lastResponseCount_` guards it, so a manual `refresh()` — a GUI redraw, an exclusion change — cannot step the staircase without a trial behind it.
- **The sweet-point index is clamped to the number of sweet points on every call.** Switching `PsychometricFunction` from Logistic to Weibull drops the count from four to three, and a stale index would otherwise be out of range.
- **The guess rate γ is fixed, not estimated.** Three free parameters is already a 3-D grid per trial; γ is a property of the task — 0.5 for a 2AFC — that nothing in the trial record reveals.
- **`AlphaPriorMean`, `AlphaPriorStd` and `MaxSignalStrength` default to `NaN` and are resolved in the constructor.** `NaN` is how "derive this from `AlphaRange`" is expressed in an `arguments` block, and resolving it once means no later reader has to test for it.
- **A prior width of a quarter of the range is weakly informative** — enough to keep the grid search anchored, not enough to distort the estimate unless the true value is unusual.
- **`MaxSignalStrength` must be stated for Weibull.** `AlphaRange` is then a range of the scale parameter *k*, so `AlphaRange(2)` is not a signal strength and the default is meaningless.
- **`reset()` refreshes**, unlike `BestPEST.reset()`. The `"UpDown"` staircase has state of its own to rebuild, so leaving the results stale would leave the sweet-point index and the reported estimates disagreeing.
- **The watermark cannot move backward.** `resetCount_` is a lower-bound index into `DATA`; the trials before it stay in the file and in every other analysis.
- **The positive response is one named bit.** `PositiveResponseBit` defaults to `Hit`, so a paradigm scoring correctness differently names its own bit.

## Usage

```matlab
mlp = psychophysics.MLP(RUNTIME, Parameter, AlphaRange=[-10 10], ...
    GuessRate=0.5, BetaPriorMean=1.5, SweetPointRule="UpDown");
nextLevel = mlp.Results.NextLevel;
```

Reading the estimates and the fitted curve:

```matlab
mlp.Results.AlphaEstimate
mlp.Results.BetaEstimate
mlp.Results.LapseEstimate
plot(mlp.Results.FittedPsychFn.x, mlp.Results.FittedPsychFn.P)
```

Offline, over a saved session, and restarting:

```matlab
mlp = psychophysics.MLP(DATA, 'Level', AlphaRange=[-5 5]);
mlp.reset();       % watermark + clear UpDown state + refresh
mlp.ResetCount
```

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[psychophysics.Psych Class Reference|psychophysics.Psych-Class-Reference]] — the base class
- [[psychophysics.BestPEST Class Reference|psychophysics.BestPEST-Class-Reference]] — the single-parameter maximum-likelihood alternative
- [[psychophysics.Staircase Class Reference|psychophysics.Staircase-Class-Reference]] — reversal averaging, when no psychometric model is wanted
- [[epsych.TrialSelector Class Reference|epsych.TrialSelector-Class-Reference]] — where `NextLevel` is consumed
- [[epsych.BitMask Class Reference|epsych.BitMask-Class-Reference]]
- [[Trial-Selectors]] · [[Training-and-Online-Analysis]] · [[Psychophysics-Framework]]
- Repo doc: [psychophysics_MLP.md](https://github.com/dstolz/epsych2/blob/master/documentation/psychophysics/psychophysics_MLP.md)

Shen Y, Richards VM (2012). A maximum-likelihood procedure for estimating psychometric functions: thresholds, slopes, and lapses of attention. *J Acoust Soc Am* 132(2):957–967.
