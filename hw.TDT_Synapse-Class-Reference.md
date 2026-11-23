# <img src="images/icons/hardware.svg" width="26" height="26" alt=""> `hw.TDT_Synapse` Class Reference

🚧 The backend for a TDT rig running Synapse, driven through the Synapse API's HTTP client: [obj/+hw/@TDT_Synapse/TDT_Synapse.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bhw/%40TDT_Synapse/TDT_Synapse.m). **Under development** — a first Preview has run on the lab's RZ6 in legacy mode, but several behaviors are still to be confirmed on a live session (see the repo doc).

This page is the class card. For the layer, read [[Hardware-Abstraction-Layer]]; for the long-form account of legacy mode, the repo's [hw_TDT_Synapse.md](https://github.com/dstolz/epsych2/blob/master/documentation/hw/hw_TDT_Synapse.md).

## Table of contents

- [Class diagram](#class-diagram)
- [What a module is](#what-a-module-is)
- [How it differs from `hw.TDT_RPcox`](#how-it-differs-from-hwtdt_rpcox)
- [Construction and connecting](#construction-and-connecting)
- [Properties](#properties)
- [Modes](#modes)
- [Parameter I/O](#parameter-io)
- [Discovery and parameter translation](#discovery-and-parameter-translation)
- [`selfTest`](#selftest)
- [Defaults that are decisions](#defaults-that-are-decisions)
- [Usage](#usage)
- [See also](#see-also)

## Class diagram

Everything below is in the `hw` package; the diagram drops the prefix. `SynapseAPI` is TDT's client class in `TDTfun/SynapseAPI/`.

```mermaid
classDiagram
    direction LR

    class Interface {
        <<abstract>>
    }

    class TDT_Synapse {
        +ExperimentInfo
        +IsConnected
        +ModeTimeout
        +HW
        +Server
        +Module
        +mode
        +Type
        +connect()
        +disconnect()
        +update_experiment_info()
        +isLegacyModule(module)
        +trigger(name)
        +set_parameter(name, value)
        +get_parameter(name, options)
        +holdsValue(p, deviceValue, value)
        +parameterCapacity(P)
        +selfTest(Invasive)
        +canReadHardwareParameters(module)
        +readHardwareParameters(module, Mode)
        +setModules(modules)
        +getCreationSpec()$
        +parameterSpecFromInfo(name, info)$
        +filterParameterNames(names)$
        #setup_interface()
        #populateModuleParametersFromGizmo(module, api)
        #createApi_()
        #releaseApi_(api)
        #close_interface()
        -resolveGizmo_(api, module)
        -bindModules_(api)
        -discoverModules_(api)
        -readOne_(p, gizmo, tag)
        -awaitMode_(target)
        -writeStimulus_(p, stim, gizmo, tag)
    }

    class SynapseAPI {
        +getMode()
        +setMode(m)
        +getGizmoNames()
        +getParameterInfo(gizmo, tag)
        +getParameterValues(gizmo, tag, n)
        +setParameterValues(gizmo, tag, v)
    }

    class Module {
        +Label
        +Name
        +Fs
        +Info
        +Parameters
    }

    Interface <|-- TDT_Synapse
    TDT_Synapse "1" o-- "0..1" SynapseAPI : HW, one client per connection
    TDT_Synapse "1" o-- "0..*" Module : one per Synapse object

    note for TDT_Synapse "Every read, write and trigger is addressed to Info.SynapseName - the module's Label or Name, whichever Synapse recognized at connect. One client serves every module; there is no per-module handle as in TDT_RPcox."
```

## What a module is

A module is **one Synapse object that answers `getParameterNames`**: a gizmo, or a processor running in **legacy mode**, where Synapse loads an RPvdsEx circuit whole and lists the processor as its own gizmo (`RZ6(1)`, category `Legacy`, **no parent**) with the circuit's tags as its parameters. The Synapse name is typed into the module's **Label** or **Name** — `resolveGizmo_` tries the Label first (RPcox keeps its device type there) and then the Name (which `hw.Module` documents as the hardware-specific field), and records the match as `Info.SynapseName`. A module matched by neither is refused at connect with `hw:TDT_Synapse:UnknownGizmo`, naming every object Synapse does have; a legacy processor is listed with its instance number (`RZ6(1)`, not `RZ6`).

`bindGizmoInfo_` also records `Info.Legacy`, `Category`, `GizmoType`, `Description` and `Processor`, and sets `Module.Fs`. Because a legacy processor *is* the processor, its sample rate is read from `getSamplingRates` under its own name rather than its parent's. A rate that cannot be found is logged at level 0 — stimuli would then play at the rate they were authored with. `isLegacyModule(module)` reads `Info.Legacy`, which is false for a module never bound to a server.

> ⚠️ A protocol must not **also** hold an `hw.TDT_RPcox` interface for the same processor. RPcox loads the circuit over RPco.x at connect, while in legacy mode Synapse owns the processor and loads the circuit itself.

## How it differs from `hw.TDT_RPcox`

| | `hw.TDT_RPcox` | `hw.TDT_Synapse` |
|---|---|---|
| Transport | ActiveX to the device (`GB`/`USB`) | HTTP to a Synapse **server** on port 24414 |
| Device handles | one `TDTRP` per module, selected by `Module.Index` | one `SynapseAPI`, addressed by `Info.SynapseName` |
| Module identity | an RPvds circuit file | a Synapse gizmo or legacy processor |
| Discovery | tags scanned from `PARTAG` or parsed from the `.rcx` | parameters queried from the server, translated by `parameterSpecFromInfo` |
| Waveforms | `WriteTagVEX` into a buffer tag | `setParameterValues` into the same buffer tag, bounded by `getParameterSize` |
| Connecting | loads circuits onto the rack | puts Synapse into **Standby** |
| Between runs | `resetSession` reloads the circuit | nothing: Stop writes Idle, which unloads the circuit |

Name conventions are RPcox's and only RPcox's (`!` trigger; `_`, `~`, `#` hidden), applied identically so one `.rcx` yields the same parameters under either backend. Phase files saved under RPcox load into a Synapse session through `epsych.Runtime.INTERCHANGEABLE_PARENT_TYPES` (see [[epsych.Runtime|epsych.Runtime-Class-Reference]]).

## Construction and connecting

```matlab
I = hw.TDT_Synapse(Server, Connect=true);       % Server defaults to 'localhost'
```

`Connect=false` builds the object offline for a serialization round trip. `connect()` calls `setup_interface`, which:

1. creates the client through `createApi_` (`hw:TDT_Synapse:ApiMissing` when `SynapseAPI` is not on the path) and clears the size cache;
2. refuses a server that reports no mode (`NoServer`);
3. takes a server found **above** Idle through Idle first — Synapse reloads every circuit on the way back up, so the session starts from a known device state rather than whatever another client left running;
4. waits for **Standby** (`ModeRejected` otherwise, with the remedy: enable Standby Mode in Synapse's preferences, load an experiment);
5. **binds** existing modules (`bindModules_`) or, for an interface with none, discovers them (`discoverModules_`, which throws `NoGizmos`/`NoApiParameters` when nothing is addressable); then `ensureUniqueParameterNames`.

Binding never rebuilds: a protocol-authored module keeps its parameters (its `Values`, trial options and triggers) and only a module with none is populated. Connect used to rebuild `Module` from the server on every Run, discarding everything the protocol had configured. For a populated module `bindModules_` reports two things once, at level 0, rather than as a failed write per trial: protocol parameters with no tag in what Synapse loaded, and parameters that are **arrays on the device but scalars in the protocol** — the legacy-mode trap, since at Idle Synapse describes every legacy tag as a scalar `Float` and connect (Standby) is the first moment sizes are visible.

A failed connect calls `close_interface` before rethrowing, so Synapse is not left in the Standby the attempt put it in. `close_interface` returns Synapse to Idle if it is above it, releases the client, and clears the size cache, the stimulus-upload record, the mode cache and `DeviceEpoch`.

`createApi_`/`releaseApi_` are the one seam where a client is made and disposed of, so `tmp/TDT_Synapse_Mock` can swap in `tmp/SynapseAPI_Mock` without the class knowing.

## Properties

| Property | Type | Role |
|---|---|---|
| `Type` | `"TDT_Synapse"`, Constant | The `.eprot` serialization key |
| `Server` | `char`, protected set | Synapse host name, default `'localhost'` |
| `IsConnected` | `logical = false` | A plain property, set by `connect`/`close_interface` — not `Dependent`, because the truth is a server session and asking would be an HTTP round trip per read |
| `ModeTimeout` | `double = 20` | Seconds to wait for Synapse to reach a requested mode |
| `HW` | `SynapseAPI` or `[]`, protected set | One client for the whole rig, while connected |
| `Module` | `hw.Module` array, protected set | One per Synapse object |
| `ExperimentInfo` | `struct` | `user`, `subject`, `experiment`, `tank`, `block`; cleared to an empty struct when offline |
| `mode` | `hw.DeviceState`, `SetObservable`, `AbortSet` | `get`/`set` pair over a private `ModeState_` cache |
| `SYNAPSE_PORT` | `24414`, Constant Hidden | Mirrors `SynapseAPI.PORT`, which is not reachable from here |
| `ARRAY_TYPES` | `{'Buffer','Coefficient Buffer'}`, Constant Hidden | Types always read and written as arrays |
| `MODE_POLL_PERIOD` / `MODE_INTERVAL` / `PULSE_HOLD` | `0.25` / `0.1` / `0.001` s, Constant Hidden | Mode poll period, mode-read cache lifetime, trigger hold |

`update_experiment_info` reads user, subject, experiment and tank in every mode, but **`block` only in Preview or Record** — asking in Standby is a 404. The mode setter calls it again on entering a recording mode, so a saving function reading `ExperimentInfo.block` gets the block the data went into.

## Modes

`set.mode` maps `hw.DeviceState` onto Synapse's four modes: Idle, Standby, Preview and Record pass through; `Pause` lands in Standby (the circuit stays loaded, out of the record); `Stop`, `Error` and anything else land in Idle. A mode change loads or unloads every device in the rig and takes seconds (5.5 s Idle→Preview with the lab's RZ6 and camera), and the HTTP request can answer 503 while the change carries on — so the request's return is not the answer. `awaitMode_` **polls** `getMode` every 0.25 s up to `ModeTimeout`, `ModeState_` records what Synapse actually reached, and a miss is `hw:TDT_Synapse:ModeRejected` naming the mode it is in.

Reading `mode` asks the server at most once per `MODE_INTERVAL` (0.1 s), since the session reads it every 10 ms tick and here that is an HTTP request. A mode write forgets the uploaded-stimulus record and bumps `DeviceEpoch` first — Idle unloads the circuit, and a reloaded buffer is empty. The session's own writes work out as: connect leaves Standby; Run writes Preview or Record; Stop writes Idle, unloading the circuit; the next Run reloads it. That is why this backend needs no `resetSession`.

## Parameter I/O

Every call is addressed to `gizmoName_(p.Module)` — `Info.SynapseName`, else the Label for a module never checked against a server — and the tag from `hw.Interface.getHardwareParameterName`.

| Method | Behavior |
|---|---|
| `set_parameter(name, value)` | One cell is one parameter's value (array values arrive wrapped, from `hw.Parameter.set.Value`). Scalars go through `setParameterValue`, arrays through `setParameterValues`. Text is refused per parameter and kept host-side — char codes in its place would be worse. A refused write bumps `DeviceEpoch` and logs the Synapse mode; empty values are a success, not a write |
| `get_parameter(name, options)` | `readOne_` per parameter. A read that throws, or a `''` the client returns for a refused request, becomes `NaN` for that parameter — `ep_TimerFcn_RunTime` reads every parameter at every trial end, and one tag Synapse will not answer must not end the session. With `SkipUnchangedWrites` on, each numeric scalar non-NaN read is recorded via `p.noteDeviceRead` |
| `trigger(name)` | Writes 1, holds `PULSE_HOLD` with `hw.Interface.holdPulse` (a busy wait, not `pause`), writes 0. A failed rising edge throws `hw:TDT_Synapse:TriggerFailed`; a failed fall is logged — the edge did fire |
| `holdsValue(p, deviceValue, value)` | The `SkipUnchangedWrites` equality test: agreement in single precision, which is what a processor keeps of a scalar. Triggers and arrays are always written |
| `parameterCapacity(P)` | Element count from the per-connection size cache; an uncached one is asked of Synapse once. `NaN` when offline with nothing cached or when Synapse gives no size |

Offline, reads serve locally stored values and writes return success, so a protocol being edited behaves coherently and a `RunOffline` session dispatches inertly.

### Two traps `readOne_` exists for

- **Every array read states its count.** The client's own size cache is a struct keyed `Gizmo_Param`, so `getParameterValues` without a count throws `Invalid field name: 'RZ6(2)_Stim'` for every legacy processor. `parameterSize_` asks `getParameterSize` once per connection into `ParameterSizes_` (a `containers.Map` made in the constructor — a handle default would be shared by every instance) and records a size Synapse will not give as `Inf`: a read is then declined, a write goes ahead and its own result says whether it fit. A tag whose device size is 1 is read as a scalar whatever the protocol says.
- **A scalar read is one request.** `SynapseAPI.getParameterValue` follows every read that returns 0 with a second request for the mode, only to warn when Synapse is idle — and 0 is the ordinary value of most of what the trial loop polls. `readScalar_` uses the client's `sendGet` for the same request without the follow-up, falling back to `getParameterValue` for a client without it (resolved once per connection).

### Stimuli

`writeStimulus_` writes a `'StimType'` value into the circuit's buffer tag with `setParameterValues`, as RPcox writes it with `WriteTagVEX`, so the same `.rcx` plays the same sound under either backend. The stimulus is reduced by `hw.Interface.stimulusPayload(stim, p.Module.Fs)` at the processor's rate. Several stimuli on one tag write the first and log it; an empty signal writes nothing; a signal longer than `getParameterSize` reports is **refused**, not truncated. With `SkipUnchangedStimulus` on, the transfer is left out when the tag (`gizmo.tag`) was last sent the same single-precision samples; any other write to that tag, a mode change, or a failed upload forgets the record.

## Discovery and parameter translation

| Method | Behavior |
|---|---|
| `canReadHardwareParameters(module)` | Always `true`. An unreachable server is a runtime failure reported by `readHardwareParameters`, not a capability gap |
| `readHardwareParameters(module, Mode)` | Uses the live client, or a **temporary** one released afterwards — deliberately not `connect()`, which would force Synapse into Standby as a side effect of a parameter read. Places the module by Label or Name and records its category and sample rate, so a protocol authored in the Protocol Designer knows before any run whether its module is a legacy processor. `'merge'` (default) preserves authored entries |
| `populateModuleParametersFromGizmo(module, api)` | Protected. Builds `hw.Parameter` objects from the gizmo's filtered parameter list |
| `parameterSpecFromInfo(name, info)` | **Static, pure** — the one translation from a `getParameterInfo` record to `hw.Parameter` metadata, testable with a struct. Returns `[spec, notes]`; see below |
| `filterParameterNames(names)` | **Static.** Drops `%`-prefixed RPvds-internal tags, helper-object names (`/`, `\`, `\|`, `rPvDsHElpEr`), and any name with `#`, `%`, `?` or whitespace — those cannot travel in the URL path the client builds (`/params/RZ6(1).#Tag` ends at the `#`), so a `#`-hidden tag must be spelled with `~` over Synapse. Returns `[keep, dropped]`, with a reason per dropped name |
| `setModules(modules)` | Throws `hw:TDT_Synapse:ConnectedModuleEdit` while connected |

`parameterSpecFromInfo` reconciles a vocabulary that differs in every validated field:

| Synapse field | becomes |
|---|---|
| `Type` `Float`/`Int`/`Logic` | `Float`/`Integer`/`Boolean`; any array is `Buffer`; an unknown type is `Undefined` with a note |
| `Array` `'No'` / `'Yes'` / a count | scalar / array of unknown size (design time) / array with `Size` (runtime) |
| `Access` | matched on the words: both read and write → `Any`, one named → that one, anything else → `Any` with a note |
| `Min`/`Max` NaN, missing, or \|x\| ≥ 1e20 | `-Inf`/`Inf` — ±1e20 is what every legacy tag reports, and as a control's limits it is noise |
| a record with no fields | kept as `Undefined`, `Any`, unbounded, `Described = false` — listed but undescribed tags are not dropped |

Confirmed live (2026-10-07): Synapse at **Idle** reports every legacy tag as `Float`, `Read / Write`, ±1e20, `Array = 'No'` — the FIR coefficient buffer included — so Read HW Params cannot type a buffer; set buffers to `Buffer`, `Coefficient Buffer` or `StimType` by hand, and mark `x_NewTrial_<box>`/`x_ResetTrig_<box>` as triggers, as for RPcox.

## `selfTest`

| Check | What it does |
|---|---|
| **Synapse API** | `which('SynapseAPI')`. `fail` → run `epsych_startup` so `TDTfun/SynapseAPI` is on the path |
| **Synapse server reachable** | Opens a **bare `tcpclient`** to `Server:24414` with a 1 s timeout, then discards it (or `pass` when already connected) |
| **Synapse session** (invasive only) | Actually connects, reports the mode, every `ExperimentInfo` field and each module's parameter count, Fs and `[legacy]` flag, then restores the connection state it found |

> 🔑 The non-invasive pass opens a socket and nothing more, **on purpose**: connecting for real drives Synapse into Standby, and a pre-flight check must never change the rig's state behind the operator's back.

## Defaults that are decisions

- **`Server` defaults to `'localhost'`** — the common case is Synapse and MATLAB on the same rig PC.
- **`ModeTimeout` is 20 s**, because a mode change legitimately takes several seconds and the HTTP request's own answer cannot be trusted.
- **`IsConnected` is a plain property, not `Dependent`.** There is no cheap status word to derive it from; asking the server on every read would put an HTTP round trip inside `hw.Parameter.get.Value`.
- **A failed read is `NaN`, not an exception** — unlike `hw.TDT_RPcox`, which rethrows a COM error. The trial-end sweep reads everything, and one unreachable tag must not end the session.
- **`ExperimentInfo` is cleared, not stale-kept, when offline.** A tank and block name from a previous session would be worse than none.
- **`canReadHardwareParameters` is unconditionally true**, unlike `hw.TDT_RPcox`'s, because there is no offline artifact (no `.rcx` equivalent) to fall back to — the server either answers or it does not.

## Usage

```matlab
I = hw.TDT_Synapse('localhost');          % connects: Synapse enters Standby

I.update_experiment_info();
disp(I.ExperimentInfo.subject)

I.set_parameter('RewardDur', 50);
I.trigger('x_NewTrial_1');

I.mode = hw.DeviceState.Record;           % waits for Synapse to reach Record

results = I.selfTest();                   % never touches the rig's mode
```

The translation is testable without a server:

```matlab
info = struct('Name','Stim','Type','Float','Array',4096,'Access','Read / Write', ...
              'Min',-1e20,'Max',1e20,'Unit','');
[spec, notes] = hw.TDT_Synapse.parameterSpecFromInfo('Stim', info);
spec.Type      % 'Buffer'
spec.Size      % 4096
```

The standing proof is `tmp/smoke_test_synapse_legacy.m`, which drives the real backend through `tmp/TDT_Synapse_Mock`.

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[hw.Interface Class Reference|hw.Interface-Class-Reference]] — the contract and its optional hooks
- [[hw.TDT_RPcox Class Reference|hw.TDT_RPcox-Class-Reference]] — the stable TDT backend, and the one legacy-mode Synapse replaces for a processor
- [[hw.DeviceState Class Reference|hw.DeviceState-Class-Reference]] — the numeric mode identity `setMode`/`getMode` rely on
- [[Hardware-Abstraction-Layer]], [[RunExpt-SelfTest]]
- Repo docs: [hw_TDT_Synapse.md](https://github.com/dstolz/epsych2/blob/master/documentation/hw/hw_TDT_Synapse.md), [hw_Interface.md](https://github.com/dstolz/epsych2/blob/master/documentation/hw/hw_Interface.md), [hw_Interface_Tutorial.md](https://github.com/dstolz/epsych2/blob/master/documentation/hw/hw_Interface_Tutorial.md)
