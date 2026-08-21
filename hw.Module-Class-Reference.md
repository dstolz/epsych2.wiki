# <img src="images/icons/hardware.svg" width="26" height="26" alt=""> `hw.Module` Class Reference

The middle tier of the hardware abstraction: a named hardware unit that groups `hw.Parameter` objects under a label, an index, and a sample rate — [obj/+hw/@Module/Module.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bhw/%40Module/Module.m).

This page is the class card. For the tier model, read [[Hardware-Abstraction-Layer]]; to author a backend that builds modules, [[Writing-a-Hardware-Backend]].

## Class diagram

Everything below is in the `hw` package; the diagram drops the prefix.

```mermaid
classDiagram
    direction LR

    class Interface {
        <<abstract>>
        +Module
        +add_parameter(name, value)
    }

    class Module {
        +parent
        +Label
        +Name
        +Index
        +Fs
        +Parameters
        +Info
        +add_parameter(name, value, options)
        +writeParametersJSON(filepath)
        +readParametersJSON(filepath)
        -toStruct(P)
        -fromStruct(P, S)
    }

    class Parameter {
        +Name
        +Value
        +Values
        +Type
        +Access
        +Module
    }

    Interface "1" o-- "1..*" Module : owns
    Module "1" o-- "0..*" Parameter : owns
    Parameter --> Module : back-reference
    Module --> Interface : parent

    note for Module "Handle class. parent, Label, Name, and Index are immutable — a module's identity is fixed at construction because Index addresses the device."
```

## Why a middle tier exists

One interface can front several physical devices — a TDT rack with three RPvds circuits, a Synapse rig with many gizmos — and each has its own sample rate, its own parameter namespace, and its own hardware handle. `Module` is what carries that:

- **`Index` addresses the device.** Backends select the hardware handle with it: `obj.HW(P.Module.Index)` is how [`hw.TDT_RPcox`](https://github.com/dstolz/epsych2/blob/master/obj/%2Bhw/%40TDT_RPcox/TDT_RPcox.m) resolves which circuit a parameter belongs to.
- **`Fs` is per module, not per interface.** `hw.Interface.stimulusPayload(stim, p.Module.Fs)` regenerates a waveform at *this* device's rate; a stimulus authored at another rate would be the wrong duration and pitch.
- **`Name` disambiguates.** `hw.Parameter.FullName` is `Module.Name` + `.` + `Name`, and `hw.Interface.find_parameter` falls back to that qualified form when a short name misses.

Single-device backends (`hw.Software`, `hw.NE1000`, `hw.Teensy`, `hw.Bpod`, `hw.Intan_RHX`, `hw.Replay`) still create exactly one module, because the parameter layer has no other place to live.

## Properties

| Property | Type / attributes | Role |
|---|---|---|
| `parent` | immutable | The owning `hw.Interface`. `hw.Software` passes `0` in the legacy `setup_interface` path, which is why nothing may assume it is a handle |
| `Label` | `char`, immutable | Short label for display and serialization. Backends also use it as the device's own name — `hw.TDT_RPcox` passes it to `TDTRP`, `hw.TDT_Synapse` uses it as the gizmo name |
| `Name` | `char`, immutable | Hardware-specific module name; the prefix in `FullName` |
| `Index` | `uint8`, immutable | Position within the parent interface, 1-based. Indexes into `Interface.HW` |
| `Fs` | `double`, positive/finite, default `1` | Sample or update rate. Read from the device at connect where one exists |
| `Parameters` | `hw.Parameter` array | The parameters this module owns |
| `Info` | `struct` | Backend-defined metadata. `hw.TDT_RPcox` stores `RPvdsFile`, `Number`, `FsOverride`, and `ConnectionType` here, and `connect()` reads them back — which is what lets a deserialized protocol reconnect without the constructor arguments |

## Methods

### `add_parameter(name, value, Name=Value)`

The one way a parameter is created. It constructs an `hw.Parameter` against the module's *parent interface*, names it, back-links it, and normalizes the value into `Values`:

```matlab
P = m.add_parameter('Gain', 1.0, Unit = 'dB', Min = 0, Max = 60, ...
                    Description = "Amplifier gain");
```

Three coercions happen before the parameter is built, and they override whatever `Type` was passed:

| Incoming value | Resulting `Type` |
|---|---|
| `string` | converted to `char`, then `'String'` |
| `char` | `'String'` — **unless** `Type='File'` was requested |
| `stimgen.StimType` | `'StimType'` |

Accepted options are the `hw.Parameter` constructor's, plus `UpdateEveryTrial`, `SetOnce`, and `PersistWithPhase`. **`UpdateEveryTrial` and `SetOnce` carry no `arguments`-block default** and are forwarded only when the caller states them, so the constructor's `isTrigger`- and `Coefficient Buffer`-based defaulting still applies otherwise.

> The value lands in `Values` (the design-time trial levels), **not** in `Value`. A freshly built module has a parameter table and no written values — which is exactly what a protocol on disk is.

### `writeParametersJSON(filepath)` / `readParametersJSON(filepath)`

Human-readable round trip of the module's metadata (`Label`, `Name`, `Index`, `Fs`) and every publicly writable property of each parameter. Function handles are stored as strings; `Inf`, `-Inf`, and `NaN` bounds as string sentinels.

> ⚠️ **`PostUpdateFcnArgs` is deliberately not serialized.** Heterogeneous cell arrays do not round-trip reliably through JSON, so a module restored from JSON has its post-update handle but not its extra arguments.

This is a side channel for inspecting and hand-editing a parameter table. The canonical persistence path is `epsych.Protocol`'s `.eprot` file, which stores `hw.Parameter.toStruct` output — see [[Protocol-Internals]].

### Private helpers

`toStruct(P)` and `fromStruct(P, S)` are thin wrappers over `hw.Parameter.toStruct` / `fromStruct`, used only by the JSON pair.

## Defaults that are decisions

- **`Fs` defaults to 1, not 0.** The property is validated `mustBePositive`, so a module whose device has no meaningful rate still has a legal value, and `stimulusPayload` never divides by zero.
- **`Index` is `uint8`.** A backend fronting more than 255 devices would need a different addressing scheme; nothing shipped comes close.
- **`parent`, `Label`, `Name`, and `Index` are immutable.** A module's identity addresses hardware; changing it after parameters have been built would silently re-point every one of them. The way to change a module set is `setModules`, which the backends refuse while connected.

## Usage

```matlab
% Inside a backend's setup_interface:
obj.Module = hw.Module(obj, 'RX6', 'Behavior', uint8(1));
obj.Module.Fs = obj.HW(1).RP.GetSFreq;
obj.Module.Info.RPvdsFile = rcxPath;

obj.Module.add_parameter('RewardDur', 50, Unit = 'ms', Min = 0, Max = 500);
obj.Module.add_parameter('!TrigTrial', 0, isTrigger = true);

% Reaching parameters afterwards:
P = obj.Module.Parameters;
disp({P.FullName})              % 'Behavior.RewardDur'  'Behavior.!TrigTrial'

% Inspect a table by hand
obj.Module.writeParametersJSON('C:\temp\behavior_params.json');
```

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[hw.Parameter Class Reference|hw.Parameter-Class-Reference]] — what a module contains
- [[hw.Interface Class Reference|hw.Interface-Class-Reference]] — what owns a module
- [[Hardware-Abstraction-Layer]], [[Writing-a-Hardware-Backend]]
- Repo doc: [hw_Module.md](https://github.com/dstolz/epsych2/blob/master/documentation/hw/hw_Module.md)
