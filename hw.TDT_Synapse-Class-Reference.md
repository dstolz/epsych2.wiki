# <img src="images/icons/hardware.svg" width="26" height="26" alt=""> `hw.TDT_Synapse` Class Reference

🚧 The backend for a TDT rig running Synapse, driven through the Synapse API over HTTP: [obj/+hw/@TDT_Synapse/TDT_Synapse.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bhw/%40TDT_Synapse/TDT_Synapse.m). **Under development** — not rig-proven.

This page is the class card. For the layer, read [[Hardware-Abstraction-Layer]].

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
    }

    class TDT_Synapse {
        +ExperimentInfo
        +IsConnected
        +HW
        +Server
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
        +update_experiment_info()
        +canReadHardwareParameters(module)
        +readHardwareParameters(module, Mode)
        +setModules(modules)
        +getCreationSpec()$
        #setup_interface()
        #populateModuleParametersFromGizmo(module, api)
        #close_interface()
        -applyModeState_(mode)
        -queryModeState_()
    }

    class SynapseAPI {
        +getMode()
        +setMode(m)
        +getParameterValue(gizmo, param)
        +setParameterValue(gizmo, param, v)
        +getCurrentSubject()
    }

    class Module {
        +Label
        +Parameters
    }

    Interface <|-- TDT_Synapse
    TDT_Synapse "1" o-- "1" SynapseAPI : HW
    TDT_Synapse "1" o-- "0..*" Module : one per gizmo

    note for TDT_Synapse "Module.Label is the GIZMO NAME on the wire — every read and write is setParameterValue(Module.Label, tagName, v). Unlike TDT_RPcox there is no per-module hardware handle; one API object serves every gizmo."
