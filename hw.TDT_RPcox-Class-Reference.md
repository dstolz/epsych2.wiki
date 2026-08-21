# <img src="images/icons/hardware.svg" width="26" height="26" alt=""> `hw.TDT_RPcox` Class Reference

The backend for RPvds-based TDT devices — RP2, RX6, RZ6 and the rest — driven through the `TDTRP` ActiveX wrapper: [obj/+hw/@TDT_RPcox/TDT_RPcox.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bhw/%40TDT_RPcox/TDT_RPcox.m).

This page is the class card. For the layer, read [[Hardware-Abstraction-Layer]]; for the RPvds side of a rig, [[Stimuli-and-Calibration]].

## Class diagram

Everything below is in the `hw` package; the diagram drops the prefix.

```mermaid
classDiagram
    direction LR

    class Interface {
        <<abstract>>
        +connect()*
        +get_parameter(name)*
        +set_parameter(name, value)*
        +trigger(name)*
        +stimulusPayload(stim, Fs)$
    }

    class TDT_RPcox {
        +ExperimentInfo
        +IsConnected
        +HW
        +Server
        +ConnectionType
        +Module
        +mode
        +Type
        -ModeState_
        +connect()
        +disconnect()
        +trigger(name)
        +set_parameter(name, value)
        +get_parameter(name, options)
        +selfTest(Invasive)
        +canReadHardwareParameters(module)
        +readHardwareParameters(module, Mode)
        +setModules(modules)
        +getCreationSpec()$
        #setup_interface(files, types, aliases, options)
        #populateModuleParametersFromTags(module, tags)
        #close_interface()
        -writeStimulus_(p, stim, tagName, hwHandle)
        -applyModeState_(mode)
        -queryModeState_()
    }

    class TDTRP {
        +RP
        +PARTAG
        +read(tag)
        +write(tag, value)
        +run()
        +halt()
    }

    class Module {
        +Label
        +Index
        +Fs
        +Info
    }

    Interface <|-- TDT_RPcox
    TDT_RPcox "1" o-- "1..*" Module : one per circuit
    TDT_RPcox "1" o-- "1..*" TDTRP : one per circuit, indexed by Module.Index

    note for TDT_RPcox "One module per RPvds circuit, and Module.Index selects the TDTRP handle. Module.Info carries RPvdsFile/Number/FsOverride/ConnectionType, which is what lets a deserialized protocol reconnect with no constructor arguments."
```

## Construction and reconnection

```matlab
I = hw.TDT_RPcox(RPvdsFile, moduleType, moduleAlias, ...
                 Interface='GB', Number=1, Fs=0, Connect=true);
```

`RPvdsFile` and `moduleType` are cellstr lists of the same length, one entry per device. `moduleAlias` may be empty (falls back to `moduleType`), scalar (repeated), or one per module — and `Number` and `Fs` follow the same scalar-expansion rule. A count mismatch is a specific error (`ModuleCountMismatch`, `ModuleAliasCountMismatch`, `ModuleNumberCountMismatch`, `ModuleFsCountMismatch`) rather than a silent truncation.

`Connect=false` builds the object without touching hardware, which is what an offline serialization round trip needs.

**`connect()` takes no arguments and works from `Module.Info`.** Each module's `Info.RPvdsFile`, `Info.Number`, and `Info.FsOverride` are what `TDTRP` is called with, and `Info.ConnectionType` is where the transport is recovered from. That is the whole reason a protocol reloaded from an `.eprot` can reconnect: the constructor arguments are gone, but the modules carry them.

`connect()` also tears down any stale `HW` first. It only reaches that point when `IsConnected` is false, so existing entries are dead links, and deleting them **now** ensures a displaced `TDTRP`'s destructor — which calls `Halt` on the shared device — runs before the new circuit starts rather than after.

## Properties

| Property | Type | Role |
|---|---|---|
| `Type` | `"TDT_RPcox"`, Constant | The `.eprot` serialization key |
| `IsConnected` | Dependent | See below |
| `HW` | `TDTRP` array | One per module, indexed by `Module.Index` |
| `ConnectionType` | `char`, protected set | `'GB'` (default) or `'USB'`. Normalized and validated on assignment and at connect |
| `Module` | `hw.Module` array | One per circuit |
| `Server` | `char`, protected set | Reserved |
| `ExperimentInfo` | | Backend metadata slot |
| `mode` | `hw.DeviceState` | `get`/`set` pair over a private `ModeState_` cache |

### `IsConnected` — connected is not running

```matlab
tf = bitget(status,1) == 1 && bitget(status,2) == 1;   % device link live AND circuit loaded
```

Bit 3 (**running**) is deliberately excluded. A halted device — after a Stop — is still connected, and `TDTRP.status()` throws when not running. Conflating the two would force a delete-and-recreate of the backend on every rerun, which TDT RPcoX/zBus cannot survive (see `epsych.Runtime.delete`).

### `mode` mapping

`applyModeState_` runs the circuit for anything above `Idle` and halts it otherwise. `queryModeState_` reads `RP.GetStatus` back:

| `GetStatus` | `hw.DeviceState` |
|---|---|
| 0 | `Error` |
| 1 | `Idle` |
| 3, 5 | `Standby` |
| 7 | `Record` |
| other | the cached state, unchanged |

