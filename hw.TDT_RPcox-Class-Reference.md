# <img src="images/icons/hardware.svg" width="26" height="26" alt=""> `hw.TDT_RPcox` Class Reference

The backend for RPvds-based TDT devices — RP2, RX6, RZ6 and the rest — driven through the `TDTRP` ActiveX wrapper: [obj/+hw/@TDT_RPcox/TDT_RPcox.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bhw/%40TDT_RPcox/TDT_RPcox.m).

This page is the class card. For the layer, read [[Hardware-Abstraction-Layer]]; for the RPvds side of a rig, [[Stimuli-and-Calibration]]; for what a boundary costs on this backend, [[Runtime-and-Events]] and the repo's [Runtime_Performance.md](https://github.com/dstolz/epsych2/blob/master/documentation/overviews/Runtime_Performance.md).

## Table of contents

- [Class diagram](#class-diagram)
- [Construction and reconnection](#construction-and-reconnection)
- [Properties](#properties)
- [Connection, caches and `dropLink_`](#connection-caches-and-droplink_)
- [`resetSession` — the circuit reload](#resetsession--the-circuit-reload)
- [Parameter I/O](#parameter-io)
- [Discovery and capacity](#discovery-and-capacity)
- [`transferContext`](#transfercontext)
- [`selfTest`](#selftest)
- [Defaults that are decisions](#defaults-that-are-decisions)
- [Usage](#usage)
- [See also](#see-also)

## Class diagram

Everything below is in the `hw` package; the diagram drops the prefix. `TDTRP` is the toolbox's top-level ActiveX wrapper in `TDTfun/`.

```mermaid
classDiagram
    direction LR

    class Interface {
        <<abstract>>
        +SkipUnchangedStimulus
        +SkipUnchangedWrites
        +InDispatch
        +holdPulse(seconds)$
        #resetParametersToDesign_()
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
        +connect()
        +disconnect()
        +resetSession(runtime)
        +ioReady()
        +holdsValue(p, deviceValue, value)
        +trigger(name)
        +set_parameter(name, value)
        +get_parameter(name, options)
        +parameterCapacity(P)
        +transferContext()
        +selfTest(Invasive)
        +canReadHardwareParameters(module)
        +readHardwareParameters(module, Mode)
        +setModules(modules)
        +getCreationSpec()$
        #setup_interface(files, types, aliases, options)
        #populateModuleParametersFromTags(module, tags)
        #close_interface()
        -dropLink_()
        -writeStimulus_(p, stim, tagName, hwHandle)
        -applyModeState_(mode)
        -queryModeState_()
    }

    class TDTRP {
        +RP
        +PARTAG
        +read(tag)
        +write(tag, value)
        +reload(circuitPath)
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

    note for TDT_RPcox "One module per RPvds circuit; Module.Index selects the TDTRP handle. Module.Info carries RPvdsFile/Number/FsOverride/ConnectionType, which is what lets a deserialized protocol reconnect with no constructor arguments."
```

## Construction and reconnection

```matlab
I = hw.TDT_RPcox(RPvdsFile, moduleType, moduleAlias, ...
                 Interface='GB', Number=1, Fs=0, Connect=true);
```

`RPvdsFile` and `moduleType` are cellstr lists of the same length, one entry per device. `moduleAlias` may be empty (falls back to `moduleType`), scalar (repeated), or one per module — and `Number` and `Fs` follow the same scalar-expansion rule. A count mismatch is a specific error (`ModuleCountMismatch`, `ModuleAliasCountMismatch`, `ModuleNumberCountMismatch`, `ModuleFsCountMismatch`) rather than a silent truncation; an `Interface` other than `USB`/`GB` is `InvalidInterface`.

`setup_interface` builds each module as `hw.Module(obj, moduleType{i}, moduleAlias{i}, i)` — so the **device type is the module's `Label` and the alias its `Name`**, which is what `transferContext` reports offline. `Connect=false` builds the object without touching hardware, which is what an offline serialization round trip needs.

**`connect()` takes no arguments and works from `Module.Info`.** Each module's `Info.RPvdsFile`, `Info.Number`, and `Info.FsOverride` are what `TDTRP` is called with, and `Info.ConnectionType` is where the transport is recovered from. That is the whole reason a protocol reloaded from an `.eprot` can reconnect: the constructor arguments are gone, but the modules carry them. A module with no `RPvdsFile` is `hw:TDT_RPcox:MissingRPvdsFile`; an interface with no modules at all is `OfflineConfigurationMissing`.

`connect()` also tears down any stale `HW` first. It only reaches that point when `IsConnected` is false, so existing entries are dead links, and deleting them **now** ensures a displaced `TDTRP`'s destructor — which calls `Halt` on the shared device — runs before the new circuit starts rather than after. Parameters are populated from `PARTAG` only for a module that has **none**, so an authored table survives a reconnect untouched.

## Properties

| Property | Type | Role |
|---|---|---|
| `Type` | `"TDT_RPcox"`, Constant | The `.eprot` serialization key |
| `IsConnected` | Dependent | Live `GetStatus` per module — see below |
| `HW` | `TDTRP` array, protected set | One per module, indexed by `Module.Index` |
| `ConnectionType` | `char = 'GB'`, protected set | `'GB'` or `'USB'`. Normalized and validated on assignment and at connect |
| `Module` | `hw.Module` array, protected set | One per circuit |
| `Server` | `char`, protected set | Reserved |
| `ExperimentInfo` | | Backend metadata slot |
| `mode` | `hw.DeviceState`, `SetObservable`, `AbortSet` | `get`/`set` pair over a private `ModeState_` cache |
| `PULSE_HOLD` | `0.001` s, Constant Hidden | How long a trigger is held high (`hw.Interface.holdPulse`) |
| `PROBE_INTERVAL` | `0.25` s, Constant Hidden | How long `ioReady` may answer from its last connection probe |
| `MODE_INTERVAL` | `0.1` s, Constant Hidden | How long a `mode` read may answer from the last query |

Inherited and honoured here: `SkipUnchangedStimulus` (default on), `SkipUnchangedWrites` (default off), `InDispatch`, `DeviceEpoch` — see [[hw.Interface|hw.Interface-Class-Reference]].

## Connection, caches and `dropLink_`

### `IsConnected` — connected is not running

```matlab
tf = bitget(status,1) == 1 && bitget(status,2) == 1;   % device link live AND circuit loaded
```

Bit 3 (**running**) is deliberately excluded. A halted device — after a Stop — is still connected, and `TDTRP.status()` throws when not running. Conflating the two would force a delete-and-recreate of the backend on every rerun, which TDT RPcoX/zBus cannot survive (see `epsych.Runtime.delete`). `IsConnected` stays **live** — a `GetStatus` COM call per module every time it is read.

### `ioReady` — the hot path's connection check

Every `get_parameter`, `set_parameter` and `trigger` used to ask `IsConnected` first, and on a rig that probe was most of the session's COM traffic (a raw RPcoX call is 20-40 µs; `P.Value` was 362 µs, mostly probes). `ioReady` answers from the last probe for `PROBE_INTERVAL` (0.25 s). An `HW` with no handles is never a cached "connected". A probe that says disconnected also forgets which waveforms were uploaded and bumps `DeviceEpoch`, because a device that stopped answering may come back power-cycled with its buffers empty.

### The `mode` cache

The session reads `mode` on every 10 ms tick. `queryModeState_` answers from `ModeState_` for `MODE_INTERVAL` (0.1 s), then reads `RP.GetStatus`:

| `GetStatus` | `hw.DeviceState` |
|---|---|
| 0 | `Error` |
| 1 | `Idle` |
| 3, 5 | `Standby` |
| 7 | `Record` |
| other | the cached state, unchanged |

`applyModeState_` runs the circuit for anything above `Idle` and halts it otherwise. Offline, both work off `ModeState_`, so a protocol being edited still has a coherent mode.

### `dropLink_` — one invalidation for everything

`dropLink_` clears the probe cache, the mode cache, the record of uploaded waveforms, and bumps `DeviceEpoch` (`invalidateDeviceValues`), so the next call asks the device and no earlier read-back can excuse a skipped write. It is called on everything after which the device may not hold what it held: `connect`, `disconnect`, `close_interface`, `setModules`, a circuit reload, a mode write, a write the device refused, a tag that read back empty, and any COM error during a read. A stale "connected" can therefore outlive a dead link by at most one call.

## `resetSession` — the circuit reload

Interfaces are borrowed from the protocol and stay connected across Stop→Run, and `Halt`/`Run` leave DSP memory intact — so a counter tag carried its count into the same subject's next run, while a new subject's fresh `TDTRP` constructor started at zero ([issue #19](https://github.com/dstolz/epsych2/issues/19), `PelletTotal`). `resetSession` is called on every interface at the start of **every** Run/Preview, before `prepareRecording` and the mode write, and here it:

1. calls `TDTRP.reload(rpvdsFile)` on each module — `Halt` → `ClearCOF` → `LoadCOF`/`LoadCOFsf` (re-applying the construction-time Fs override) → `Run` → re-read the tag map, each return value checked and a failure thrown (`TDTRP:ClearCOFFailed`, `LoadCOFFailed`, `RunFailed`);
2. re-reads `Module.Fs` from the device;
3. calls the inherited `resetParametersToDesign_`, which returns to `Values{1}` only the writable parameters `dispatchNextTrial` will **not** write on trial 1 — the circuit's own defaults are now in every tag, and anything visible with `UpdateEveryTrial`/`SetOnce` is about to be written anyway, so a stimulus or coefficient buffer is not uploaded twice.

The reload happens on every run, the first after `connect` included, so nobody has to reason about whether the circuit has run since it was loaded. It runs before the PsychTimer exists, so nothing can read the device while the circuit is out. Do not put once-per-run work in `set.mode` instead: `mode` is `AbortSet` against the live getter, and a freshly loaded circuit already reports `Record`, so that write is skipped.

## Parameter I/O

Every parameter resolves to an RPvds **tag name** through `hw.Interface.getHardwareParameterName` — the name in `UserData.HardwareName`, which is what lets an operator rename the display name freely — and to a device through `obj.HW(p.Module.Index)`.

| Method | Behavior |
|---|---|
| `set_parameter(name, value)` | Writes each tag. An **empty value is a success, not a write** — a `'StimType'` legitimately sits empty until a stimulus is chosen, and the element-count assertion would otherwise fail mid-dispatch. A scalar value is expanded across a parameter vector. A direct write also forgets that tag's uploaded waveform and, with `SkipUnchangedWrites` on, the parameter's read-back (`forgetDeviceValue`) |
| `get_parameter(name, options)` | Reads each tag and returns values in the **requested** order; a scalar result is unwrapped from its cell. With `SkipUnchangedWrites` on, each non-empty read is recorded as evidence (`p.noteDeviceRead(value, DeviceEpoch)`); an empty read drops the link cache; a COM error drops it and rethrows |
| `trigger(name)` | Writes 1, holds `PULSE_HOLD` with `hw.Interface.holdPulse` (a busy wait — `pause` would render every pending graphics update inside the pulse), writes 0. A failed rising edge throws `hw:TDT_RPcox:TriggerFailed`; a failed reset to 0 is logged at level 0, since the event did happen |
| `holdsValue(p, deviceValue, value)` | The `SkipUnchangedWrites` equality test: true when the two agree **in single precision**, since `TDTRP` reads and writes scalars as F32. Triggers and arrays are always written |

All three I/O methods return the locally stored values (or `true`) when `ioReady` is false, so design-time behavior is coherent with no rack attached.

Writes log through `p.formatValue(v)` rather than reading `p.ValueStr` back — the read-back would be a hardware round trip per parameter per trial, and a write-only tag has nothing to return — and log nothing while `InDispatch` is set, because the dispatcher writes one summary record for the trial.

### Stimuli

`writeStimulus_` handles a `'StimType'` parameter. An RPvds buffer holds samples, not objects, so the stimulus is reduced by `hw.Interface.stimulusPayload(stim, p.Module.Fs)` — regenerated at *this device's* rate, which `connect()` read from the hardware. The stimulus is regenerated on every call; the **transfer** is left out when `SkipUnchangedStimulus` is on and the tag (keyed `<Module.Index>|<tag>`, since two modules may share a tag name) was last sent the same samples in single precision — what goes on the wire with `WriteTagVEX(..., 'F32', ...)`. That saves about 278 ms per second of stimulus on an RZ6. Three cases are reported rather than guessed at:

- **Several stimuli on one tag** — the concatenation order is something the circuit never declares, so the first is written and the substitution is logged at level 0.
- **An empty signal** — logged at level 1, nothing written, success returned.
- **A signal longer than the tag** — `TDTRP.write` refuses it, so an overrun is reported instead of silently truncated; the upload record for that tag is forgotten, since what the buffer holds is now unknown.

## Discovery and capacity

| Method | Behavior |
|---|---|
| `canReadHardwareParameters(module)` | True when connected, **or** when the module has a configured `RPvdsFile` — the circuit file can be parsed offline |
| `readHardwareParameters(module, Mode)` | Connected: tags from the live `PARTAG` scan. Offline: the circuit file is read through the RPco.X COM server (`ReadCOF`) with no hardware — the path the Protocol Designer exercises. `'merge'` (default) preserves authored parameters, `'replace'` rebuilds |
| `populateModuleParametersFromTags(module, tags)` | Protected. Builds `hw.Parameter` objects from RPvds tag metadata; returns `[nAdded, nSkipped]` |
| `parameterCapacity(P)` | The tag's size from the `PARTAG` map `TDTRP.setup` reads at every circuit load — a property read, no COM call. `NaN` while no circuit is loaded or the tag is not in it. Used by `hw.benchmarkIO` |
| `setModules(modules)` | Throws `hw:TDT_RPcox:ConnectedModuleEdit` while connected — module identity addresses hardware. Offline, adopts the first module's `Info.ConnectionType` |

## `transferContext`

One `hw.Interface.transferContextRecord` per module, for `hw.benchmarkIO`: device type, link (`GB`/`USB`), device number, sample rate, the RPcoX calls `TDTRP.write`/`read` make (`SetTagVal` for a scalar, `WriteTagVEX(tag, 0, 'F32', row)` for an array, `ReadTagVEX(..., 'F32', 'F32', 1)` for a whole-tag read), the `F32` sample format, and the processor's **cycle usage** — TDT quotes transfer rates at a stated cycle usage, so a buffer time means little without it. Cycle usage is a live `GetCycUse` when connected, falls back to the value read at the last circuit load if that call fails (`CycleUsageSource` says which), and is `NaN` offline, where the module's configuration is still reported. A module whose record cannot be built still gets one naming it, with the reason in `Notes`. Never throws. The call strings describe `TDTRP.write`/`read` as they stand, so the two must change together.

## `selfTest`

Non-invasive, and it checks the two things that actually cause a failed connect, both visible from disk:

| Check | `fail` when |
|---|---|
| **TDT driver** | `TDTRP` is not on the path. Remedy: run `epsych_startup`, install TDT ActiveX |
| **RPvds circuits** | No modules are configured, or a module has no `RPvdsFile`, or the file does not exist. Detail lists which |

`Invasive=true` adds a **Circuit load** check that actually loads the circuits, reports each module's `Fs` and parameter count, and restores the connection state it found.

## Defaults that are decisions

- **`ConnectionType` defaults to `'GB'`**, the Gigabit optical interface most racks use; `'USB'` is the single-device case.
- **`Fs = 0` means "no override"** — the device's own rate is read back at connect and written to `Module.Fs`.
- **`Connect` defaults to `true`.** Constructing this interface in a script is normally an attempt to use it; a protocol being deserialized passes `Connect=false` explicitly.
- **An offline `set_parameter` returns `true`.** Failing would abort trial dispatch on a rig deliberately being run without its rack (`RunOffline`); returning success makes dispatch inert instead of broken.
- **The circuit reloads on every Run**, not only when something looks stale — the cost is a second or so at session start, and the alternative is reasoning about DSP memory.
- **The probe and mode caches are short (0.25 s and 0.1 s) and dropped eagerly.** They exist to take COM calls off the trial boundary, not to make the backend tolerant of a dead link.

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
- [[hw.Interface Class Reference|hw.Interface-Class-Reference]] — the contract, the hooks this backend overrides, `stimulusPayload`, `holdPulse`
- [[hw.Module Class Reference|hw.Module-Class-Reference]] — `Index` and `Info`, which this backend leans on
- [[hw.ReadPlan Class Reference|hw.ReadPlan-Class-Reference]] — batched reads over this backend's `get_parameter(array)`
- [[hw.TDT_Synapse Class Reference|hw.TDT_Synapse-Class-Reference]] — the other TDT backend; never hold both for one processor
- [[Hardware-Abstraction-Layer]], [[Stimuli-and-Calibration]], [[RunExpt-SelfTest]]
- Repo docs: [hw_Interface.md](https://github.com/dstolz/epsych2/blob/master/documentation/hw/hw_Interface.md), [hw_Interface_Tutorial.md](https://github.com/dstolz/epsych2/blob/master/documentation/hw/hw_Interface_Tutorial.md), [hw_benchmarkIO.md](https://github.com/dstolz/epsych2/blob/master/documentation/hw/hw_benchmarkIO.md), [Runtime_Performance.md](https://github.com/dstolz/epsych2/blob/master/documentation/overviews/Runtime_Performance.md)
