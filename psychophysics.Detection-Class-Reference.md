# <img src="images/icons/analysis.svg" width="26" height="26" alt=""> `psychophysics.Detection` Class Reference

Hit rate, false-alarm rate, d', A' and bias for a detection task, grouped by unique stimulus value: [obj/+psychophysics/@Detection/Detection.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bpsychophysics/%40Detection/Detection.m).

This page is the class card. For how the package fits together, read [[Psychophysics-Framework]]; for the plots built on it, [[gui.components.PsychPlot|gui.components.PsychPlot-Class-Reference]] and [[gui.components.SlidingWindowPerformancePlot|gui.components.SlidingWindowPerformancePlot-Class-Reference]].

## Table of contents

- [Class diagram](#class-diagram)
- [Inheritance: not a Psych subclass](#inheritance-not-a-psych-subclass)
- [Properties](#properties)
- [Counts, rates, and the two hit rates](#counts-rates-and-the-two-hit-rates)
- [Methods](#methods)
- [Static forwarders](#static-forwarders)
- [Defaults that are decisions](#defaults-that-are-decisions)
- [Usage](#usage)
- [See also](#see-also)

## Class diagram

```mermaid
classDiagram
    direction TB

    class Detection {
        +TRIALS
        +Parameter
        +infCorrection
        +IncludeAborts
        +targetTrialType
        +ttStimulus
        +ttCatch
        +BitsInUse
        +BitColors
        +Events
        +M
        +N
        +RUNTIME
        +DATA
        +trialValues
        +uniqueValues
        +countUniqueValues
        +Count
        +Rate
        +Hit_Rate
        +FA_Rate
        +DPrime
        +APrime
        +Bias
        +ValidParameters
        +ParameterName
        +update_data(src, event)
        +d_prime(H, F, bounds)$
        +a_prime(H, F)$
        +bias(H, F, bounds)$
        +norminv(r, bounds)$
        -parameterField()
    }

    class Metrics {
        +rate()$
        +rateDenominator()$
        +dprime()$
        +aprime()$
        +criterion()$
        +z()$
    }

    class EventHub {
        +NewData
    }
    class BitMask {
        <<enumeration>>
    }

    class PsychPlot
    class Performance
    class SlidingWindowPerformancePlot

    Detection "1" o-- "1" EventHub : Events, re-broadcasts NewData
    Detection ..> Metrics : every formula forwards here
    Detection ..> BitMask : decodes RespCode into M and N
    PsychPlot --> Detection : displays
    Performance --> Detection : displays
    SlidingWindowPerformancePlot --> Detection : displays, and follows IncludeAborts

    note for Detection "handle and matlab.mixin.SetGet -- NOT a psychophysics.Psych subclass. It predates the base class and carries its own listener, DATA unwrapping and Events hub."
```

`Detection` and `Metrics` are in the `psychophysics` package, `EventHub` and `BitMask` in `epsych`, and the three displays in `gui`; the diagram drops the prefixes. `$` marks a static member.

## Inheritance: not a Psych subclass

```matlab
classdef Detection < handle & matlab.mixin.SetGet
```

This is the one analysis in the package that does **not** inherit [[psychophysics.Psych|psychophysics.Psych-Class-Reference]]. It predates the base class and reimplements the parts it needs: its own `NewData` listener, its own `DATA` unwrapping, and its own `epsych.EventHub`.

Two consequences a reader would otherwise re-derive:

- **There is no struct-source construction path.** The constructor is `Detection(RUNTIME, Parameter, targetTrialType)` and unconditionally attaches `addlistener(RUNTIME.EVENTS,'NewData',...)`, so it needs a runtime with an event hub. That is why [[epsych.ReviewSession|epsych.ReviewSession-Class-Reference]] replays a finished session through a **real** `epsych.Runtime` with a real `EventHub` rather than a fake — required, not tidy.
- **`TRIALS` is one subject's trial struct, not the array.** `update_data` assigns `obj.TRIALS = event.Data`, and `DATA` reads `TRIALS.DATA`.

## Properties

### Configuration

| Property | Attributes | Default | Role |
|---|---|---|---|
| `TRIALS` | `SetObservable` | — | The trial structure, normally one element of `RUNTIME.TRIALS`. Replaced on every `NewData` |
| `Parameter` | `SetObservable`, `(1,1)` | — | The `hw.Parameter` whose value groups the analysis |
| `infCorrection` | `SetObservable`, `(1,2) double`, exclusive of 0 and 1 | `[0.05 0.95]` | Clamp applied before the z-transform in `DPrime` and `Bias`. **`APrime` ignores it** |
| `IncludeAborts` | `SetObservable`, `logical` | `false` | Count aborts against `Hit_Rate` and `FA_Rate` as failures to respond |
| `targetTrialType` | `SetObservable`, `epsych.BitMask` | `TrialType_0` (constructor default `Undefined`) | Which trial type `Count`, `Rate`, `trialValues` and `uniqueValues` describe |
| `ttStimulus` / `ttCatch` | `SetObservable`, `epsych.BitMask` | `TrialType_0` / `TrialType_1` | Which trial type is the stimulus and which the catch |
| `BitsInUse` | `SetObservable` | `epsych.BitMask.getResponses` | Response codes a display should visualize |
| `BitColors` | `SetObservable`, `(5,1) string` | five pastel hexes | One color per entry in `BitsInUse` |

`targetTrialType` defaults to `epsych.BitMask.Undefined` **in the constructor**, which the getters read as "every trial type", not as a missing value.

### Computed state

| Property | Attributes | Role |
|---|---|---|
| `Events` | `SetAccess = private` | This analysis's own `epsych.EventHub`; `NewData` is re-broadcast on it after each update |
| `M` | `SetAccess = private` | Logical array per decoded bitmask flag, refreshed by `update_data` |
| `N` | `SetAccess = private` | Counts per decoded flag, from the same `epsych.BitMask.decode` call |
| `RUNTIME` | `SetAccess = private` | The runtime the listener is attached to |
| `Helper` | `Dependent, Hidden` | Deprecated alias for `Events` |

### Dependent

| Property | Returns |
|---|---|
| `DATA` | `TRIALS.DATA`, with any field still holding an `hw.Parameter` handle unwrapped to its `Value` — legacy records only; the runtime writes plain values |
| `responseCodes` | `uint32` row from `DATA.RespCode`, else `DATA.ResponseCode`, else empty |
| `ResponsesEnum` / `ResponsesChar` | The response codes as `epsych.BitMask` values / cellstr names |
| `trialIndex`, `Trial_Index` | `TRIALS.TrialIndex`; `Trial_Index` returns `1` rather than `[]` before any trial |
| `trialCount` | Trials matching `targetTrialType`, or all of them when it is `Undefined` |
| `NumTrials` | `numel(DATA)` — every trial, regardless of type |
| `trialTypes`, `TrialType` | Per-trial types as `epsych.BitMask` values / as numbers |
| `trialValues` | The tracked parameter's value on each `targetTrialType` trial |
| `uniqueValues`, `ParameterValues` | `unique(trialValues)`. `ParameterValues` is the alias `gui.components.PsychPlot` reads |
| `countUniqueValues` | Trials at each unique value |
| `Count`, `Rate` | Struct arrays, one element per unique value — see below |
| `Hit_Rate`, `Miss_Rate`, `FA_Rate`, `CR_Rate` | Scored rates — see below |
| `Hit_Ind`, `Miss_Ind`, `FA_Ind`, `CR_Ind` | Logical masks straight off the response codes, over every trial |
| `DPrime`, `APrime`, `Bias` | One per unique stimulus value, against the session's catch-trial false alarm rate |
| `ValidParameters` | `DATA` field names that are also in `TRIALS.writeparams` |
| `ParameterName` | The analyzed parameter's name. **Settable** to any member of `ValidParameters`, which changes the independent variable |
| `SUBJECT` | `TRIALS.Subject` |

## Counts, rates, and the two hit rates

This is the part that surprises people.

- **`Count`** is a struct array, one element per unique parameter value, with a field per defined `epsych.BitMask` name holding the number of trials at that value carrying the bit. Only `targetTrialType` trials are counted.
- **`Rate`** divides those counts by `countUniqueValues` — the number of trials at that value. So `Rate(i).Hit` is *the proportion of every trial at that value that was a hit*.
- **`Hit_Rate`** is not that. It is `Hit / (Hit + Miss)` at each value, so an aborted trial does not depress the rate, and `IncludeAborts` moves the denominator through `psychophysics.Metrics.rateDenominator`.
- **`FA_Rate`** is `FA / (FA + CR)` over **every catch trial in the session**, replicated across the unique stimulus values so it plots against them. `CR_Rate` and `Miss_Rate` are its and `Hit_Rate`'s complements — with `IncludeAborts` on, `Miss_Rate` is therefore "the proportion that were not hits" rather than the miss rate proper.

> ⚠️ **`DPrime`, `APrime` and `Bias` read `Rate`, not `Hit_Rate`.** Each takes `Rate(i).Hit` at a stimulus value against `Rate(1).FalseAlarm` over the catch trials. On a session containing aborts those denominators differ from `Hit_Rate`'s, so d' and the hit rate on the same plot are not computed over the same trials. The source marks the catch/stimulus toggling in `get.DPrime` as "kludgy and should be reworked".

## Methods

| Method | Role |
|---|---|
| `Detection(RUNTIME, Parameter, targetTrialType)` | Constructor. `targetTrialType` defaults to `epsych.BitMask.Undefined`, meaning every trial type. Attaches the `NewData` listener |
| `update_data(~, event)` | The listener callback: replaces `TRIALS`, re-decodes `M` and `N`, and re-broadcasts `NewData` on `obj.Events` wrapped in `epsych.TrialsData` |
| `delete()` | Deletes the listener, logging any failure through `vprintf(0,1,ME)` |
| `parameterField()` | **Private.** The `DATA` field name — the `ParameterName` override when set, else `Parameter.validName` |

## Static forwarders

All four delegate to [[psychophysics.Metrics|psychophysics.Metrics-Class-Reference]] and are kept because they are public API that lab code and an inherited mixin call.

```matlab
d = psychophysics.Detection.d_prime(hitRate, faRate, bounds);   % Metrics.dprime, Correction="clamp"
a = psychophysics.Detection.a_prime(hitRate, faRate);           % Metrics.aprime
c = psychophysics.Detection.bias(hitRate, faRate, bounds);      % Metrics.criterion
n = psychophysics.Detection.norminv(r, bounds);                 % Metrics.correctRates then Metrics.z
```

Their `bounds` argument defaults to `[0.01 0.99]` — **not** the `[0.05 0.95]` of the `infCorrection` property, which is the historic default of each entry point preserved. `a_prime` takes no bounds at all.

`norminv` carries one behavior change from the code it replaced: an undefined rate now yields `NaN`. The `max`/`min` clamp it replaced dropped `NaN` — `min(NaN,0.99)` is `0.99` — so a missing rate silently became a bound.

## Defaults that are decisions

- **A response code is read from `RespCode` first, `ResponseCode` second.** `ResponseCode` is the older name for the same field and is still what many saved sessions carry. Reading only `RespCode` made such a session analyze as **zero trials — silently**, because every count, rate and d′ then comes back empty rather than erroring, so the failure looked like a subject who never responded. `Detection` is not a `Psych` subclass, so it needs its own resolver; `RespCode` wins where a file carries both, matching every other resolver in the package. Standing check: [tmp/smoke_test_detection_respcode.m](https://github.com/dstolz/epsych2/blob/master/tmp/smoke_test_detection_respcode.m).
- **Reading `DPrime`, `APrime`, `Bias`, `Hit_Rate` or `FA_Rate` writes `targetTrialType`.** Each getter flips the property to `ttCatch`, reads the catch-trial rate, then flips it to `ttStimulus` and leaves it there. A getter with a side effect on an observable property: anything listening to `targetTrialType`, and any subsequent read of `Count`, `Rate` or `trialValues`, sees the stimulus type whatever it was set to before.
- **`Rate` is the proportion of all trials at a value, and stays that way.** `Hit_Rate` used to be `[obj.Rate.Hit]` and no longer is; `Rate` was left alone because it is what displays showing a per-outcome breakdown read.
- **`FA_Rate` is one session-wide number, replicated.** A catch trial carries no stimulus value, so there is nothing to group it by; replication is what lets it be drawn on the same x-axis as the hit rates.
- **`infCorrection` moves d' and bias but never A'.** A' is defined at rates of 0 and 1, so clamping would only bias it toward chance — the correction is passed to `d_prime` and `bias` and withheld from `a_prime` at every call site.
- **Aborts are excluded from `Hit_Rate` and `FA_Rate` by default**, matching the rest of the toolbox. `gui.components.SlidingWindowPerformancePlot` follows `IncludeAborts` from its analysis object rather than carrying its own copy. Before 2026-08-19 this class divided by every trial at a stimulus value while `SessionMetrics` did not, so one session gave two different d'.
- **`M` and `N` are refreshed only by `update_data`.** They are decoded once per `NewData` event rather than per property read, and `Count` slices them; assigning `TRIALS` by hand does not refresh them.
- **`ParameterName` validates against `ValidParameters`.** Setting it to a field that is not a written parameter raises `psychophysics:Detection:invalidParameter`, so switching the independent variable cannot silently group by a field the protocol never wrote. With no `TRIALS` yet, `ValidParameters` is empty and the assertion passes.
- **`Trial_Index` returns 1 before the first trial where `trialIndex` returns `[]`.** The two exist separately because a plot indexing with the value needs a number.

## Usage

```matlab
P = psychophysics.Detection(RUNTIME, RUNTIME.find_parameter('ToneLevel'));

P.uniqueValues        % the stimulus levels presented
P.Hit_Rate            % Hit/(Hit+Miss) at each level
P.FA_Rate             % the session's catch-trial false alarm rate, replicated
P.DPrime              % d' per level, clamped by infCorrection
P.APrime              % A' per level, uncorrected
```

Switching the independent variable and the aborts policy:

```matlab
P.ValidParameters              % the fields the protocol actually wrote
P.ParameterName = 'ToneFreq';
P.IncludeAborts = true;        % score aborts as failures to respond
P.infCorrection = [0.01 0.99]; % moves DPrime and Bias, never APrime
```

Driving a plot, and listening to the analysis rather than the runtime:

```matlab
plt = gui.components.PsychPlot(P, ax);
plt.PlotType = 'APrime';
addlistener(P.Events, 'NewData', @(src,evt) disp(P.DPrime));
```

The statics work on any pair of rates, with no object at all:

```matlab
psychophysics.Detection.a_prime(0.8, 0.2)              % 0.875
psychophysics.Detection.a_prime([0.3 0.6 0.9], 0.2)    % rates broadcast
```

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[psychophysics.Metrics Class Reference|psychophysics.Metrics-Class-Reference]] — the arithmetic every static here forwards to
- [[psychophysics.SessionMetrics Class Reference|psychophysics.SessionMetrics-Class-Reference]] — the session-level summary, over a trial window
- [[psychophysics.Psych Class Reference|psychophysics.Psych-Class-Reference]] — the base class this one does *not* inherit
- [[gui.components.PsychPlot Class Reference|gui.components.PsychPlot-Class-Reference]] · [[gui.components.Performance Class Reference|gui.components.Performance-Class-Reference]] · [[gui.components.SlidingWindowPerformancePlot Class Reference|gui.components.SlidingWindowPerformancePlot-Class-Reference]] — the displays
- [[epsych.BitMask Class Reference|epsych.BitMask-Class-Reference]] · [[epsych.EventHub Class Reference|epsych.EventHub-Class-Reference]] · [[epsych.ReviewSession Class Reference|epsych.ReviewSession-Class-Reference]]
- [[Psychophysics-Framework]] · [[Training-and-Online-Analysis]]
- Repo docs: [psychophysics_Metrics.md](https://github.com/dstolz/epsych2/blob/master/documentation/psychophysics/psychophysics_Metrics.md), [psychophysics_APrime.md](https://github.com/dstolz/epsych2/blob/master/documentation/psychophysics/psychophysics_APrime.md)
