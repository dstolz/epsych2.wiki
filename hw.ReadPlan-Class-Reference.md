# <img src="images/icons/hardware.svg" width="26" height="26" alt=""> `hw.ReadPlan` Class Reference

A fixed list of `hw.Parameter` objects read with one backend call per interface instead of one per parameter: [obj/+hw/ReadPlan.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bhw/ReadPlan.m).

This page is the class card. For the cost model behind it — why a property get is the expensive part of a read — see [Runtime_Performance.md](https://github.com/dstolz/epsych2/blob/master/documentation/overviews/Runtime_Performance.md); for the backend side of the contract, [[hw.Interface|hw.Interface-Class-Reference]].

## Class diagram

Everything below is in the `hw` package; the diagram drops the prefix. `-` marks a private member, `$` a static one.

```mermaid
classDiagram
    direction LR

    class ReadPlan {
        +Parameters
        +Names
        -rawNames_
        -localIdx_
        -groups_
        +ReadPlan(P)
        +read()
        +readStruct()
        +matches(P)
        -isSignatureError_(ME)$
    }

    class Parameter {
        +Name
        +Value
        +Access
        +Type
        +Parent
    }

    class Interface {
        <<abstract>>
        +ioReady()
        +get_parameter(name)
    }

    ReadPlan "1" o-- "0..*" Parameter : reads, in order
    ReadPlan ..> Interface : one get_parameter(array) per group
    Parameter --> Interface : Parent

    note for ReadPlan "Handle class. Groups are built once, in the constructor"
```

## What it is for

`P(k).Value` is a property get, a connection check, an arguments block and a result reorder wrapped around each device call; on an RZ6 that measured about 120 µs for a 44 µs COM read. A plan groups the parameters by owning interface once, at construction, and each `read()` hands every group to its backend's `get_parameter` in a single call.

The contract is **equivalence**: `values{k}` is exactly what `P(k).Value` would have returned — same value, same class (numeric results are cast to `double`, as `get.Value` does) — so a caller can switch between the two without its results changing. Only the cost changes.

A plan is built for a list read **repeatedly**. Building one costs more than one pass of `P(k).Value`, so a one-off read gains nothing.

## Properties

| Property | Attributes | Role |
|---|---|---|
| `Parameters` | `(1,:)`, `SetAccess = private` | The `hw.Parameter` array, in the order `read()` returns values |
| `Names` | `(1,:) cell`, `SetAccess = private` | `matlab.lang.makeValidName` of each `Name`, computed once, because a struct of the values wants them as field names |

## Methods

| Method | Returns | Notes |
|---|---|---|
| `hw.ReadPlan(P)` | plan | Sorts `P` into a local list and per-interface groups. An empty `P` gives an empty plan |
| `read()` | `1xN` cell | `values{k}` is what `Parameters(k).Value` returns |
| `readStruct()` | struct keyed by `Names` | Two parameters whose names make the same field keep the first one's position and the last one's value — what assigning them in order always did |
| `matches(P)` | logical | True when `P` is the array this plan was built for: the same handles, in the same order, under the same names. Callers cache a plan and rebuild it when this is false |

## Defaults that are decisions

**What stays on `P(k).Value`.** These are served one parameter at a time because that is where they are served correctly:

| Parameter | Why it is not batched |
|---|---|
| Write-only (`Access = 'Write'`) | `get.Value` answers `NaN` and says why; a backend read would not |
| `Type = 'StimType'` | A host-side stimulus object, not a device value |
| Owned by `hw.Software`, or by a parent that is not an `hw.Interface` | There is no device behind it |
| A group of one | Nothing to batch |
| A group whose backend is not `ioReady()` | A disconnected backend's `get_parameter` does not always return the stored value; `get.Value` does |
| A group holding two parameters of the same `Name` | A backend that restores the caller's order by name cannot tell them apart |

**A backend that cannot take an array is demoted once, for good.** `hw.VlcRecorder.get_parameter` takes one name and no options. The first read finds that out — either a signature error (`isSignatureError_`: too many inputs, a validator failure, an unrecognized option) or an answer that is not one cell per parameter — logs it at debug level, and reads that group per parameter from then on, rather than paying a failing call every time.

**Any other error is not swallowed.** A batched read that throws for a real reason falls through to the per-parameter read of that group, so whatever `P(k).Value` throws is what the caller sees, exactly as before the plan existed.

**Groups are matched by class first.** `==` between two different handle classes errors, and a rig mixes backends, so the constructor compares `class()` before comparing handles.

## Who uses it

| Caller | What it reads |
|---|---|
| `epsych.Runtime.trialRecord` / `all_parameters(valueOnly=true)` | The trial-end sweep, through a cached plan (`Runtime.ReadPlanCache_`) reused while the same list is asked for |
| `gui.components.Parameter_Monitor` | Its readable parameters on every poll, rebuilt when the shown list changes |

`gui.components.OnlinePlot` batches its own polling the same way but keeps its own read plan.

A backend opts in by accepting an `hw.Parameter` **array** in `get_parameter` (with `includeInvisible=true`) and returning a cell in the order asked — see the backend checklist in [hw_Interface_Tutorial.md](https://github.com/dstolz/epsych2/blob/master/documentation/hw/hw_Interface_Tutorial.md).

## Usage

```matlab
plan = hw.ReadPlan(RUNTIME.all_parameters(Access='Read'));
v = plan.read();              % every trial: one call per interface
S = plan.readStruct();        % same values, keyed by valid name

if ~plan.matches(P)           % the list changed: rebuild
    plan = hw.ReadPlan(P);
end
```

Standing proof: `tmp/smoke_test_readplan.m`.

## See also

- [[Class-Reference]] — every other class in the toolbox
- [[hw.Interface|hw.Interface-Class-Reference]] — `get_parameter`, `ioReady`
- [[hw.Parameter|hw.Parameter-Class-Reference]] — `get.Value`, the per-parameter path a plan must match
- [[epsych.Runtime|epsych.Runtime-Class-Reference]] — the trial-end sweep
- [[Runtime-and-Events]], [[Trial-Lifecycle]] — where the sweep sits in the trial boundary
- Repo docs: [Runtime_Performance.md](https://github.com/dstolz/epsych2/blob/master/documentation/overviews/Runtime_Performance.md), [epsych_Runtime.md](https://github.com/dstolz/epsych2/blob/master/documentation/epsych/epsych_Runtime.md)
