# <img src="images/icons/stimulus-generation.svg" width="26" height="26" alt=""> `stimbridge.RuntimeHost` Class Reference

EPsych's implementation of the `stimgen.HardwareHost` contract — the object that lets a stimgen GUI drive EPsych hardware without naming a single `epsych.*` or `hw.*` type: [obj/+stimbridge/RuntimeHost.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bstimbridge/RuntimeHost.m).

This page is the class card. For the seam as a whole — the submodule boundary, the release discipline, and the other two contracts — read [[Stimgen-Integration]]; for the operator's view of calibration, [[Stimuli-and-Calibration]].

## Table of contents

- [Class diagram](#class-diagram)
- [Inheritance](#inheritance)
- [The rule that governs all three contracts](#the-rule-that-governs-all-three-contracts)
- [Properties](#properties)
- [Methods](#methods)
- [Defaults that are decisions](#defaults-that-are-decisions)
- [Usage](#usage)
- [See also](#see-also)

## Class diagram

```mermaid
classDiagram
    direction LR

    class HardwareHost {
        <<abstract>>
        +loadProtocol(protocolInput)*
        +hasProtocol()*
        +protocolName()*
        +connect()*
        +release()*
        +setMode(modeName)*
        +findParameter(name)*
        +connectionState()*
        +calibrationAdapter()*
        +sampleRate()
    }

    class RuntimeHost {
        +Runtime
        +Protocol
        +ProtocolFile
        +loadProtocol(protocolInput)
        +hasProtocol()
        +protocolName()
        +connect()
        +release()
        +setMode(modeName)
        +findParameter(name)
        +connectionState()
        +sampleRate()
        +calibrationAdapter()
        -adapter_candidates_()
    }

    class Runtime {
        +Interfaces
        +HW
        +find_parameter(name)
    }

    class Protocol {
        +Interfaces
    }

    class InterfaceAdapter {
        +HW
        +sample_rate()
        +play_and_record(signal)
    }

    class Interface {
        +IsConnected
        +Module
        +mode
    }

    HardwareHost <|-- RuntimeHost
    RuntimeHost "1" o-- "0..1" Runtime : builds on connect
    RuntimeHost "1" o-- "0..1" Protocol : loaded
    Protocol "1" o-- "1..*" Interface : owns
    RuntimeHost ..> InterfaceAdapter : calibrationAdapter returns

    note for RuntimeHost "Handle class. The ONLY place that translates between stimgen and EPsych types. Nothing inside the stimgen submodule may name an epsych or hw type."
```

`HardwareHost` is `stimgen.HardwareHost`; `RuntimeHost` and `InterfaceAdapter` are in `stimbridge`; `Runtime` and `Protocol` in `epsych`; `Interface` in `hw`. `*` marks an abstract member.

## Inheritance

```matlab
classdef RuntimeHost < stimgen.HardwareHost
```

`stimgen.HardwareHost` is an abstract handle class defined **in the submodule**, and it names no host type at all. That is the point of the seam: stimgen is released independently and must stay usable standalone, so every translation between the two vocabularies lives here. A stimgen GUI constructed with no host runs offline — speaker preview works, hardware playback is disabled.

The two GUIs on the other side of this contract are `stimgen.StimPlayer` and `stimgen.calibration.CalibrationGui`. Neither knows that `epsych.Protocol` exists.

## The rule that governs all three contracts

> ⚠️ **A method added to a `stimgen.*` abstract class must be concrete, with a safe default.** Adding one as `Abstract` turns `stimbridge.RuntimeHost`, `stimbridge.InterfaceAdapter`, or `stimbridge.LogBridge` abstract too, and every construction then fails at runtime with an opaque message.

`sampleRate` is the worked example: it was added to `stimgen.HardwareHost` **concrete**, returning `NaN` for "unknown", so a host written before it kept working unchanged. `RuntimeHost` then overrode it.

[[epsych.SelfTest|epsych.SelfTest-Class-Reference]] check **A3** is the tripwire. It resolves the abstract methods still unimplemented on each of the three `stimbridge` classes and fails naming them, so a submodule pointer bump that broke the seam is caught before a session does. Run it after every bump. The same rule and the same check apply to [[stimbridge.InterfaceAdapter|stimbridge.InterfaceAdapter-Class-Reference]] and [[stimbridge.LogBridge|stimbridge.LogBridge-Class-Reference]].

## Properties

All three are `SetAccess = private` — a host's state changes through `loadProtocol`, `connect`, and `release`, never by assignment.

| Property | Type | Role |
|---|---|---|
| `Runtime` | `epsych.Runtime`, default `empty(0,1)` | The runtime built by `connect`, holding the connected interfaces. Empty until then, and again after `release` |
| `Protocol` | `epsych.Protocol`, default `empty(0,1)` | The loaded protocol defining those interfaces |
| `ProtocolFile` | `(1,1) string = ""` | The path a protocol was loaded from. `""` when an `epsych.Protocol` object was handed in directly, which is what makes `protocolName` fall back to the class name |

## Methods

### Protocol lifecycle

| Method | Behavior |
|---|---|
| `RuntimeHost(protocolInput)` | The argument is optional; with one, the constructor is exactly `loadProtocol` |
| `loadProtocol(protocolInput)` | Accepts an `epsych.Protocol` **or** a path. **Calls `release()` first**, so a reload can never leave a runtime attached to the previous protocol's interfaces. Throws `stimbridge:RuntimeHost:protocolFileNotFound` for a missing file, `…:invalidProtocolInput` for anything that is neither an object nor a path |
| `hasProtocol()` | `~isempty(Protocol) && isvalid(Protocol)` — the validity half matters because a deleted handle is not empty |
| `protocolName()` | `""` with nothing loaded; the file name with extension when `ProtocolFile` is set; otherwise `class(Protocol)` |

### Hardware

| Method | Behavior |
|---|---|
| `connect()` | Builds a **fresh** `epsych.Runtime`, assigns `Protocol.Interfaces` to it, and connects every interface not already connected. Each `connect()` is followed by an assertion on `IsConnected` (`stimbridge:RuntimeHost:connectFailed`). Throws `…:noProtocol` when nothing is loaded |
| `release()` | Drops the runtime to empty. The **protocol is kept** — releasing hardware is not unloading the experiment |
| `setMode(modeName)` | `"Preview"` or `"Idle"` only, enforced by `mustBeMember`; maps onto `hw.DeviceState` and `set`s `mode` across the whole heterogeneous interface array in one call. A no-op when there is no runtime or no interface |
| `connectionState()` | `"None"` (no runtime or no interfaces), `"NotConnected"`, `"Partial"`, `"Ready"` |
| `findParameter(name)` | `Runtime.find_parameter(name, silenceParameterNotFound=true)`, returning `[]` when absent. `[]` on no runtime as well |
| `sampleRate()` | The rate of the first module, on the first connected interface, reporting `Fs > 1`. `NaN` when none does |
| `calibrationAdapter()` | Returns a `stimbridge.InterfaceAdapter` over the first interface that can be adapted. Its class page carries the tag contract |

### Private

`adapter_candidates_()` decides what `calibrationAdapter` may try: this host's own runtime, and failing that a `RUNTIME` left in the base workspace by a live session. Within a runtime it prefers `Interfaces` and falls back to `HW`.

## Defaults that are decisions

- **`sampleRate` treats 1 Hz as "unreported", not as a converter running at 1 Hz.** `hw.Module.Fs` cannot represent "unset" — its validators forbid `0` and `NaN` — so it sits at `1` until a backend assigns it during `setup_interface`. A naive `Fs > 0` test therefore passes on a module nothing ever measured. Returning `NaN` instead means "unknown", which is the contract's own default and leaves the rate under the operator's control.

- **`release()` clears the runtime and keeps the protocol.** `loadProtocol` calls it before installing a new protocol, which is what guarantees that a reload cannot leave interfaces from the previous one connected and reachable.

- **`connect()` asserts on `IsConnected` after calling `connect()`.** A backend whose `connect` returns without actually connecting fails here, named, rather than at the first attempt to play a stimulus.

- **`findParameter` silences the not-found log rather than letting it fire.** The contract says the method must not error when a parameter is absent; without `silenceParameterNotFound=true` every miss would also be a log record, and a stimgen GUI probing for optional tags would fill `.error_logs/` with normal behavior.

- **`setMode` accepts two names and rejects the rest at the argument block.** The vocabulary is the contract's, not `hw.DeviceState`'s: a host-neutral name is what lets stimgen ask for preview without knowing the enumeration exists. Anything else is an argument error, not a silent no-op.

- **`calibrationAdapter` tries candidates in order, first success wins, and reports the *last* failure with the required tag list** — `BufferSize`, `BufferOut`, `!Trigger` or `x_Trigger`, `BufferIndex`, `BufferIn`. The interface that can drive calibration is a host decision, which is why the contract delegates it here rather than guessing in stimgen.

- **The base-workspace `RUNTIME` fallback is guarded by an explicit `exist` check.** stimgen GUIs surface `ME.message` verbatim, so an unguarded `evalin` would put a bare "Undefined variable RUNTIME" in front of an operator instead of a sentence saying to load a protocol or start a session.

## Usage

Assembled for you by [`epsych.calibrate`](https://github.com/dstolz/epsych2/blob/master/obj/%2Bepsych/calibrate.m), which is also RunExpt's **Utilities → StimGen → Calibration GUI...**:

```matlab
epsych.calibrate                        % host attached, no hardware
epsych.calibrate('MyExperiment.eprot')  % loads, connects, and sets Preview first
```

By hand, which is what `epsych.calibrate` does internally:

```matlab
host = stimbridge.RuntimeHost('MyExperiment.eprot');
host.connect();
host.setMode("Preview");

if host.connectionState == "Ready"
    adapter = host.calibrationAdapter();     % stimbridge.InterfaceAdapter
end

host.release();                              % protocol stays loaded
```

Driving the stimulus player over the same seam — this is RunExpt's **Utilities → StimGen → Stim Player**:

```matlab
stimgen.StimPlayer(stimbridge.RuntimeHost);
```

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[stimbridge.InterfaceAdapter Class Reference|stimbridge.InterfaceAdapter-Class-Reference]] — what `calibrationAdapter` returns
- [[stimbridge.LogBridge Class Reference|stimbridge.LogBridge-Class-Reference]] — the third contract over the same boundary
- [[epsych.Runtime Class Reference|epsych.Runtime-Class-Reference]] · [[epsych.Protocol Class Reference|epsych.Protocol-Class-Reference]] · [[hw.Interface Class Reference|hw.Interface-Class-Reference]]
- [[Stimgen-Integration]] — the submodule boundary and the release discipline · [[Stimuli-and-Calibration]] · [[RunExpt-SelfTest]]
- stimgen itself: <https://github.com/dstolz/stimgen> and its own [documentation](https://github.com/dstolz/stimgen/tree/main/documentation)
- Repo doc: [stimgen.md](https://github.com/dstolz/epsych2/blob/master/documentation/stimgen.md)
