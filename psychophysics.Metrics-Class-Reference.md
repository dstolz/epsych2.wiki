# <img src="images/icons/analysis.svg" width="26" height="26" alt=""> `psychophysics.Metrics` Class Reference

Stateless signal-detection arithmetic — the z-transform, d', criterion, A', B'' and proportion correct — shared by every analysis class: [obj/+psychophysics/Metrics.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bpsychophysics/Metrics.m).

This page is the class card. For how the package fits together, read [[Psychophysics-Framework]]; for the long-form rationale, worked correction tables, and the verification suite, the repo doc linked at the bottom.

## Table of contents

- [Class diagram](#class-diagram)
- [Not constructible](#not-constructible)
- [Constants](#constants)
- [Corrections for rates of 0 and 1](#corrections-for-rates-of-0-and-1)
- [Methods: rates in](#methods-rates-in)
- [Methods: counts in](#methods-counts-in)
- [Private helpers](#private-helpers)
- [Defaults that are decisions](#defaults-that-are-decisions)
- [Usage](#usage)
- [See also](#see-also)

## Class diagram

```mermaid
classDiagram
    direction LR

    class Metrics {
        +DEFAULT_BOUNDS$
        +CORRECTIONS$
        +z(p)$
        +zinv(n)$
        +rate(num, den)$
        +rateDenominator(nScored, nAbort, includeAborts)$
        +correctRates(H, F, options)$
        +dprime(H, F, options)$
        +criterion(H, F, options)$
        +criterionRelative(H, F, options)$
        +lnBeta(H, F, options)$
        +beta(H, F, options)$
        +aprime(H, F)$
        +bprimeprime(H, F)$
        +percentCorrect(H, F)$
        +dprime2AFC(pc, options)$
        +fromCounts(nHit, nMiss, nFA, nCR, options)$
        -applyCorrection_(H, F, opts)$
        -correctOne_(p, n, mode, bounds, name)$
        -clampKeepNaN_(p, lo, hi)$
        -broadcast_(varargin)$
    }

    class Psych {
        <<abstract>>
        +trialTypeMasks_()
        +excludedTrialMask_()
    }
    class SessionMetrics {
        +CorrectionMode
        +IncludeAborts
    }
    class Detection {
        +infCorrection
        +IncludeAborts
    }
    class Simulator

    SessionMetrics ..> Metrics : fromCounts
    Detection ..> Metrics : rate, rateDenominator, dprime, aprime, criterion
    Simulator ..> Metrics : halfcell summaries
    Psych ..> Metrics : counts cross this seam

    note for Metrics "Every method is static and pure. The private constructor makes the class a namespace -- one that handed out empty instances would invite someone to give it state."
```

`Metrics`, `Psych`, `SessionMetrics` and `Detection` are in the `psychophysics` package and `Simulator` is `teensy.Simulator`; the diagram drops the prefixes. `$` marks a static member.

## Not constructible

```matlab
methods (Access = private)
    function obj = Metrics()
    end
end
```

The constructor is private on purpose: this is arithmetic, not an object. It holds no data, no runtime, and no state, so the same call works online, offline, in a test, or at the command line.

It also never touches `epsych.BitMask`, `DATA`, or `RUNTIME`. Turning a response-code vector into four counts needs the trial window, the exclusion mask, and an aborts policy — all of which belong to a session, and all of which live in [[psychophysics.Psych|psychophysics.Psych-Class-Reference]]. `fromCounts` is the seam.

## Constants

| Constant | Value | Meaning |
|---|---|---|
| `DEFAULT_BOUNDS` | `[0.01 0.99]` | The clamp applied by the `"clamp"` correction when `Bounds` is not given |
| `CORRECTIONS` | `["none","clamp","halfcell","loglinear"]` | Every correction mode, for validation messages and for a GUI offering the choice |

`CORRECTIONS` is duplicated in the `mustBeMember` validator on every method that takes one, because a validator cannot reference a class constant. `tmp/smoke_test_metrics.m` checks that the two lists still agree.

## Corrections for rates of 0 and 1

A hit rate of exactly 1 sends the z-transform to `+Inf`. What to do about that is a scientific choice rather than an implementation detail, so **it is named at every call**:

| `Correction` | Rule | Needs counts | Reference |
|---|---|---|---|
| `"none"` | rates as given; 0 → `-Inf`, 1 → `+Inf` | no | — |
| `"clamp"` (default) | pull into `Bounds`, default `[0.01 0.99]` | no | — |
| `"halfcell"` | 0 → `1/(2N)`, 1 → `1-1/(2N)`; interior rates untouched | **yes** | Macmillan & Kaplan (1985) |
| `"loglinear"` | every rate → `(nYes + 0.5)/(N + 1)` | **yes** | Hautus (1995) |

The two N-dependent modes need `NSignal` / `NNoise`, and **error rather than falling back to a clamp** when they are missing:

```matlab
psychophysics.Metrics.dprime(H, F, Correction="loglinear")
% psychophysics:Metrics:CountsRequired
```

A rate with no trials behind it stays `NaN` under every correction: `0.5/0` is `Inf`, and log-linear's `(0*0 + 0.5)/(0 + 1)` would report a fabricated 50%.

## Methods: rates in

Every method is `Static`. Every one broadcasts, so a row of per-level hit rates pairs with a scalar false alarm rate.

| Method | Formula | Notes |
|---|---|---|
| `z(p)` | `-sqrt(2)*erfcinv(2*p)` | Inverse normal CDF. No correction: 0 and 1 give ∓`Inf`; `NaN` and out-of-range give `NaN` |
| `zinv(n)` | `0.5*erfc(-n/sqrt(2))` | Forward normal CDF. Generates the rates a known d' and c would produce — how the smoke test checks the arithmetic against theory rather than against itself |
| `rate(num, den)` | `num./den` | `NaN` where `den == 0`. No trials of a kind is not a rate of zero |
| `rateDenominator(nScored, nAbort, includeAborts)` | `nScored (+ nAbort)` | The aborts policy, in one function |
| `correctRates(H, F, ...)` | — | Returns the corrected pair. **Public**, because "which rates went in" is the first question asked of a surprising d' |
| `dprime(H, F, ...)` | `z(H) - z(F)` | 0 is chance; above about 4 the number is governed by the correction rather than the data |
| `criterion(H, F, ...)` | `-(z(H) + z(F))/2` | 0 unbiased, positive conservative. The unambiguous name for what `Detection.bias` returns |
| `criterionRelative(H, F, ...)` | `c/d'` | Bias comparable across subjects whose d' differ. Undefined at `d' = 0`, and the `NaN`/`Inf` is reported rather than papered over |
| `lnBeta(H, F, ...)` | `(z(F)² - z(H)²)/2` | Equals `c·d'`. Prefer it to `beta` for anything averaged or plotted |
| `beta(H, F, ...)` | `exp(lnBeta)` | Present because the literature uses the name; spans orders of magnitude |
| `aprime(H, F)` | Grier (1971) | **Takes no correction.** `H == F` returns exactly 0.5 |
| `bprimeprime(H, F)` | Grier (1971) | Nonparametric bias, −1 liberal to +1 conservative. No correction; both rates at 0 or 1 return 0 |
| `percentCorrect(H, F)` | `(H + 1 - F)/2` | **Balanced** proportion correct — what an equal number of signal and catch trials would have produced |
| `dprime2AFC(pc, ...)` | `sqrt(2)*z(pc)` | Takes `NSignal` (the number of 2AFC trials); there is no `NNoise` to give |

Shared options on every corrected method: `Correction` (default `"clamp"`), `Bounds` (default `[0.01 0.99]`, validated exclusive of 0 and 1), `NSignal`, `NNoise`.

Rates are fractions, not percentages, everywhere in this package.

## Methods: counts in

`fromCounts(nHit, nMiss, nFA, nCR, ...)` returns every metric above in one struct. It is the entry point the N-dependent corrections exist for: the counts are already present, so nothing has to be un-divided to recover the trial numbers behind a rate.

| Option | Default | Meaning |
|---|---|---|
| `AbortSignal`, `AbortNoise` | `0` | Aborted stimulus and catch trials |
| `IncludeAborts` | `false` | Charge each abort to the rate its trial belongs to |
| `Correction` | `"clamp"` | See above; `NSignal`/`NNoise` are supplied internally |
| `Bounds` | `[0.01 0.99]` | For `"clamp"` |

| Returned field | Contents |
|---|---|
| `N` | `Hit`, `Miss`, `FalseAlarm`, `CorrectReject`, `AbortSignal`, `AbortNoise`, `Signal`, `Noise`, `Total`. `Signal` and `Noise` are the denominators **actually used** |
| `Rate` | `Hit`, `Miss`, `FalseAlarm`, `CorrectReject`, `Correct` — all observed, uncorrected |
| `RateCorrected` | `Hit`, `FalseAlarm` as the z-transform actually saw them |
| `Correction`, `Bounds`, `IncludeAborts` | What was applied, so a result is self-describing |
| `DPrime`, `Criterion`, `CriterionRelative`, `LnBeta`, `Beta` | Parametric, from the corrected rates |
| `APrime`, `BPrimePrime` | Nonparametric, from the **observed** rates |
| `PercentCorrect` | Observed, `(nHit + nCR)/(nSignal + nNoise)` |
| `PercentCorrectBalanced` | `(H + 1 - F)/2` |

All four counts broadcast, so a row of per-level hit counts against a scalar catch-trial pair returns a row of every metric in one call. `fromCounts` takes **no** `NSignal`/`NNoise`: supplying them would be a second, contradictory source of truth.

## Private helpers

Documented because two of them explain a behavior nothing else would.

| Helper | Role |
|---|---|
| `applyCorrection_(H, F, opts)` | The single implementation behind `correctRates` and every metric |
| `correctOne_(p, n, mode, bounds, countName)` | Corrects one rate, so the hit and false alarm rates each answer to their own trial count and `dprime2AFC` — which has only one rate — shares the code. This is where the N-dependent modes raise `CountsRequired` |
| `clampKeepNaN_(p, lo, hi)` | Pulls `p` into bounds **without inventing a value for NaN**. Comparison is false at `NaN`, so indexed assignment leaves it alone |
| `broadcast_(varargin)` | Expands every input to their common implicit-expansion size by summing `zeros(size(...))`, so no value participates and neither `NaN` nor `Inf` can leak from one argument into another |

## Defaults that are decisions

- **`z`, never `norminv`.** An unqualified `norminv(p)` inside a classdef resolves to the Statistics Toolbox function rather than to the static method — which is the only reason the `psychophysics.Detection.norminv` this class replaced ever worked. Building `z` on `erfcinv` also takes the toolbox out of the dependency list for d' entirely, and the smoke test scans the source to keep it that way.
- **`NaN` propagates instead of becoming a bound.** MATLAB's two-argument `min` and `max` treat `NaN` as missing — `min(NaN, 0.99)` is `0.99` — so the obvious `max(min(p,hi),lo)` silently turned "no catch trials" into "99% false alarms". Three call sites in the toolbox carried a workaround for that and a fourth did not.
- **The N-dependent corrections error rather than guess.** A silent fallback to a clamp is precisely how this toolbox came to have three correction defaults nobody chose.
- **Aborts are excluded from rate denominators by default.** An abort is usually a lapse of engagement rather than a wrong answer, and counting it makes a distracted session look insensitive rather than incomplete. `rateDenominator` is the one place the convention lives; every class computing a rate takes an `IncludeAborts` option and routes through it. Before 2026-08-19 `SessionMetrics` excluded aborts while `Detection.Hit_Rate`, the sliding-window plot, and the offline examples divided by *every* trial at a stimulus value, so one session gave two different d'.
- **A' and B'' are computed from the observed rates, never the corrected ones.** Both are defined at 0 and 1; correcting them would only bias them toward chance. In `fromCounts` this is explicit — the parametric metrics take `Hc`/`Fc`, the nonparametric ones take `H`/`F`.
- **`correctRates` is public.** Every metric routes through it, so what it returns is what was used.
- **Balanced and observed percent correct are returned under different names.** With 90 stimulus and 10 catch trials the two differ, and the difference is the trial mix, not the subject.
- **`fromCounts` corrects once.** The metrics inside it take the already-corrected rates directly rather than routing back through the public methods, which would apply the correction a second time.

## Usage

```matlab
psychophysics.Metrics.dprime(0.9, 0.1)                          % 2.5631
psychophysics.Metrics.dprime(1.0, 0.1)                          % 3.6079, clamped
psychophysics.Metrics.dprime(1.0, 0.1, Correction="none")       % Inf
psychophysics.Metrics.criterion(0.6, 0.2, Correction="none")    % 0.2941
```

Per stimulus level, count-aware — the counts vary per level, so the correction does too:

```matlab
nGo    = [8 7 7 7 8];
nHit   = [2 3 4 7 8];
hitRate = psychophysics.Metrics.rate(nHit, nGo);
dprime  = psychophysics.Metrics.dprime(hitRate, 0.22, ...
    Correction="loglinear", NSignal=nGo, NNoise=23);
```

Everything at once, and the aborts policy:

```matlab
S = psychophysics.Metrics.fromCounts(24, 13, 5, 18, Correction="loglinear");
S.DPrime, S.Criterion, S.APrime, S.BPrimePrime

psychophysics.Metrics.fromCounts(8, 2, 3, 7, AbortSignal=5)                     % H = 0.80
psychophysics.Metrics.fromCounts(8, 2, 3, 7, AbortSignal=5, IncludeAborts=true) % H = 0.53
```

Passing abort counts while `IncludeAborts` is false changes nothing, so a caller can pass them unconditionally and flip one option.

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[psychophysics.SessionMetrics Class Reference|psychophysics.SessionMetrics-Class-Reference]] — the stateful session-level consumer
- [[psychophysics.Detection Class Reference|psychophysics.Detection-Class-Reference]] — per-stimulus-value grouping, and the four statics that forward here
- [[psychophysics.Psych Class Reference|psychophysics.Psych-Class-Reference]] — where trial classification lives
- [[gui.components.SessionPerformance Class Reference|gui.components.SessionPerformance-Class-Reference]] · [[gui.components.SlidingWindowPerformancePlot Class Reference|gui.components.SlidingWindowPerformancePlot-Class-Reference]] · [[gui.Helper Class Reference|gui.Helper-Class-Reference]] — the display consumers and the mixin forwarders
- [[Psychophysics-Framework]] · [[Training-and-Online-Analysis]]
- Repo docs: [psychophysics_Metrics.md](https://github.com/dstolz/epsych2/blob/master/documentation/psychophysics/psychophysics_Metrics.md), [psychophysics_APrime.md](https://github.com/dstolz/epsych2/blob/master/documentation/psychophysics/psychophysics_APrime.md)
