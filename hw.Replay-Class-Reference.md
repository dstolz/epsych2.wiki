# <img src="images/icons/hardware.svg" width="26" height="26" alt=""> `hw.Replay` Class Reference

The read-only backend that answers every parameter read from a saved session record, so a finished session can be reopened in the paradigm's own behavior GUI: [obj/+hw/@Replay/Replay.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bhw/%40Replay/Replay.m).

This page is the class card. For the review feature it exists for, read [[Runtime-and-Events]] and the repo doc [epsych_ReviewSession.md](https://github.com/dstolz/epsych2/blob/master/documentation/epsych/epsych_ReviewSession.md).

## Class diagram

Everything below is in the `hw` package; the diagram drops the prefix, and `epsych.*` classes are named in the relationship labels.

```mermaid
classDiagram
    direction LR

    class Interface {
        <<abstract>>
        +connect()*
        +get_parameter(name)*
        +set_parameter(name, value)*
        +trigger(name)*
    }

    class Replay {
        +HW
        +Module
        +IsConnected
        +Records
        +Position
        +Type
        +mode
        -DefaultValues_
        +connect()
        +disconnect()
        +trigger(name)
        +set_parameter(name, value)
        +get_parameter(name, options)
        +isSimulated()
        +selfTest(Invasive)
        +fromProtocolStruct(protocolStruct, records)$
        +getCreationSpec()$
        +set_module(M)
        +setDefaultValue_(validName, value)
        -recordedValue_(p)
    }

    class Module {
        +Parameters
    }

    Interface <|-- Replay
    Replay "1" o-- "1" Module : one per serialized interface
    Replay ..> Module : rebuilt by fromProtocolStruct

    note for Replay "Built from an epsych.SessionSnapshot by epsych.ReviewSession. Deliberately ABSENT from the four backend registry sites, so it can never be added to a protocol in ProtocolDesigner."
```

## The three decisions that make a review work

### `IsConnected` is `true` on purpose

`hw.Parameter.get.Value` short-circuits to the locally cached value for an `hw.Software` parent **or a disconnected one** (it asks the backend's `ioReady`, which `hw.Replay` inherits as `IsConnected`). Either would return the protocol's *design-time* value rather than the value on the trial being reviewed. Reporting connected is what routes the read into `get_parameter`, which is the only place the record can be consulted.

"Connected" is not "a device": `isSimulated()` returns `true`, so a caller that needs to know whether real I/O is behind the interface — `hw.benchmarkIO` — gets the honest answer without the read routing changing.

### Nothing is ever written

`set_parameter` and `trigger` are no-ops. `set.Value` has already stored the value locally by the time `set_parameter` is called, and throwing from inside a property setter is not something a caller can handle — so the write is logged at trace level and ignored, and the next read comes back off the record regardless. A control that somehow escapes being disabled cannot alter what is being reviewed.

### The design-time fallback is cached, not read back

`DefaultValues_` is a private `validName → value` struct filled in at build time by `fromProtocolStruct`. It **cannot** be read off the parameter: `hw.Parameter.get.Value` calls `get_parameter`, so touching `p.Value` from in here would recurse — the same trap `hw.Software.get_parameter` documents.

## Properties

| Property | Type | Role |
|---|---|---|
| `Records` | `struct` array | The saved per-trial `DATA` array. Fields are `hw.Parameter.validName`s, which is exactly what `ep_TimerFcn_RunTime` records |
| `Position` | non-negative integer, default `0` | The trial being reported. **`0` means "before the first trial"**, and any value outside `1:numel(Records)` falls back to the design-time value |
| `IsConnected` | `logical = true` | See above |
| `Module` | one `hw.Module` | Rebuilt from the snapshot, one `hw.Replay` per serialized interface |
| `Type` | `'Replay'`, Constant | Never written into an `.eprot` |
| `HW` | unset | Declared because `hw.Parameter`'s constructor reads `Parent.HW`, as on every backend |
| `mode` | `hw.DeviceState` | `SetObservable`, `AbortSet`. A review sets `Standby → Idle` after `build` returns, which is what greys out `gui.components.Parameter_Control` |

## Methods

| Method | Behavior |
|---|---|
| `Replay(records)` | Creates the single module and stores the records. The parameter tree is installed separately, by `fromProtocolStruct` |
| `get_parameter(name, options)` | The recorded value(s) for the positioned trial. Returns the value itself for one parameter and a **cell array** for several, since recorded values need not share a type — which is also the shape [[hw.ReadPlan|hw.ReadPlan-Class-Reference]] needs to batch a review's reads |
| `set_parameter(...)`, `trigger(...)` | No-ops; `trigger` returns `now` to keep `lastUpdated` meaningful |
| `connect()` / `disconnect()` | Set the flag. `disconnect` exists so teardown paths written against a real backend need no special case |
| `isSimulated()` | `true`: reads come from a saved record, and nothing behind the interface is a device |
| `selfTest(Invasive=false)` | Reports the record inventory: `warn` with no trials loaded, otherwise `pass` with trial count, parameter count, and current position |
| `set_module(M)`, `setDefaultValue_(validName, value)` | `Hidden`. How `fromProtocolStruct` installs the tree and its fallbacks |
| `getCreationSpec()` | Exists only to satisfy the abstract contract |

### Read resolution order

`recordedValue_` tries three things in order:

1. `Records(Position).(validName)` — when `Position` is in range **and** the field exists
2. `DefaultValues_.(validName)` — the design-time value from the snapshot
3. `[]`

Step 2 is not a rare path: write-only, invisible, and trigger parameters never reach `DATA`, so a review resolves them from the protocol every time.

### `fromProtocolStruct(protocolStruct, records)` — static

Rebuilds a whole protocol's parameter tree as replay backends, one `hw.Replay` per serialized interface, so a parameter keeps the module it belonged to and a paradigm reaching for a specific interface still finds one.

**Names are restored verbatim** — including `~`/`!` trigger prefixes and `~BoxID` box suffixes — because `gui.BehaviorGUI.resolveParameter_` matches on `validName`, and a renamed parameter would silently drop the control the paradigm asked for.

It never throws on a bad interface entry; a snapshot naming no interfaces logs at level 1 and returns an empty array, which is the degraded review a file with no snapshot gets.

## Defaults that are decisions

- **`Position` starts at `0`, not `1`.** An unpositioned review must show design-time values, not trial 1's — the distinction is what makes `seek(NumTrials)` before the GUI opens meaningful.
- **`Records` defaults to an empty `1x0` struct.** A `hw.Replay` with no data still builds, still resolves controls, and still says so through `selfTest`.
- **`getCreationSpec` exists but the class is not registered.** It is built from a session snapshot and never saved into an `.eprot`; leaving it out of `getAvailableInterfaceSpecs`, `getInterfaceEditState`, `Protocol.toStruct`, and `Protocol.createInterfaceFromStruct_` is what keeps it out of the Protocol Designer's **Add Interface** list.

## Usage

Normally built by `epsych.ReviewSession`, not by hand:

```matlab
epsych.ReviewSession('C:\data\SUBJ01\SUBJ01_250814.mat');
```

Directly, from a snapshot:

```matlab
S = load(sessionFile);
ifaces = hw.Replay.fromProtocolStruct(S.info.Protocol, S.data_0001);

[ifaces.Position] = deal(17);        % every read now reports trial 17
P = ifaces(1).find_parameter('StimLevel');
disp(P.Value)                        % the level presented on trial 17
```

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[hw.Interface Class Reference|hw.Interface-Class-Reference]] — the contract this implements read-only
- [[hw.Software Class Reference|hw.Software-Class-Reference]] — the other deviceless backend, and the recursion note this one inherits
- [[hw.Parameter Class Reference|hw.Parameter-Class-Reference]] — `validName`, and why reads route the way they do
- [[Runtime-and-Events]], [[Data-and-Save-Functions]]
- Repo doc: [epsych_ReviewSession.md](https://github.com/dstolz/epsych2/blob/master/documentation/epsych/epsych_ReviewSession.md)
