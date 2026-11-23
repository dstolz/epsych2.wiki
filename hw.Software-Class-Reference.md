# <img src="images/icons/hardware.svg" width="26" height="26" alt=""> `hw.Software` Class Reference

The backend with no hardware behind it: parameter values live in memory, and every read and write is local — [obj/+hw/@Software/Software.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bhw/%40Software/Software.m).

This page is the class card. For the layer it belongs to, read [[Hardware-Abstraction-Layer]].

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
        +getCreationSpec()$
    }

    class Software {
        +HW
        +Module
        +IsConnected
        +Type
        +mode
        +connect()
        +disconnect()
        +trigger(name)
        +set_parameter(name, value)
        +get_parameter(name)
        +resetSession(runtime)
        +isSimulated()
        +selfTest(Invasive)
        +mode_handler(src, event)
        +getCreationSpec()$
        #setup_interface(params, trial)
        #close_interface()
        +set_module(M)
    }

    class Module {
        +Parameters
    }

    Interface <|-- Software
    Software "1" o-- "1" Module : one module, 'Software'/'Params'

    note for Software "IsConnected is a plain property fixed at true. hw.Parameter.get.Value recognises an hw.Software parent (resolved once per parameter), so reads never reach get_parameter."
```

## What it is for

Three jobs, all of which need a parameter that behaves like a hardware parameter without one being attached:

- **Design-time parameters.** A protocol can carry values that no device owns — a paradigm's own settings, thresholds a behavior GUI reads.
- **Hosting `StimType` parameters.** A stimulus object is host-side state; `hw.Software` is somewhere to put it.
- **Testing GUIs and protocol logic** with no rig. Every smoke test in `tmp/` that needs an interface builds one of these.

## The recursion, and why `get_parameter` returns `NaN`

`hw.Parameter.get.Value` normally calls `Parent.get_parameter(obj)`. On a software backend there is nothing behind the parameter *but* the parameter, so an honest implementation would read `P.Value` — which re-enters `get.Value` and never terminates.

The resolution is in `hw.Parameter`, not here: `get.Value` short-circuits on an `hw.Software` parent (the kind of parent is resolved once per parameter and cached, since `Parent` is immutable) and returns the locally stored value. [[hw.ReadPlan|hw.ReadPlan-Class-Reference]] likewise never batches a software parameter — it leaves it on `P.Value`. `hw.Software.get_parameter` is therefore unreachable from the normal read path, and returns `NaN` for anyone who calls it directly. The would-be implementation is left commented in the source with the reason.

`set_parameter` has the mirror-image shape: `hw.Parameter.set.Value` has **already stored** the value by the time the backend is called, so this one resolves the parameter and returns success without assigning anything. Assigning would recurse the same way.

> This pair is the clearest statement of the contract a backend implements: `hw.Parameter` owns the value, and `set_parameter` / `get_parameter` are how it reaches *elsewhere*. A backend with no elsewhere implements both as no-ops.

## Properties

| Property | Value | Note |
|---|---|---|
| `Type` | `'Software'`, Constant | The serialization key in an `.eprot` |
| `IsConnected` | `true` | A plain settable property, not `Dependent`. `disconnect()` sets it false, which makes `hw.Parameter`'s disconnected fallback path testable |
| `Module` | one `hw.Module` | Created in the constructor as `hw.Module(obj, 'Software', 'Params', 1)` |
| `HW` | unset | Declared because `hw.Interface` requires it; there is no device handle |
| `mode` | `hw.DeviceState` | `SetObservable`, `AbortSet`. Nothing acts on it — it exists so a session can drive every interface uniformly |

## Methods

| Method | Behavior |
|---|---|
| `Software(params, trial)` | Creates the single module. The `params`/`trial` arguments are legacy and **not used** — the constructor ignores them; `setup_interface` is what consumes them, and it is not called |
| `connect()` / `disconnect()` | Set `IsConnected` |
| `trigger(~, ~)` | No hardware to fire. Returns `now` so `hw.Parameter.Trigger` can stamp `lastUpdated` exactly as on a real backend |
| `set_parameter(name, value)` | Resolves the parameter and returns `1`. Deliberately does not assign — see above |
| `get_parameter(name, options)` | Returns `NaN`. Unreachable from `hw.Parameter.get.Value` |
| `resetSession(runtime)` | Software values live only in memory, so whatever the previous run left behind is still there at the next Run. Calls `hw.Interface.resetParametersToDesign_`, which puts every parameter the trial dispatcher will not overwrite on trial 1 back to `Values{1}` |
| `isSimulated()` | `true` — there is no device to be disconnected from. `hw.benchmarkIO` accepts it whether or not it reports a connection, and its timings measure EPsych's own overhead (the benchmark's floor) |
| `selfTest(Invasive=false)` | Reports the parameter inventory. `warn` when the store holds modules but **no parameters**, which almost always means the protocol was never compiled |
| `mode_handler(src, event)` | Displays the event. A listener stub |
| `set_module(M)` | `Hidden`. Replaces the module wholesale — how `epsych.Protocol` installs a deserialized parameter tree |
| `getCreationSpec()` | A spec with a label, a description, and **no options** |

`setup_interface(params, trial)` is protected and builds parameters from a name/value pair of cell arrays. It is the legacy path and is not on the constructor's route.

## Defaults that are decisions

- **`IsConnected` starts `true`.** A software backend has nothing to fail, and `hw.Parameter`'s disconnected fallback would otherwise be the permanent read path — indistinguishable in behavior here, but misleading everywhere that reports connection state.
- **`trigger` returns a timestamp rather than `true`.** `hw.Parameter.Trigger` assigns the return straight to `lastUpdated`; returning a logical would date every software trigger to 1 January 0000.
- **`selfTest` warns rather than fails on an empty store.** An interface with no parameters is a real problem at run time, but it is also exactly what a protocol looks like halfway through being authored.

## Usage

```matlab
I = hw.Software();
I.Module.add_parameter('Threshold', 0.5, Min = 0, Max = 1);
I.Module.add_parameter('Label', 'baseline');          % char -> Type 'String'

P = I.find_parameter('Threshold');
P.Value = 0.8;
disp(P.ValueStr)          % '0.8' — read locally, no backend round trip

results = I.selfTest();
disp({results.name; results.status}')
```

Hosting a stimulus:

```matlab
I = hw.Software();
I.Module.add_parameter('Stim', stimgen.Tone());       % Type forced to 'StimType'
```

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[hw.Interface Class Reference|hw.Interface-Class-Reference]] — the contract this implements minimally
- [[hw.Parameter Class Reference|hw.Parameter-Class-Reference]] — where the value actually lives
- [[hw.Replay Class Reference|hw.Replay-Class-Reference]] — the other backend with no device, for session review
- [[Hardware-Abstraction-Layer]], [[Writing-a-Hardware-Backend]]
- Repo doc: [hw_Interface.md](https://github.com/dstolz/epsych2/blob/master/documentation/hw/hw_Interface.md)
