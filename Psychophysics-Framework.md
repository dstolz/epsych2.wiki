# Psychophysics Framework

The `obj/+psychophysics/` package: a shared analysis base class plus concrete analyzers for detection metrics, adaptive staircases, and maximum-likelihood threshold seeking. This page is for backend programmers writing or wiring analysis objects; for the operator's view of training tools see [[Training-and-Online-Analysis]].

## Table of contents

- [Package inventory](#package-inventory)
- [psychophysics.Psych: the abstract base](#psychophysicspsych-the-abstract-base)
  - [Two construction modes](#two-construction-modes)
  - [What a subclass implements](#what-a-subclass-implements)
  - [Shared machinery subclasses get for free](#shared-machinery-subclasses-get-for-free)
- [Detection: hit rate, false-alarm rate, d′](#detection-hit-rate-false-alarm-rate-d)
- [Staircase: reversals and thresholds](#staircase-reversals-and-thresholds)
- [BestPEST and MLP: threshold-seeking placement](#bestpest-and-mlp-threshold-seeking-placement)
- [Offline analysis of saved data](#offline-analysis-of-saved-data)
- [How GUIs consume these objects](#how-guis-consume-these-objects)

## Package inventory

| Class | Inherits | Role |
|---|---|---|
| [`psychophysics.Psych`](https://github.com/dstolz/epsych2/blob/master/obj/%2Bpsychophysics/Psych.m) | `handle & matlab.mixin.SetGet` (abstract) | Online/offline data plumbing, trial-type masking, event re-broadcast |
| [`psychophysics.Staircase`](https://github.com/dstolz/epsych2/blob/master/obj/%2Bpsychophysics/%40Staircase/Staircase.m) | `psychophysics.Psych` | Reversal detection and threshold estimation for up/down staircases |
| [`psychophysics.BestPEST`](https://github.com/dstolz/epsych2/tree/master/obj/%2Bpsychophysics/%40BestPEST) | `psychophysics.Psych` | 1-parameter ML threshold estimation with next-level placement (Pentland 1980) |
| [`psychophysics.MLP`](https://github.com/dstolz/epsych2/tree/master/obj/%2Bpsychophysics/%40MLP) | `psychophysics.Psych` | 3-parameter (threshold/slope/lapse) Bayesian ML estimation with sweet-point placement (Shen & Richards 2012) |
| [`psychophysics.Detection`](https://github.com/dstolz/epsych2/blob/master/obj/%2Bpsychophysics/%40Detection/Detection.m) | `handle & matlab.mixin.SetGet` | Hit/FA rates, d′, bias per stimulus value. **Not** a `Psych` subclass — older, runtime-only design |

## psychophysics.Psych: the abstract base

`Psych` handles everything except the paradigm math: it accepts either a live runtime or saved data, caches the per-trial `DATA` array, normalizes excluded trials, decodes response codes and trial types, and republishes analysis updates through its own `epsych.EventHub`.

### Two construction modes

```matlab
obj = MyAnalysis(RUNTIME, ParameterObject)   % online
obj = MyAnalysis(DATA, 'Depth')              % offline
```

- **Online** — `source` is a Runtime-like object exposing `EVENTS` (and usually `TRIALS`). The constructor attaches a listener to `RUNTIME.EVENTS.NewData`; every completed trial invokes `update_data`, which copies `event.Data.DATA` into `obj.DATA`, recomputes, and forwards the event. `Parameter` must be a parameter object (an [[hw.Parameter|Hardware-Abstraction-Layer]]).
- **Offline** — `source` is a saved `DATA` struct array. No listener is attached; results are computed from the stored trials. `Parameter` may be either a parameter object or a `DATA` field-name string.

The destructor removes the `NewData` listener, so deleting an online analyzer never leaves a stale runtime subscription.

> 🔑 **One class, two construction modes — a live runtime or a saved `DATA` array.** That is what makes an analyzer written for the rig also the tool for post-hoc analysis; only the online form attaches a listener. Offline, `Parameter` may be a plain field-name string.

### What a subclass implements

1. A concrete `Results` property (the abstract base declares it).
2. A protected `recomputeResults_()` — the paradigm-specific computation.
3. Optionally `afterRefresh_()`, a post-recompute hook (plot updates, cached display state).

Both public recompute paths — `refresh()` and the `update_data` listener callback — run `recomputeResults_` → `afterRefresh_` → `notifyDataUpdate_`, the last of which fires `NewData` on `obj.Helper` wrapped in `epsych.TrialsData`. That makes every analyzer a secondary event source: GUIs subscribe to `obj.Helper.NewData` instead of the runtime directly (see [[Runtime-and-Events]]).

> 🔑 **Every analyzer is a second event source.** `refresh()` and the `NewData` callback both run `recomputeResults_` → `afterRefresh_` → `notifyDataUpdate_`, which fires `NewData` on `obj.Helper`. GUIs subscribe *there*, not to the runtime, so they can never render a half-updated state.

### Shared machinery subclasses get for free

- `responseCodes` — reads `DATA.ResponseCode`, falling back to `DATA.RespCode`, as `uint32`.
- `trialTypeMask_(bit)` — logical mask for a trial type, from `DATA.TrialType` when present or decoded via `epsych.BitMask.decode`, filtered through the excluded-trial mask.
- `parameterFieldName_` / `dataFieldValues_` — resolve the tracked parameter's `DATA` field (via `Parameter.validName`) and extract values, unwrapping saved `Value` containers.
- `ExcludedTrials` — settable as a logical mask or index vector; setting it triggers a full `refresh()`.

Full reference: [documentation/psychophysics/psychophysics_Psych.md](https://github.com/dstolz/epsych2/blob/master/documentation/psychophysics/psychophysics_Psych.md).

## Detection: hit rate, false-alarm rate, d′

`psychophysics.Detection` predates the `Psych` base and is online-only: the constructor is `Detection(RUNTIME, Parameter, targetTrialType)` and it attaches its own `RUNTIME.EVENTS.NewData` listener. On each event it stores `event.Data` as `TRIALS`, decodes response codes with `epsych.BitMask.decode` into `M` (logical masks) and `N` (counts), and re-notifies through its own `Helper`.

Everything else is dependent properties computed on access: `Hit_Rate`, `Miss_Rate`, `FA_Rate` (catch-trial false-alarm rate), `CR_Rate`, `DPrime`, and `Bias`, each grouped by the unique values of the analyzed parameter. `infCorrection` (default `[0.05 0.95]`) bounds the inverse-normal transform so perfect rates do not produce infinite z-scores. `ttStimulus`/`ttCatch` (defaults `TrialType_0`/`TrialType_1`) define which trials count as signal and catch.

`Detection` feeds the standard performance GUIs: `gui.PsychPlot`, `gui.Performance`, and `gui.SlidingWindowPerformancePlot`.

## Staircase: reversals and thresholds

`psychophysics.Staircase` reconstructs staircase state from trial data — it does not *drive* the staircase (that is the trial selector's job; see [[Trial-Selectors]]).

> ⚠️ **Analysis classes analyze; they never schedule trials or touch hardware.** `Staircase` reconstructs staircase state from the data, and `BestPEST`/`MLP` merely publish `Results.NextLevel`. Applying that level is a [[trial selector|Trial-Selectors]]'s job — nothing in this package will do it for you.

```matlab
% Offline, from saved data
S = psychophysics.Staircase(DATA, 'Depth', ThresholdFormula='GeometricMean');
fprintf('Reversals: %d\n', S.Results.ReversalCount);
fprintf('Threshold: %.3f +/- %.3f\n', S.Results.Threshold, S.Results.ThresholdStd);

% Online
S = psychophysics.Staircase(RUNTIME, Parameter);
addlistener(S.Helper, 'NewData', @(~,~) disp(S.Results.Threshold));
```

Pipeline: select trials matching `StimulusTrialType` (default `TrialType_0`) → extract tracked values (optionally `20*log10` via `ConvertToDecibels`) → `sign(diff(values))` for step direction (inverted when `StaircaseDirection='Up'`) → detect reversals where consecutive **nonzero** step directions differ (zero-valued holds and `NaN` steps are ignored) → estimate `Results.Threshold`/`ThresholdStd` from the last `ThresholdFromLastNReversals` (default 12) reversal values using `mean` or `geomean`.

Built-in plotting: `S.Plot()`, `S.refreshPlot()`, `S.disablePlot()`; `refresh_history()` recomputes after changing analysis settings offline.

## BestPEST and MLP: threshold-seeking placement

Both are `Psych` subclasses that, in addition to *analyzing*, recommend the next stimulus level in `Results.NextLevel`. Neither schedules trials or touches hardware — a trial selector reads `Results.NextLevel` and applies it (see [[Trial-Selectors]]).

**BestPEST** (`psychophysics.BestPEST`) — after each trial, fits a psychometric function (Logistic, Normal, or Weibull) to all accumulated responses by grid-search MLE and places the next stimulus at the current threshold estimate. `Range=[min max]` is required. Key options: `GuessRate` (0.5 for 2-AFC), `LapseRate`, `Slope`/`EstimateSlope`, `TargetProbability` (for the reported `ThresholdAtTarget`), `ConfidenceLevel`. `Results` includes `ThresholdEstimate`, `ThresholdAtTarget`, `ConfidenceInterval`/`ConfidenceIntervalWidth` (a natural stopping criterion), `Grid`, and `LogLikelihood`.

**MLP** (`psychophysics.MLP`) — jointly estimates threshold (α), slope (β), and lapse rate (λ) on a 3-D Bayesian grid, then places the next stimulus at a "sweet point" that minimizes the estimation variance of the least-constrained parameter (`SweetPointRule="Random"` or an N-down/M-up `"UpDown"` cycle through the sweet points). `AlphaRange` is required. `Results` includes `AlphaEstimate`, `BetaEstimate`, `LapseEstimate`, `SweetPoints`, `Posterior`, and a ready-to-plot `FittedPsychFn` (`.x`/`.P`).

Both support `reset()`: a watermark excludes all prior trials from estimation without deleting `DATA` — useful at block boundaries mid-session.

```matlab
% Online integration sketch
bp = psychophysics.BestPEST(RUNTIME, Parameter, Range=[-40 0], GuessRate=0.5);
% ... in the trial selector, after the NewData update:
Parameter.Value = bp.Results.NextLevel;
```

Deep references: [psychophysics_BestPEST.md](https://github.com/dstolz/epsych2/blob/master/documentation/psychophysics/psychophysics_BestPEST.md), [psychophysics_MLP.md](https://github.com/dstolz/epsych2/blob/master/documentation/psychophysics/psychophysics_MLP.md) (parameter tuning tables, Weibull caveats, performance numbers).

## Offline analysis of saved data

Load a saved session (see [[Data-and-Save-Functions]] for what save functions write) and construct any `Psych` subclass from its `DATA` array:

```matlab
S = psychophysics.Staircase(DATA, 'Depth');
fprintf('Threshold: %.3f\n', S.Results.Threshold);

mlp = psychophysics.MLP(DATA, 'Level', AlphaRange=[-20 0], GuessRate=0.5);
alphaHat = mlp.Results.AlphaEstimate;   % populated immediately in offline mode

S.ExcludedTrials = [1 4 7];             % drop warmup trials; triggers refresh
```

Offline mode accepts a string field name for `Parameter`, and tolerates fields stored as `Value`-wrapper containers as well as the `RespCode` field name.

## How GUIs consume these objects

- `gui.BehaviorGUI` subclasses return an analyzer from the `createPsych(RUNTIME)` hook; the base then listens for `NewData` on `Psych.Helper`, so by the time `onNewData` runs the analyzer has already processed the trial ([[GUI-Framework-Internals]], [[Building-a-Behavior-GUI]]).
- `gui.History` and `gui.ParameterScatter` take a psychophysics object and subscribe to its `Helper.NewData`.
- `gui.PsychPlot`, `gui.Performance`, and `gui.SlidingWindowPerformancePlot` consume `psychophysics.Detection`.
- `gui.StaircaseTraining` builds on `psychophysics.Staircase` for the operator-facing training workflow ([[Training-and-Online-Analysis]]).
- The base class's `Parameter`, `StimulusTrialType`, `CatchTrialType`, `Bits`, and `BitColors` are `SetObservable`, so widgets can react to their `PostSet` events. `Results` is *not* among them — it is declared `SetAccess = protected` and emits no `PostSet`, so listen for the data-update notification instead.

> ⚠️ **`Results` emits no `PostSet`.** It is `SetAccess = protected` and deliberately not `SetObservable` — a widget that wants to know when results changed must listen to `Helper.NewData`, not to the property.

> 🔑 **`psychophysics.Detection` is not a `Psych` subclass.** It is the older, runtime-only design: it owns its own `Helper` and broadcasts `NewData` itself, which is all the display components require. It has no `ExcludedTrials` and no offline construction.