Offline, both work off `ModeState_`, so a protocol being edited still has a coherent mode.

## Parameter I/O

Every parameter resolves to an RPvds **tag name** through `hw.Interface.getHardwareParameterName` — the name in `UserData.HardwareName`, which is what lets an operator rename the display name freely — and to a device through `obj.HW(p.Module.Index)`.

| Method | Behavior |
|---|---|
| `set_parameter(name, value)` | Writes each tag. An **empty value is a success, not a write** — a `'StimType'` legitimately sits empty until a stimulus is chosen, and the element-count assertion would otherwise fail mid-dispatch. A scalar value is expanded across a parameter vector |
| `get_parameter(name, options)` | Reads each tag and returns values in the **requested** order. Scalar result is unwrapped from its cell |
| `trigger(name)` | Writes 1, pauses 1 ms, writes 0 |

All three return the locally stored values when offline, so design-time behavior is coherent with no rack attached.

Writes log through `p.formatValue(v)` rather than reading `p.ValueStr` back: the read-back would be a hardware round trip per parameter per trial, and a write-only tag has nothing to return.

### Stimuli

`writeStimulus_` handles a `'StimType'` parameter. An RPvds buffer holds samples, not objects, so the stimulus is reduced by `hw.Interface.stimulusPayload(stim, p.Module.Fs)` — regenerated at *this device's* rate, which `connect()` read from the hardware. Three cases are reported rather than guessed at:

- **Several stimuli on one tag** — the concatenation order is something the circuit never declares, so the first is written and the substitution is logged at level 0.
- **An empty signal** — logged at level 1, nothing written, success returned.
- **A signal longer than the tag** — `TDTRP.write` refuses it, so an overrun is reported instead of silently truncated.

## Discovery

| Method | Behavior |
|---|---|
| `canReadHardwareParameters(module)` | True when connected, **or** when the module has a configured `RPvdsFile` — the circuit file can be parsed offline |
| `readHardwareParameters(module, Mode)` | Enumerates tags; `'merge'` (default) preserves authored parameters, `'replace'` rebuilds |
| `populateModuleParametersFromTags(module, tags)` | Protected. Builds `hw.Parameter` objects from RPvds tag metadata |

`connect()` populates a module's parameters from `PARTAG` only when it has **none**, then calls `ensureUniqueParameterNames()`. An authored table survives a reconnect untouched.

`setModules(modules)` throws `hw:TDT_RPcox:ConnectedModuleEdit` while connected — module identity addresses hardware.

## `selfTest`

Non-invasive, and it checks the two things that actually cause a failed connect, both visible from disk:

| Check | `fail` when |
|---|---|
| **TDT driver** | `TDTRP` is not on the path. Remedy: run `epsych_startup`, install TDT ActiveX |
| **RPvds circuits** | A module has no `RPvdsFile`, or the file does not exist. Detail lists which |

`Invasive=true` adds a **Circuit load** check that actually loads the circuits, reports each module's `Fs` and parameter count, and restores the connection state it found.

## Defaults that are decisions

- **`ConnectionType` defaults to `'GB'`**, the Gigabit optical interface most racks use; `'USB'` is the single-device case.
- **`Fs = 0` means "no override"** — the device's own rate is read back at connect and written to `Module.Fs`.
- **`Connect` defaults to `true`.** Constructing this interface in a script is normally an attempt to use it; a protocol being deserialized passes `Connect=false` explicitly.
- **An offline `set_parameter` returns `true`.** Failing would abort trial dispatch on a rig deliberately being run without its rack (`RunOffline`); returning success makes dispatch inert instead of broken.

## Usage

```matlab
I = hw.TDT_RPcox({'C:\rig\behavior.rcx'}, {'RZ6'}, {'Behavior'}, Interface='GB');

I.set_parameter('RewardDur', 50);
I.trigger('!TrigTrial');
level = I.get_parameter('SoundLevel');

I.mode = hw.DeviceState.Record;      % runs the circuit
```

Two circuits on one interface:

```matlab
I = hw.TDT_RPcox( ...
    {'C:\rig\stim.rcx', 'C:\rig\behavior.rcx'}, ...
    {'RZ6', 'RP2'}, {'Stim', 'Behavior'}, ...
    Interface = 'GB', Number = [1 1]);

P = I.find_parameter('Behavior.RewardDur');   % qualified name disambiguates
```

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[hw.Interface Class Reference|hw.Interface-Class-Reference]] — the contract, and `stimulusPayload`
- [[hw.Module Class Reference|hw.Module-Class-Reference]] — `Index` and `Info`, which this backend leans on
- [[hw.TDT_Synapse Class Reference|hw.TDT_Synapse-Class-Reference]] — the other TDT backend
- [[Hardware-Abstraction-Layer]], [[Stimuli-and-Calibration]], [[RunExpt-SelfTest]]
- Repo docs: [hw_Interface.md](https://github.com/dstolz/epsych2/blob/master/documentation/hw/hw_Interface.md), [hw_Interface_Tutorial.md](https://github.com/dstolz/epsych2/blob/master/documentation/hw/hw_Interface_Tutorial.md)