```

## How it differs from `hw.TDT_RPcox`

Both talk to TDT hardware, and almost nothing else is shared:

| | `hw.TDT_RPcox` | `hw.TDT_Synapse` |
|---|---|---|
| Transport | ActiveX to the device (`GB`/`USB`) | HTTP to a Synapse **server** on port 24414 |
| Device handles | one `TDTRP` per module, selected by `Module.Index` | one `SynapseAPI`, addressed by `Module.Label` |
| Module identity | an RPvds circuit file | a Synapse gizmo |
| Discovery | tags scanned from `PARTAG` or parsed from the `.rcx` | gizmo parameters queried from the server |
| Waveforms | written into an RPvds buffer tag | **not supported** — see below |
| Connecting | loads circuits onto the rack | puts Synapse into **Standby** |

That last row is the one with a safety consequence, and it is why the non-invasive `selfTest` never connects.

## Construction

```matlab
I = hw.TDT_Synapse(Server, Connect=true);       % Server defaults to 'localhost'
```

`connect()` runs `setup_interface`, sets `IsConnected`, seeds the mode cache, and calls `update_experiment_info`. `Connect=false` builds the object offline for a serialization round trip.

## Properties

| Property | Type | Role |
|---|---|---|
| `Type` | `"TDT_Synapse"`, Constant | The `.eprot` serialization key |
| `Server` | `char`, protected set | Synapse host name, default `'localhost'` |
| `IsConnected` | `logical = false` | A plain property, set by `connect`/`close_interface` — not `Dependent`, because the truth is a server session rather than a device status word |
| `HW` | `SynapseAPI` or `[]` | One API object for the whole rig |
| `Module` | `hw.Module` array | One per discovered gizmo; `Label` is the gizmo name |
| `ExperimentInfo` | `struct` | `user`, `subject`, `experiment`, `tank`, `block` — refreshed by `update_experiment_info`, and cleared to an empty struct when offline |
| `mode` | `hw.DeviceState` | `get`/`set` pair over a private `ModeState_` cache |

`mode` maps straight onto Synapse's own mode: `applyModeState_` calls `HW.setMode(double(mode))` and `queryModeState_` reads `hw.DeviceState(HW.getMode())`. The numeric identity of `hw.DeviceState` is load-bearing here — see [[hw.DeviceState Class Reference|hw.DeviceState-Class-Reference]].

## Parameter I/O

Every call is `HW.<op>(p.Module.Label, hardwareName, ...)`, where `hardwareName` comes from `hw.Interface.getHardwareParameterName`.

| Method | Behavior |
|---|---|
| `set_parameter(name, value)` | Coerces to `double` (the API requires it) and writes each parameter. Scalar values expand across a parameter vector |
| `get_parameter(name, options)` | `getParameterValues` for an `isArray` parameter, `getParameterValue` otherwise. Returns values in the **requested** order, unwrapped when scalar |
| `trigger(name)` | Writes 1, pauses 1 ms, writes 0. A failed second write raises an `errordlg` **and** an error |

Offline, both accessors serve locally stored values and `set_parameter` returns success — so a protocol being edited behaves coherently, and a `RunOffline` session dispatches inertly rather than erroring.

### Stimuli are kept host-side

`setParameterValue` writes scalar gizmo parameters; the Synapse API offers no path for a waveform. A `'StimType'` value is therefore detected by `hw.Interface.isStimulusValue`, logged at level 2, and **left on the `hw.Parameter`**, where experiment code and GUIs still read it. This is a real gap rather than a design choice — a Synapse rig currently generates stimuli through some other route.

## Discovery

| Method | Behavior |
|---|---|
| `canReadHardwareParameters(module)` | Always `true`. An unreachable server is a runtime failure reported by `readHardwareParameters`, not a capability gap |
| `readHardwareParameters(module, Mode)` | Queries the gizmo's parameters; `'merge'` (default) preserves authored entries |
| `populateModuleParametersFromGizmo(module, api)` | Protected. Builds `hw.Parameter` objects from gizmo metadata |

`setModules(modules)` throws `hw:TDT_Synapse:ConnectedModuleEdit` while connected.

## `selfTest`

| Check | What it does |
|---|---|
| **Synapse API** | `which('SynapseAPI')`. `fail` → run `epsych_startup` so `TDTfun/SynapseAPI` is on the path |
| **Synapse server reachable** | Opens a **bare `tcpclient`** to `Server:24414` with a 1 s timeout, then discards it |
| **Synapse session** (invasive only) | Actually connects, reports the mode and every `ExperimentInfo` field, then restores the connection state it found |

> 🔑 The non-invasive pass opens a socket and nothing more, **on purpose**: connecting for real drives Synapse into Standby, and a pre-flight check must never change the rig's state behind the operator's back. `SYNAPSE_PORT = 24414` is a local constant mirroring `SynapseAPI.PORT`.

## Defaults that are decisions

- **`Server` defaults to `'localhost'`** — the common case is Synapse and MATLAB on the same rig PC.
- **`IsConnected` is a plain property, not `Dependent`.** There is no cheap status word to derive it from; asking the server on every read would put an HTTP round trip inside `hw.Parameter.get.Value`.
- **`ExperimentInfo` is cleared, not stale-kept, when offline.** A tank and block name from a previous session would be worse than none.
- **`canReadHardwareParameters` is unconditionally true**, unlike `hw.TDT_RPcox`'s, because there is no offline artifact (no `.rcx` equivalent) to fall back to — the server either answers or it does not.

## Usage

```matlab
I = hw.TDT_Synapse('localhost');

I.update_experiment_info();
disp(I.ExperimentInfo.subject)

I.set_parameter('RewardDur', 50);
I.trigger('TrigTrial');

I.mode = hw.DeviceState.Record;      % Synapse enters Record

results = I.selfTest();              % never touches the rig's mode
```

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[hw.Interface Class Reference|hw.Interface-Class-Reference]] — the contract and its optional hooks
- [[hw.TDT_RPcox Class Reference|hw.TDT_RPcox-Class-Reference]] — the stable TDT backend
- [[hw.DeviceState Class Reference|hw.DeviceState-Class-Reference]] — why the enumeration's numbers matter here
- [[Hardware-Abstraction-Layer]], [[RunExpt-SelfTest]]
- Repo docs: [hw_Interface.md](https://github.com/dstolz/epsych2/blob/master/documentation/hw/hw_Interface.md), [hw_Interface_Tutorial.md](https://github.com/dstolz/epsych2/blob/master/documentation/hw/hw_Interface_Tutorial.md)
