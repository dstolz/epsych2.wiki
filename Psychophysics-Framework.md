# Psychophysics Framework

The `obj/+psychophysics/` package: a shared analysis base class plus concrete analyzers for detection metrics, adaptive staircases, and maximum-likelihood threshold seeking. This page is for backend programmers writing or wiring analysis objects; for the operator's view of training tools see [[Training-and-Online-Analysis]].

## Table of contents

- [Package inventory](#package-inventory)
  - [psychophysics.Metrics: the arithmetic, on its own](#psychophysicsmetrics-the-arithmetic-on-its-own)
  - [A′: sensitivity without the Gaussian assumption](#a-sensitivity-without-the-gaussian-assumption)
- [psychophysics.Psych: the abstract base](#psychophysicspsych-the-abstract-base)
  - [Two construction modes](#two-construction-modes)
  - [What a subclass implements](#what-a-subclass-implements)
  - [Shared machinery subclasses get for free](#shared-machinery-subclasses-get-for-free)
- [Detection: hit rate, false-alarm rate, d′ by stimulus value](#detection-hit-rate-false-alarm-rate-d-by-stimulus-value)
- [NAFC: choice functions, proportion correct, confusion](#nafc-choice-functions-proportion-correct-confusion)
- [Staircase: reversals and thresholds](#staircase-reversals-and-thresholds)
  - [Two more thresholds from the same trials](#two-more-thresholds-from-the-same-trials)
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
| [`psychophysics.Detection`](https://github.com/dstolz/epsych2/blob/master/obj/%2Bpsychophysics/%40Detection/Detection.m) | `psychophysics.Psych` | Yes/no detection grouped by stimulus value: hit rate per value against a pooled false-alarm rate, d′, A′, c, B″, and running curves over trials. A `Psych` subclass since 2026-11-17 |
| [`psychophysics.NAFC`](https://github.com/dstolz/epsych2/blob/master/obj/%2Bpsychophysics/%40NAFC/NAFC.m) | `psychophysics.Psych` | N-alternative forced choice: per-alternative choice functions, proportion correct against 1/N, confusion matrix, bias. Its own three-mode plot |
| [`psychophysics.Metrics`](https://github.com/dstolz/epsych2/blob/master/obj/%2Bpsychophysics/Metrics.m) | — (static only) | The signal-detection arithmetic itself: d′, criterion, ln β, A′, proportion correct, and the z-transform under them. Stateless and not constructible |
| [`psychophysics.SessionMetrics`](https://github.com/dstolz/epsych2/blob/master/obj/%2Bpsychophysics/%40SessionMetrics/SessionMetrics.m) | `psychophysics.Psych` | Session-level counts, rates, d′, A′ and criterion over a trial window. The computation behind `gui.components.SessionPerformance` |
| [`psychophysics.TrialWindow`](https://github.com/dstolz/epsych2/blob/master/obj/%2Bpsychophysics/TrialWindow.m) | — (value class) | Which trials a summary covers: all, last N, first N, or an explicit range |

### psychophysics.Metrics: the arithmetic, on its own

The signal-detection formulas live in one stateless class that never touches `epsych.BitMask`, `DATA`, or `RUNTIME` — so it is testable with four integers, and every component that reports a d′ reports the same d′. **Classification deliberately stays with `Psych`**: turning response codes into counts needs the trial window, the exclusion mask, and an aborts policy, which are properties of a session rather than arithmetic. `fromCounts` is the seam between the two.

```matlab
psychophysics.Metrics.dprime(0.8, 0.2)                      % 1.68
psychophysics.Metrics.fromCounts(8, 2, 3, 7)                % counts in, everything out
psychophysics.Metrics.aprime(0.8, 0.2)                      % 0.87
```

Three things worth knowing:

- **The normal-distribution arithmetic is the Statistics Toolbox's.** `z` is a thin wrapper over `norminv` and `zinv` over `normcdf` — reversed on 2026-09-11 from an `erfcinv` expansion, under the standing rule that a licensed toolbox function beats a hand-rolled one ([[Contributing-and-Conventions]]). The method keeps the name `z`, never `norminv`, because a static named `norminv` would capture the unqualified call in its own body and recurse.
- **The correction for rates of 0 and 1 is named at every call** — `"none"`, `"clamp"` (default bounds `[0.01 0.99]`), `"halfcell"`, or `"loglinear"`. The two trial-count-dependent modes **error** if you do not supply counts rather than silently falling back to a clamp; a silent fallback is exactly how the toolbox came to have three correction defaults nobody chose.
- **NaN propagates instead of becoming a bound.** MATLAB's `min`/`max` drop NaN, so the obvious `max(min(p,hi),lo)` turned "no catch trials" into "99% false alarms".

> ⚠️ **Aborts are excluded from rate denominators by default, everywhere.** An abort is a lapse of engagement, not a wrong answer, so the hit rate is `nHit/(nHit+nMiss)`. Pass `IncludeAborts=true` to `fromCounts`, `SessionMetrics`, or `Detection` to score them as failures to respond instead. **This changed on 2026-08-19**: `SessionMetrics` already excluded aborts, but `Detection.Hit_Rate`, `gui.components.SlidingWindowPerformancePlot`, and the offline examples divided by *every* trial at a stimulus value, so one session gave two different d′. Those three now report **higher** hit rates than before on any session containing aborts.

To see what each formula does across the whole plane of rates, not just at one point, open [[Metrics Explorer|Metrics-Explorer]]: it draws every metric here as a map, calling these methods rather than reimplementing them.

Reference: [documentation/psychophysics/psychophysics_Metrics.md](https://github.com/dstolz/epsych2/blob/master/documentation/psychophysics/psychophysics_Metrics.md).

### A′: sensitivity without the Gaussian assumption

`psychophysics.Metrics.aprime` is Grier's (1971) nonparametric sensitivity index: chance is 0.5, and it is defined at rates of 0 and 1, where d′ is not. Reach for it when a subject saturates, when trial counts are too low to trust the equal-variance assumption, or when you want a number that reads as "probability correct in an equivalent 2AFC".

Because it is defined at the extremes, **A′ takes the observed rates under every `CorrectionMode`** — correcting them would only bias it toward chance. `Metrics.fromCounts` applies the correction to d′ and c and withholds it from A′, B″ and proportion correct.

It is exposed as `Detection.Results.APrime` (per stimulus value), `SessionMetrics.Results.APrime`, and a plot type on both `gui.components.PsychPlot` (`APrime`) and `gui.components.SlidingWindowPerformancePlot` (`aPrime`) — shown by default nowhere, since d′ remains the default metric. Reference: [documentation/psychophysics/psychophysics_APrime.md](https://github.com/dstolz/epsych2/blob/master/documentation/psychophysics/psychophysics_APrime.md).

## psychophysics.Psych: the abstract base

`Psych` handles everything except the paradigm math: it accepts either a live runtime or saved data, caches the per-trial `DATA` array, normalizes excluded trials, decodes response codes and trial types, and republishes analysis updates through its own `epsych.EventHub`.

### Two construction modes

```matlab
obj = MyAnalysis(RUNTIME, ParameterObject)   % online
obj = MyAnalysis(DATA, 'Depth')              % offline
```

- **Online** — `source` is a Runtime-like object exposing `EVENTS` (and usually `TRIALS`). The constructor attaches a listener to `RUNTIME.EVENTS.NewData`; every completed trial invokes `update_data`, which copies `event.Data.DATA` into `obj.DATA`, recomputes, and forwards the event. `Parameter` must be a parameter object (an [[hw.Parameter|Hardware-Abstraction-Layer]]).
- **Offline** — `source` is a saved `DATA` struct array. No listener is attached; results are computed from the stored trials. `Parameter` may be either a parameter object or a `DATA` field-name string. An offline object **broadcasts `Events.NewData` exactly as an online one does** — on `refresh`, on an `ExcludedTrials` change, and on `setData` — with an empty `Subject`/`BoxID` in the payload, so a `gui.components.History` or a pop-out over a saved session follows it. `setData(DATA)` is the one door through which an offline object's trials change; it is refused on a runtime-bound one, whose trials come from its events.

The destructor removes the `NewData` listener, so deleting an online analyzer never leaves a stale runtime subscription.

> 🔑 **One class, two construction modes — a live runtime or a saved `DATA` array.** That is what makes an analyzer written for the rig also the tool for post-hoc analysis; only the online form attaches a listener. Offline, `Parameter` may be a plain field-name string.

### What a subclass implements

1. A concrete `Results` property (the abstract base declares it).
2. A protected `recomputeResults_()` — the paradigm-specific computation.
3. Optionally `afterRefresh_()`, a post-recompute hook (plot updates, cached display state).

Both public recompute paths — `refresh()` and the `update_data` listener callback — run `recomputeResults_` → `afterRefresh_` → `notifyDataUpdate_`, the last of which fires `NewData` on `obj.Events` wrapped in `epsych.TrialsData`. That makes every analyzer a secondary event source: GUIs subscribe to `obj.Events.NewData` instead of the runtime directly (see [[Runtime-and-Events]]). `Helper` is a deprecated alias of `Events`, kept for paradigm GUIs written against it.

> 🔑 **Every analyzer is a second event source, with a hub of its own.** `refresh()` and the `NewData` callback both run `recomputeResults_` → `afterRefresh_` → `notifyDataUpdate_`, which fires `NewData` on `obj.Events`. GUIs subscribe *there*, not to the runtime, so they can never render a half-updated state. The hub is made in the **constructor**: until 2026-11-17 it was a property default, which MATLAB evaluates once per class, so every analysis in a session shared one hub and each one's `NewData` fired every other's listeners.

Analysis is **never deferred**: an analyzer recomputes inside `NewData`, because the next trial's selection can depend on it. Its own plot is display work and may be handed to `epsych.EventHub.deferFor` ([[Runtime-and-Events]]).

### Shared machinery subclasses get for free

- `responseCodes` — reads `DATA.RespCode`, falling back to `DATA.ResponseCode`, as `uint32`, **one per trial**: a trial that recorded no code reads 0 (no outcome). `RespCode` wins where a file carries both, which is the order every resolver in the package uses.
- `trialTypeMask_(bit)` — logical mask for a trial type, from `DATA.TrialType` when present or decoded via `epsych.BitMask.decode`, filtered through the excluded-trial mask. A `TrialType` field empty on *every* trial counts as absent, so the bits are used instead.
- `parameterFieldName_` / `dataFieldValues_` — resolve the tracked parameter's `DATA` field (via `Parameter.validName`) and extract values, unwrapping saved `Value` containers.
- `perTrialNumeric_(field, fill)` — one double per trial, with `fill` where a trial recorded no numeric scalar.

> ⚠️ **`[DATA.(f)]` drops an empty value and slides every later one onto the wrong trial.** `dataFieldValues_` concatenates, so use `perTrialNumeric_` wherever values must line up with trials. `responseCodes` and the trial-type reader go through it since 2026-11-17; before that one empty `RespCode` misattributed every later outcome.
- `ExcludedTrials` — settable as a logical mask or index vector; setting it triggers a full `refresh()`.

Full reference: [documentation/psychophysics/psychophysics_Psych.md](https://github.com/dstolz/epsych2/blob/master/documentation/psychophysics/psychophysics_Psych.md).

## Detection: hit rate, false-alarm rate, d′ by stimulus value

`psychophysics.Detection` analyses a Go/No-Go task one stimulus value at a time. Stimulus trials are grouped by the value they recorded for `Parameter` — a tone level, a flash duration, a deviant sound's ID — and every catch trial goes into **one pool**, whatever value it recorded. Each value then gets its hit rate and, against the pooled false-alarm rate, d′, A′, c and B″ from `Metrics.fromCounts` (a row of per-value counts broadcast against the catch counts), so for a session with one stimulus value it agrees exactly with `SessionMetrics`.

Since 2026-11-17 it is a `Psych` subclass, so it runs online or offline, honours `ExcludedTrials`, and changes trials offline through `setData`:

```matlab
D = psychophysics.Detection(RUNTIME, RUNTIME.find_parameter('ToneLevel'));   % online
D = psychophysics.Detection(RUNTIME, "ToneLevel");                           % online, by field name
D = psychophysics.Detection(S.Data, "ToneLevel");                            % offline
D = psychophysics.Detection(S.Data, "ToneLevel", TrialWindow = "last 100", IncludeAborts = true);
```

`Results` holds `Values` (ascending), per-value counts `N` and rates `Rate`, the pooled `Catch` counts, `DPrime`/`APrime`/`Criterion`/`BPrimePrime` as rows over `Values`, `NumNoValue` (stimulus trials that recorded no numeric value), `TrialIndex`, and a `Message` saying why `Values` is empty. With no catch trials the false-alarm rate is `NaN`, and so are d′ and c — the hit rates are still defined.

```matlab
y = D.metric("DPrime")        % one metric as a row over Results.Values, for plotting
T = D.summary()               % one row per value: Trials, Hits, Misses, Aborts, HitRate, DPrime, APrime, Criterion
W = D.windowed(50)            % every metric as a curve over trials (0 = cumulative)
f = D.candidateParameters()   % DATA fields that could be the independent variable
```

Things a reader would otherwise re-derive:

- **Reading never writes.** The old getters set the target trial type as a side effect, so a `PsychPlot` sharing the object with a sliding-window plot read values over one set of trials and rates over another. Now every setting — `Parameter`, `StimulusTrialType`/`CatchTrialType` (caught by a `PostSet` listener, since the base declares them), `TrialWindow`, `ExcludedTrials`, `IncludeAborts`, `CorrectionMode`, `infCorrection` — recomputes and broadcasts **once** when set. That is how `PsychPlot`'s abscissa picker works: it sets `Parameter`, and every display over the object moves together.
- **A `DATA` field name is a valid `Parameter` online too** (it overrides `normalizeParameter_`; the base refuses a name online because a Staircase needs the `hw.Parameter`).
- **`BoxID` filters `NewData` on a multi-box rig**; empty follows every box. An online object constructed mid-session seeds itself from `RUNTIME.TRIALS`, so a pop-out or a second analysis is not empty until the next trial.
- **`windowed(w)` is built from running sums** — the whole curve in one pass, whatever the session length — and is all `gui.components.SlidingWindowPerformancePlot` draws; it computes nothing itself.

The old `d_prime`/`bias`/`a_prime`/`norminv` static forwarders went with the re-base; call `psychophysics.Metrics`. `Detection` feeds `gui.components.PsychPlot`, `gui.components.Performance`, and `gui.components.SlidingWindowPerformancePlot`, which declare `psychTypes` so a Staircase GUI skips them. Reference: [psychophysics_Detection.md](https://github.com/dstolz/epsych2/blob/master/documentation/psychophysics/psychophysics_Detection.md); standing proof `tmp/smoke_test_detection.m`.

## NAFC: choice functions, proportion correct, confusion

`psychophysics.NAFC` scores tasks where the subject picks one of N alternatives on every trial — a 2AFC side discrimination, a 4AFC spatial task, odd-one-out. Where `Detection` asks *did the subject respond*, this asks *which alternative did they pick, and was it the right one*, so its outputs are choice functions, proportion correct against a 1/N chance level, and a confusion matrix rather than hit and false-alarm rates. It **is** a `Psych` subclass, so both construction modes work:

```matlab
A = psychophysics.NAFC(RUNTIME, Parameter);      % online: follows NewData
A = psychophysics.NAFC(DATA, 'SignedContrast');  % offline: a saved session
```

### The forced-choice bit encoding

Every alternative is a response, so no outcome name may carry the side. `Choice_k` is the **only** bit saying which alternative was chosen, and it is set on exactly the trials the subject answered; `Hit` means that choice was the correct alternative and `Miss` means the subject chose and chose wrong. `Abort` marks a response that arrived *before* the response window opened, and a trial with no response at all carries **no outcome bit** — `Undefined`, and that absence is what distinguishes it from `Miss`. `TrialType_k` names the trial's category (stimulus, catch, remind, …), and `Reward` / `Punish` record the contingency the paradigm delivered rather than how the trial was scored.

`CorrectReject` and `FalseAlarm` name what a subject does when there is nothing to respond to. A forced choice has no such trial, so they are **never** used here — and `psychophysics.SessionMetrics`, whose hit rate, false-alarm rate, d′ and criterion are all built on that stimulus/catch split, does not apply to an N-AFC at all. `epsych.BitMask.getResponses()` is the canonical list of outcome bits; read "none of them set" as Undefined.

Each trial needs three facts, and each has a default route with an override:

| Fact | Default route | Override |
|---|---|---|
| Chosen alternative | `Choice_0`..`Choice_5` bits decoded from `RespCode` | `ChoiceField` names a DATA field holding the 0-based choice; **negative = no answer** |
| Correct alternative | the `TrialType` DATA field | `CorrectField`; failing that, `TrialType_*` bits from `RespCode` — valid only where the trial's category **is** the correct alternative (the 2AFC's left-target / right-target trials); stimulus/catch/remind types must name a field |
| Stimulus value | the tracked `Parameter`, as in every `Psych` subclass | may be empty — only the by-value curves need it |

The bit route stops at six alternatives; a `ChoiceField` supports any N. Correctness is `choice == correct` and is **never re-derived from the outcome bits**, which is also what lets this class score a rig that could only record WHICH alternative was chosen — `teensy.Templates.twoAFC`, whose condition language has no variable comparison, writes the `Choice_*` bit and deliberately claims no `Hit`.

> ⚠️ **A fixed `NumAlternatives` quarantines rather than rescales.** The default `0` auto-detects N as the largest alternative the data mentions plus one (never below 2). Pin it to a value `>= 2` and a trial naming an alternative outside `0..N-1` lands in `Results.NumInvalid` and is dropped — because silently growing N would move the chance level of an analysis that was asked for a fixed one.

`Results` carries session counts (`NumAnswered`, `NumUnanswered`, `NumInvalid`, and the split of unanswered trials into `NumAborted` — the `Abort` bit — and `NumNoResponse`, the rest), `PercentCorrect`, the per-trial vectors (`Choice`, `IsCorrect`, `Included`; `NaN` = unscored), per-alternative `ChoiceTotals` / `ChoiceProportion` / `ChoiceBias` (proportion − 1/N), the N×N `ConfusionCount` / `ConfusionRate` (rows = correct, columns = chosen, row-normalized), and the by-value `CorrectRate` and `ChoiceRate` — the latter being the psychometric choice functions for a signed stimulus.

Plotting is optional and redraws on every refresh. Three `PlotType`s — `"choice"` (one curve per alternative with the chance line), `"performance"` (proportion correct), `"confusion"` (heatmap with raw counts, never-presented alternatives left transparent rather than drawn as fake zeros) — switch from the plot's right-click menu, which also offers **Open in Separate Window** through [`gui.PopOut`](https://github.com/dstolz/epsych2/blob/master/documentation/gui/gui_PopOut.md). `ChoiceLabels` and `ChoiceColors` name and color the alternatives, padding from the toolbox `Choice_*` palette past their end.

```matlab
% Inside a gui.BehaviorGUI subclass — the 2AFC tutorial's wiring
function p = createPsych(obj, R)
    p = psychophysics.NAFC(R, obj.P.SignedContrast, NumAlternatives=2, ...
        ChoiceField="ChoiceSide", ChoiceLabels=["Left","Right"]);
end
% ...and in build():  obj.Psych.Plot(uiaxes(panel), PlotType="choice");
```

Deep reference: [psychophysics_NAFC.md](https://github.com/dstolz/epsych2/blob/master/documentation/psychophysics/psychophysics_NAFC.md). Worked example: [[Two-AFC Task|Two-AFC-Task]].

## Staircase: reversals and thresholds

`psychophysics.Staircase` reconstructs staircase state from trial data — it does not *drive* the staircase (that is the trial selector's job; see [[Trial-Selectors]]).

> ⚠️ **Analysis classes analyze; they never schedule trials or touch hardware.** `Staircase` reconstructs staircase state from the data, and `BestPEST`/`MLP` merely publish `Results.NextLevel`. Applying that level is a [[trial selector|Trial-Selectors]]'s job — nothing in this package will do it for you.

```matlab
% Offline, from saved data
S = psychophysics.Staircase(DATA, 'Depth');
fprintf('Reversals: %d\n', S.Results.ReversalCount);
fprintf('Threshold: %.3f +/- %.3f\n', S.Results.Threshold, S.Results.ThresholdStd);

% Online
S = psychophysics.Staircase(RUNTIME, Parameter);
addlistener(S.Events, 'NewData', @(~,~) disp(S.Results.Threshold));
```

Pipeline: select trials matching `StimulusTrialType` (default `TrialType_0`) → extract tracked values in the parameter's own units → `sign(diff(values))` for step direction (inverted when `StaircaseDirection='Up'`) → detect reversals where consecutive **nonzero** step directions differ (zero-valued holds and `NaN` steps are ignored) → estimate `Results.Threshold`/`ThresholdStd` from the last `ThresholdFromLastNReversals` (default 12) reversal values using `mean` or `geomean`. An empty tracked value reads as `NaN` rather than being dropped, so every later level stays on its own trial. `ConvertToDecibels` was removed on 2026-09-11: a quantity wanted in dB is recorded in dB, as `cl_AppetitiveStimDetect` records `Depth` — and for such a parameter `'Mean'` already *is* the geometric mean of the linear quantity, while `'GeometricMean'` of negative dB values is `NaN` (logged once, not once per trial).

> ⚠️ **`ThresholdFromLastNReversals` and `ThresholdFormula` are properties, not constructor options.** They are absent from the constructor's `arguments` block, so passing either one by name errors. Set them on the object — since 2026-10-07 every Staircase *analysis* setting recomputes as it is set:

```matlab
S = psychophysics.Staircase(DATA, 'Depth');
S.ThresholdFromLastNReversals = 8;
S.ThresholdFormula = 'GeometricMean';
```

`refresh_history()` remains for `StimulusTrialType`/`CatchTrialType` and a `DATA` field edited in place. `Subject`, `BoxID` and `Unit` label an offline plot, whose title and y axis otherwise come from the runtime and the `hw.Parameter`.

The plot's right-click menu holds **Threshold Reversals**, **Threshold Formula**, **Apply Weighted Correction**, **Show Steps**, **Show Reversals**, **Show Sliding Threshold**, and the mutually exclusive **Show Reversal Distribution** / **Show Sliding Threshold Distribution** (a side axis sharing the staircase's own value axis). Menu choices persist per figure and parameter — display choices always, the three analysis choices **only for a runtime-sourced staircase**: an offline caller's settings are the record of the analysis, so a plot call never changes them (`tmp/smoke_test_psych_offline_fixes.m`).

Built-in plotting: `S.Plot()`, `S.refreshPlot()`, `S.disablePlot()`, and `S.popOut()`, which opens a *second* Staircase over the same trials, so changing a setting in the pop-out leaves the embedded plot alone.

### Two more thresholds from the same trials

The reversal mean is not the only threshold a staircase gives, and the others answer different questions — they should not be reconciled.

**A fitted psychometric function.** `fitPsychometric` fits the staircase's scored trials by maximum likelihood (shapes and parameterization identical to `psychophysics.BestPEST`, the arithmetic the Statistics Toolbox's). A symmetric 2-down-1-up reversal mean converges near 70.7%, not 50%; the fit uses every scored trial at every level visited and reports the function's location plus the level at a criterion you name. `psychometricCounts` is the seam — the session as `(levels, numYes, numTotal)`, Hit a yes, Miss a no, an abort neither — and `fitProportions` the pure estimator over counts. The fit is **returned, never stored** on `Results`, and a dataset that cannot support one (one level, every trial the same outcome, complete separation) gets `Converged`/`Identifiable` false and a `Message` instead of a plausible number. A seeded bootstrap restores the global random stream, since a trial selector may be drawing from it.

```matlab
F = S.fitPsychometric();
F = S.fitPsychometric(ThresholdCriterion=0.707, CriterionScale="absolute");
F = S.fitPsychometric(Bootstrap=1000, ConfidenceLevel=0.95, RandomSeed=7);
```

**A weighted-staircase correction.** An asymmetric-step (Kaernbach) staircase's reversal mean is biased toward the tail of the psychometric function. `weightedThreshold` returns Hoover's (2025) balanced mean of ascending and descending reversals plus (δ₋ − δ₊)/4, with steps stated, read from a **named** per-trial `DATA` field (never guessed), or inferred as the mode of the non-zero steps. `T.TargetProbability` is the ψ the steps actually target, so a ratio wired backwards reads 0.25 rather than a plausible threshold; inconsistent steps are flagged, not refused. `ApplyWeightedCorrection = true` (or the menu item) makes the corrected value `Results.Threshold` — and `NaN`, never the uncorrected mean, while it cannot be computed — and corrects every sliding-block threshold too, each by the steps behind its own reversals. Not for mAFC with few alternatives, lapse rates above 1/10, or asymmetric functions.

```matlab
T = S.weightedThreshold(StepFieldYes='Depth_StepOnHit', StepFieldNo='Depth_StepOnMiss')
T = S.weightedThreshold(StepAfterYes=-2, StepAfterNo=6, ExpectedTarget=0.75)
```

References: [psychophysics_StaircaseFit.md](https://github.com/dstolz/epsych2/blob/master/documentation/psychophysics/psychophysics_StaircaseFit.md), [psychophysics_WeightedStaircase.md](https://github.com/dstolz/epsych2/blob/master/documentation/psychophysics/psychophysics_WeightedStaircase.md); standing proofs `tmp/smoke_test_staircase_fit.m`, `tmp/smoke_test_weighted_staircase.m`.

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

Offline mode accepts a string field name for `Parameter`, and tolerates fields stored as `Value`-wrapper containers as well as the `RespCode` field name. To find a subject's files in the first place, `epsych.SessionFiles` lists and describes them headlessly ([[Data-and-Save-Functions]]).

**Analysis across sessions is a separate add-on.** Browsing a data root, analysing staircase sessions across it, comparing groups and writing a replication script is [behavior_analysis](https://github.com/dstolz/behavior_analysis) (`behavior.App` over the headless `behavior.*` package), cloned beside this checkout. It was briefly in this repository as `epsych.BehaviorAnalysis` and moved out on 2026-10-08. The dependency points **one way**: it calls about 35 EPsych APIs — `psychophysics.Staircase`, `epsych.SessionFiles`, `epsych.SubjectRoster`, `gui.toolbarIcon`, `gui.PopOut` among them — and nothing here may reference it. Three things in this repository exist for it and look unused without it: `epsych.SessionFiles.summarize`'s `Extra=` callback, `psychophysics.Staircase.psychometricCounts` (which `fitPsychometric` also calls), and `gui.toolbarIcon`'s offline-analysis glyphs. Changing an API it calls means a follow-up commit there.

## How GUIs consume these objects

- `gui.BehaviorGUI` subclasses return an analyzer from the `createPsych(RUNTIME)` hook; the base then listens for `NewData` on `Psych.Events`, so by the time `onNewData` runs the analyzer has already processed the trial ([[GUI-Framework-Internals]], [[Building-a-Behavior-GUI]]).
- `gui.components.History` and `gui.components.ParameterScatter` take a psychophysics object and subscribe to its `Events.NewData`.
- `gui.components.PsychPlot`, `gui.components.Performance`, and `gui.components.SlidingWindowPerformancePlot` consume `psychophysics.Detection`, and declare it (`psychTypes`) so a GUI whose analysis is a Staircase skips them.
- `gui.components.SessionPerformance` lays out `SessionMetrics.metric`'s fourth output, `support` — the numerator and denominator each value rests on (a sensitivity index carries both of its fractions) — rather than parsing the `Detail` text.
- `gui.AdaptiveTraining` is the operator-facing training window ([[Training-and-Online-Analysis]]). It does not use `psychophysics.Staircase`: it applies its own step rule (`gui.AdaptiveTraining.stepValue`) to one parameter after each trial, where `Staircase` analyses a finished track for reversals and thresholds.
- The base class's `Parameter`, `StimulusTrialType`, `CatchTrialType`, `Bits`, and `BitColors` are `SetObservable`, so widgets can react to their `PostSet` events. `Results` is *not* among them — it is declared `SetAccess = protected` and emits no `PostSet`, so listen for the data-update notification instead.

> ⚠️ **`Results` emits no `PostSet`.** It is `SetAccess = protected` and deliberately not `SetObservable` — a widget that wants to know when results changed must listen to `Events.NewData`, not to the property.
