# <img src="images/icons/analysis.svg" width="26" height="26" alt=""> `psychophysics.Psych` Class Reference

The abstract base class every EPsych behavioral analysis inherits — one object that works against a live session or a saved `DATA` array: [obj/+psychophysics/Psych.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bpsychophysics/Psych.m).

This page is the class card. For how the package fits together, read [[Psychophysics-Framework]]; for the long-form rationale, the repo doc linked at the bottom.

## Table of contents

- [Class diagram](#class-diagram)
- [Inheritance](#inheritance)
- [What a subclass must define](#what-a-subclass-must-define)
- [Properties](#properties)
- [Methods](#methods)
- [Protected helpers a subclass inherits](#protected-helpers-a-subclass-inherits)
- [Events](#events)
- [Defaults that are decisions](#defaults-that-are-decisions)
- [Usage](#usage)
- [See also](#see-also)

## Class diagram

```mermaid
classDiagram
    direction TB

    class Psych {
        <<abstract>>
        +Results*
        +Parameter
        +StimulusTrialType
        +CatchTrialType
        +Bits
        +BitColors
        +RUNTIME
        +Events
        +DATA
        +responseCodes
        +responseBits
        +trialCount
        +ExcludedTrials
        +ParameterName
        +refresh()
        +update_data(src, event)
        +delete()
        #recomputeResults_()*
        #afterRefresh_()
        #configureSource_(source)
        #normalizeParameter_(Parameter)
        #notifyDataUpdate_(trialsStruct)
        #trialTypeMask_(bit)
        #trialTypeMasks_(bits, decoded)
        #parameterFieldName_()
        #dataFieldValues_(fieldName)
        #resolveDataFieldName_(candidates)
        #excludedTrialMask_()
        #classIdentifier_(mnemonic)
    }

    class EventHub {
        +NewData
        +NewTrial
        +ModeChange
    }

    class TrialsData
    class BitMask {
        <<enumeration>>
    }

    class SessionMetrics
    class NAFC
    class Staircase
    class BestPEST
    class MLP

    Psych "1" o-- "1" EventHub : owns, re-broadcasts NewData on
    Psych ..> TrialsData : notify payload
    Psych ..> BitMask : decodes RespCode
    Psych <|-- SessionMetrics
    Psych <|-- NAFC
    Psych <|-- Staircase
    Psych <|-- BestPEST
    Psych <|-- MLP

    note for Psych "handle and matlab.mixin.SetGet. psychophysics.Detection is NOT a subclass -- it predates this base and carries its own listener, DATA extraction and Events hub."
```

`Psych`, `SessionMetrics`, `NAFC`, `Staircase`, `BestPEST` and `MLP` are in the `psychophysics` package; `EventHub`, `TrialsData` and `BitMask` are in `epsych`. The diagram drops the prefixes.

## Inheritance

```matlab
classdef (Abstract) Psych < handle & matlab.mixin.SetGet
```

| Superclass | Buys |
|---|---|
| `handle` | Reference semantics — a GUI, a trial selector, and the runtime all hold the same analysis object |
| `matlab.mixin.SetGet` | `set(obj,'Prop',val)` / `get(obj,'Prop')`, which generic GUI code uses without knowing the class |

[[psychophysics.Detection|psychophysics.Detection-Class-Reference]] is **not** a subclass. It declares `handle & matlab.mixin.SetGet` directly and reimplements the listener, the `DATA` unwrapping, and the `Events` hub. That matters beyond tidiness: it is the reason [[epsych.ReviewSession|epsych.ReviewSession-Class-Reference]] cannot feed it through a struct-source path and needs a real `epsych.Runtime` with a real `epsych.EventHub` behind a review.

## What a subclass must define

Two members, and omitting either one makes the subclass unconstructable.

| Member | Kind | Contract |
|---|---|---|
| `Results` | property, `Abstract, SetAccess = protected` | Whatever this analysis computes. Every shipped subclass declares it as a struct with every field present from the start, so a display can read `Results.X` before the first trial |
| `recomputeResults_()` | method, `Abstract, Access = protected` | Recompute `Results` from the current `DATA`. Called by `refresh` and by `update_data`; never called directly by a consumer |

`afterRefresh_()` is the optional third hook — concrete, a no-op on the base — and runs immediately after `recomputeResults_`. `NAFC` and `Staircase` use it to redraw a plot.

## Properties

### Configuration

| Property | Attributes | Default | Role |
|---|---|---|---|
| `Parameter` | `SetObservable` | `[]` | The tracked `hw.Parameter` object online, or a `DATA` field name offline. May be empty for an analysis that needs no independent variable |
| `StimulusTrialType` | `SetObservable`, `epsych.BitMask` | `TrialType_0` | Which trial type counts as a stimulus trial |
| `CatchTrialType` | `SetObservable`, `epsych.BitMask` | `TrialType_1` | Which trial type counts as a catch trial |
| `Bits` | `SetObservable`, `epsych.BitMask` array | `epsych.BitMask.getResponses` | Response codes a display should visualize |
| `BitColors` | `SetObservable`, `string` | `epsych.BitMask.getDefaultColors(getResponses)` | One color per entry in `Bits` |

### State

| Property | Attributes | Role |
|---|---|---|
| `RUNTIME` | `SetAccess = protected` | The `epsych.Runtime` in online mode; empty offline. Emptiness **is** the mode flag — every subclass tests `isempty(obj.RUNTIME)` |
| `DATA` | `SetAccess = protected` | The per-trial struct array. Replaced wholesale by `update_data`, never appended to |
| `Events` | `SetAccess = protected` | This analysis's own `epsych.EventHub`, one per object |

### Dependent

| Property | Returns |
|---|---|
| `responseCodes` | `uint32` row of the per-trial response codes, from whichever of `RespCode` or `ResponseCode` `DATA` carries — `RespCode` is tried first. Empty `uint32` when neither exists |
| `responseBits` | One `epsych.BitMask` per trial, decoded and reduced to the members of `Bits`. A trial matching none reads as `epsych.BitMask(0)` |
| `trialCount` | `numel(DATA)` |
| `ExcludedTrials` | The stored exclusions, as given: a logical mask or 1-based indices. **Settable** |
| `ParameterName` | Display name — the string itself when `Parameter` is one, else `Parameter.Name`, else the class name. `""` when `Parameter` is empty |
| `Helper` | `Hidden`. Deprecated alias for `Events`, kept so paradigm GUIs written against the old name keep working |

## Methods

| Method | Role |
|---|---|
| `Psych(source, Parameter, ExcludedTrials=)` | Constructor. `source` is an `epsych.Runtime` (online) or a `DATA` struct array (offline); a struct routes to `DATA` and no listener is attached |
| `refresh()` | Recompute, run `afterRefresh_`, then notify. The offline entry point after changing anything the results depend on |
| `update_data(~, event)` | The `NewData` listener callback. Assigns `obj.DATA = event.Data.DATA`, recomputes, and re-broadcasts |
| `delete()` | Deletes the runtime listener, so an online analysis leaves no stale subscription behind |

## Protected helpers a subclass inherits

These are the reason a subclass is short. None of them is worth reimplementing.

| Helper | Role |
|---|---|
| `parameterFieldName_()` | The `DATA` field name for the tracked parameter — the string itself, else `Parameter.validName` |
| `dataFieldValues_(fieldName)` | The field's values as a row vector, with legacy `Value` containers unwrapped by `unwrapValueContainer_` |
| `resolveDataFieldName_(candidates)` | First candidate name actually present in `DATA`; `""` on a miss |
| `trialTypeValues_()` | The numeric `TrialType` values, or `[]` when the field is absent |
| `trialTypeMask_(bit)` | Logical mask for one trial type, padded or trimmed to `trialCount`, with excluded trials forced false |
| `trialTypeMasks_(bits, decoded)` | The same for several trial types at once, **sharing one `TrialType` extraction or one `epsych.BitMask.decode`** across all of them |
| `bitMaskToTrialTypeValue_(bit)` | `TrialType_k` → the numeric `k` saved in `DATA` |
| `excludedTrialMask_()` | The exclusions as a logical mask the length of `DATA` |
| `normalizeExcludedTrialsValue_(v)` | Validation: empty, a logical mask, or finite positive integers. Anything else throws a class-scoped `MException` |
| `classIdentifier_(mnemonic)` | `psychophysics:Staircase:MissingParameterField` and friends — the identifier is built from `class(obj)`, so a subclass's errors are attributed to the subclass |
| `notifyDataUpdate_(trialsStruct)` | Wrap in `epsych.TrialsData` and `notify` on `obj.Events` |

## Events

The class declares no events of its own. It **owns** an `epsych.EventHub` and re-broadcasts on it, which makes every analysis object a secondary event source:

```matlab
addlistener(P.Events, 'NewData', @(src,evt) disp(P.Results));
```

A listener on the analysis sees results that are already recomputed; a listener on `RUNTIME.EVENTS` sees the raw trial data and has to ask. That ordering is the whole point of the local hub.

`notifyDataUpdate_` returns without notifying when there is no runtime `TRIALS` to build a payload from, so an offline `refresh()` recomputes silently.

## Defaults that are decisions

- **Emptiness of `RUNTIME` is the mode.** `configureSource_` routes a struct to `DATA` and anything else to `RUNTIME`; there is no `IsOnline` flag to keep in step, and the listener is attached only when a runtime is present.
- **Online mode refuses a `DATA` field name for `Parameter`.** `normalizeParameter_` throws `<class>:InvalidParameter` with `throwAsCaller`, so the error points at the constructor call rather than into the base class. Offline, a field name is the ordinary form.
- **`update_data` takes the WHOLE `DATA` array out of the payload and recomputes.** Nothing is accumulated incrementally. That is what makes one notify carrying `Data(1:k)` worth k notifies, and it is the property [[epsych.ReviewSession|epsych.ReviewSession-Class-Reference]] relies on to make seeking backward cost exactly what seeking forward costs.
- **Assigning `ExcludedTrials` recomputes — but only on a real change.** The setter compares with `isequaln` and returns early, so re-assigning the same exclusions in a GUI callback loop is free.
- **Exclusions are applied inside every trial-type mask**, not left to the caller. A subclass that asks for the stimulus mask gets a mask with excluded trials already false.
- **`trialTypeMasks_` shares one extraction across every requested trial type.** Asking for the stimulus mask and the catch mask separately paid for that whole-session `TrialType` read, or that whole-session `decode`, twice.
- **A response code is read from `RespCode` first, `ResponseCode` second.** Both names are in the wild; the lookup is one helper, so a third spelling would be one line.
- **Classification lives here, not in [[psychophysics.Metrics|psychophysics.Metrics-Class-Reference]].** Turning a response-code vector into four counts needs the trial-type masks, the exclusion mask, and an aborts policy — all properties of a session rather than arithmetic. `Metrics.fromCounts` is the seam between the two.

## Usage

The minimal subclass is three things: a concrete `Results`, a call to the base constructor, and `recomputeResults_`.

```matlab
classdef MyAnalysis < psychophysics.Psych
    properties (SetAccess = protected)
        Results = struct()
    end

    methods
        function obj = MyAnalysis(source, Parameter, options)
            arguments
                source = []
                Parameter = []
                options.ExcludedTrials = []
            end
            obj = obj@psychophysics.Psych(source, Parameter, ...
                ExcludedTrials=options.ExcludedTrials);
            if isempty(obj.RUNTIME)
                obj.refresh();     % offline: compute now, nothing will call us
            end
        end
    end

    methods (Access = protected)
        function recomputeResults_(obj)
            values = obj.dataFieldValues_(obj.parameterFieldName_());
            mask   = obj.trialTypeMask_(obj.StimulusTrialType);
            obj.Results = struct('Values', values, 'SelectedMask', mask);
        end
    end
end
```

Online and offline, and excluding the warm-up trials:

```matlab
P = MyAnalysis(RUNTIME, RUNTIME.find_parameter('ToneLevel'));  % follows NewData
P = MyAnalysis(Data, "ToneLevel");                             % saved session
P.ExcludedTrials = 1:5;                                        % triggers a refresh
```

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[psychophysics.Metrics Class Reference|psychophysics.Metrics-Class-Reference]] — the arithmetic this class feeds counts to
- [[psychophysics.SessionMetrics Class Reference|psychophysics.SessionMetrics-Class-Reference]] · [[psychophysics.NAFC Class Reference|psychophysics.NAFC-Class-Reference]] · [[psychophysics.Staircase Class Reference|psychophysics.Staircase-Class-Reference]] · [[psychophysics.BestPEST Class Reference|psychophysics.BestPEST-Class-Reference]] · [[psychophysics.MLP Class Reference|psychophysics.MLP-Class-Reference]] — the subclasses
- [[psychophysics.Detection Class Reference|psychophysics.Detection-Class-Reference]] — the analysis that is *not* one
- [[epsych.EventHub Class Reference|epsych.EventHub-Class-Reference]] · [[epsych.BitMask Class Reference|epsych.BitMask-Class-Reference]] · [[epsych.TrialsData Class Reference|epsych.TrialsData-Class-Reference]]
- [[Psychophysics-Framework]] · [[Training-and-Online-Analysis]] · [[Runtime-and-Events]]
- Repo doc: [psychophysics_Psych.md](https://github.com/dstolz/epsych2/blob/master/documentation/psychophysics/psychophysics_Psych.md)
