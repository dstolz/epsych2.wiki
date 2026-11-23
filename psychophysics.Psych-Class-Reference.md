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
        +setData(DATA)
        +delete()
        #recomputeResults_()*
        #afterRefresh_()
        #configureSource_(source)
        #normalizeParameter_(Parameter)
        #notifyDataUpdate_(trialsStruct)
        #perTrialNumeric_(fieldName, fill)
        #trialTypeValues_()
        #trialTypeMasks_(bits, decoded)
        #parameterFieldName_()
        #dataFieldValues_(fieldName)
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

    class Detection
    class SessionMetrics
    class NAFC
    class Staircase
    class BestPEST
    class MLP

    Psych "1" o-- "1" EventHub : owns one, made in the constructor
    Psych ..> TrialsData : notify payload
    Psych ..> BitMask : decodes RespCode
    Psych <|-- Detection
    Psych <|-- SessionMetrics
    Psych <|-- NAFC
    Psych <|-- Staircase
    Psych <|-- BestPEST
    Psych <|-- MLP

    note for Psych "handle and matlab.mixin.SetGet. Every analysis class in the package is a subclass -- Detection since 2026-11-17."
```

`Psych`, `Detection`, `SessionMetrics`, `NAFC`, `Staircase`, `BestPEST` and `MLP` are in the `psychophysics` package; `EventHub`, `TrialsData` and `BitMask` are in `epsych`. The diagram drops the prefixes. `*` marks the two abstract members; the protected list is abridged — the full set is under [Protected helpers](#protected-helpers-a-subclass-inherits).

## Inheritance

```matlab
classdef (Abstract) Psych < handle & matlab.mixin.SetGet
```

| Superclass | Buys |
|---|---|
| `handle` | Reference semantics — a GUI, a trial selector, and the runtime all hold the same analysis object |
| `matlab.mixin.SetGet` | `set(obj,'Prop',val)` / `get(obj,'Prop')`, which generic GUI code uses without knowing the class |

Every analysis in the package derives from it. [[psychophysics.Detection|psychophysics.Detection-Class-Reference]] was the exception until 2026-11-17 — it declared `handle & matlab.mixin.SetGet` directly and reimplemented the listener, the `DATA` unwrapping, and the `Events` hub, which is where most of its defects came from. It is now the compact example of a subclass: it overrides `normalizeParameter_` (to take a `DATA` field name online) and `update_data` (to filter by box).

## What a subclass must define

Two members, and omitting either one makes the subclass unconstructable.

| Member | Kind | Contract |
|---|---|---|
| `Results` | property, `Abstract, SetAccess = protected` | Whatever this analysis computes. Every shipped subclass declares it as a struct with every field present from the start, so a display can read `Results.X` before the first trial |
| `recomputeResults_()` | method, `Abstract, Access = protected` | Recompute `Results` from the current `DATA`. Called by `refresh` and by `update_data`; never called directly by a consumer |

`afterRefresh_()` is the optional third hook — concrete, a no-op on the base — and runs immediately after `recomputeResults_`. `NAFC` and `Staircase` use it to redraw a plot — handed to `epsych.EventHub.deferFor`, so during a session the redraw runs after the next trial is dispatched. Analysis is never deferred: `recomputeResults_` runs inside `NewData`, where the next trial's selection can depend on it.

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
| `DATA` | `SetAccess = protected` | The per-trial struct array. Replaced wholesale by `update_data` (online) or `setData` (offline), never appended to |
| `Events` | `SetAccess = protected` | This analysis's own `epsych.EventHub`, **made in the constructor**, one per object |

### Dependent

| Property | Returns |
|---|---|
| `responseCodes` | `uint32` row, **one code per trial**, from whichever of `RespCode` or `ResponseCode` `DATA` carries — `RespCode` is tried first. A trial that recorded no code reads `0` (no outcome bit, i.e. Undefined) rather than being dropped. Empty `uint32` when neither field exists |
| `responseBits` | One `epsych.BitMask` per trial, reduced to the members of `Bits` by `epsych.BitMask.responseBits` — the rule `gui.components.History` shares, so an analysis that is not a `Psych` labels its trials identically |
| `trialCount` | `numel(DATA)` |
| `ExcludedTrials` | The stored exclusions, as given: a logical mask or 1-based indices. **Settable** |
| `ParameterName` | Display name — the string itself when `Parameter` is one, else `Parameter.Name`, else the class name. `""` when `Parameter` is empty |
| `Helper` | `Hidden`. Deprecated alias for `Events`, kept so paradigm GUIs written against the old name keep working |

## Methods

| Method | Role |
|---|---|
| `Psych(source, Parameter, ExcludedTrials=)` | Constructor. `source` is an `epsych.Runtime` (online) or a `DATA` struct array (offline); a struct routes to `DATA` and no listener is attached |
| `refresh()` | Recompute, run `afterRefresh_`, then notify — online and offline alike. The offline entry point after changing anything the results depend on |
| `update_data(~, event)` | The `NewData` listener callback. Assigns `obj.DATA = event.Data.DATA`, recomputes, and re-broadcasts. Writes no log record: it runs for every analysis on every trial, inside the trial boundary |
| `setData(DATA)` | **Offline only.** Replace the trials and `refresh` — the one door through which a saved session's trials change under an existing object (a review tool paging through sessions, a script narrowing one). On a runtime-bound analysis it throws `<class>:OnlineSetData` |
| `delete()` | Deletes the runtime listener, so an online analysis leaves no stale subscription behind |

## Protected helpers a subclass inherits

These are the reason a subclass is short. None of them is worth reimplementing.

| Helper | Role |
|---|---|
| `parameterFieldName_()` | The `DATA` field name for the tracked parameter — the string itself, else `Parameter.validName` |
| `perTrialNumeric_(fieldName, fill)` | **One double per trial** — `v(k)` is always trial `k` — with `fill` where a trial recorded no numeric scalar (empty, a vector, text). Unwraps `Value` containers; vectorized when every value is a scalar. Use it wherever values must line up with trials |
| `dataFieldValues_(fieldName)` | The field's values as a row vector, with legacy `Value` containers unwrapped by `unwrapValueContainer_`. It concatenates, so a trial whose value is empty is **dropped** and every later value moves up one — prefer `perTrialNumeric_` when alignment matters |
| `resolveDataFieldName_(candidates)` | First candidate name actually present in `DATA`; `""` on a miss |
| `trialTypeValues_()` | The numeric `TrialType` values, one per trial, `NaN` where a trial recorded none; `[]` when the field is absent **or empty on every trial**, so the trial types then come from the response-code bits |
| `trialTypeMask_(bit)` | Logical mask for one trial type, padded or trimmed to `trialCount`, with excluded trials forced false |
| `trialTypeMasks_(bits, decoded)` | The same for several trial types at once, **sharing one `TrialType` extraction or one `epsych.BitMask.decode`** across all of them |
| `bitMaskToTrialTypeValue_(bit)` | `TrialType_k` → the numeric `k` saved in `DATA` |
| `excludedTrialMask_()` | The exclusions as a logical mask the length of `DATA` |
| `normalizeExcludedTrialsValue_(v)` | Validation: empty, a logical mask, or finite positive integers. Anything else throws a class-scoped `MException` |
| `classIdentifier_(mnemonic)` | `psychophysics:Staircase:MissingParameterField` and friends — the identifier is built from `class(obj)`, so a subclass's errors are attributed to the subclass |
| `normalizeParameter_(Parameter)` | Validates `Parameter` for the mode. Overridable — `Detection` overrides it to accept a field name online |
| `afterRefresh_()` | No-op hook run after every recompute |
| `notifyDataUpdate_(trialsStruct)` | Wrap in `epsych.TrialsData` and `notify` on `obj.Events`. With no payload given it builds one (see [Events](#events)) |

## Events

The class declares no events of its own. It **owns** an `epsych.EventHub` and re-broadcasts on it, which makes every analysis object a secondary event source:

```matlab
addlistener(P.Events, 'NewData', @(src,evt) disp(P.Results));
```

A listener on the analysis sees results that are already recomputed; a listener on `RUNTIME.EVENTS` sees the raw trial data and has to ask. That ordering is the whole point of the local hub.

The payload depends on the source:

| Source | Payload of the re-broadcast `NewData` |
|---|---|
| Online, from `update_data` | The runtime's own event data, forwarded |
| Online, `refresh()` with one `TRIALS` entry | `RUNTIME.TRIALS` |
| Online, `refresh()` on a multi-box runtime | Built from the object's own `DATA` (`epsych.TrialsData` takes one entry) |
| Offline (`refresh`, `setData`, an `ExcludedTrials` change) | Built from `DATA`, with empty `Subject` and `BoxID` |

An offline analysis therefore broadcasts exactly as an online one does on a trial, so a `gui.components.History` table or a pop-out over a saved session follows it. Before 2026-10-07 an offline refresh recomputed silently.

## Defaults that are decisions

- **One `Events` hub per object, made in the constructor.** A handle as a property *default* is evaluated once per class, so until 2026-11-17 every analysis in a session shared one hub and each one's `NewData` fired every other's listeners.
- **Per-trial reads never drop a trial.** `[DATA.(f)]` silently skips an empty value and slides every later value onto the wrong trial; `responseCodes` (fill `0`) and `trialTypeValues_` (fill `NaN`) read through `perTrialNumeric_` for that reason.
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
- [[psychophysics.Detection Class Reference|psychophysics.Detection-Class-Reference]] · [[psychophysics.SessionMetrics Class Reference|psychophysics.SessionMetrics-Class-Reference]] · [[psychophysics.NAFC Class Reference|psychophysics.NAFC-Class-Reference]] · [[psychophysics.Staircase Class Reference|psychophysics.Staircase-Class-Reference]] · [[psychophysics.BestPEST Class Reference|psychophysics.BestPEST-Class-Reference]] · [[psychophysics.MLP Class Reference|psychophysics.MLP-Class-Reference]] — the subclasses
- [[epsych.EventHub Class Reference|epsych.EventHub-Class-Reference]] · [[epsych.BitMask Class Reference|epsych.BitMask-Class-Reference]] · [[epsych.TrialsData Class Reference|epsych.TrialsData-Class-Reference]]
- [[Psychophysics-Framework]] · [[Training-and-Online-Analysis]] · [[Runtime-and-Events]]
- Repo doc: [psychophysics_Psych.md](https://github.com/dstolz/epsych2/blob/master/documentation/psychophysics/psychophysics_Psych.md)
