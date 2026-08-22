# <img src="images/icons/calibration.svg" width="26" height="26" alt=""> `stimbridge.InterfaceAdapter` Class Reference

The calibration play-and-record adapter over a single `hw.Interface` — EPsych's implementation of the `stimgen.calibration.HwAdapter` contract: [obj/+stimbridge/InterfaceAdapter.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bstimbridge/InterfaceAdapter.m).

This page is the class card. For the seam as a whole, read [[Stimgen-Integration]]; for running a speaker calibration, [[Stimuli-and-Calibration]].

## Table of contents

- [Class diagram](#class-diagram)
- [Inheritance](#inheritance)
- [The hardware contract](#the-hardware-contract)
- [Properties](#properties)
- [Methods](#methods)
- [Defaults that are decisions](#defaults-that-are-decisions)
- [Usage](#usage)
- [See also](#see-also)

## Class diagram

```mermaid
classDiagram
    direction LR

    class HwAdapter {
        <<abstract>>
        +sample_rate()*
        +play_and_record(signal)*
        +record(nSamples)
    }

    class InterfaceAdapter {
        +HW
        +sample_rate()
        +play_and_record(signal)
        -pBufferSize_
        -pBufferOut_
        -pTrigger_
        -pBufferIndex_
        -pBufferIn_
        -Fs_
        -pollInterval_
        -validate_capabilities_()
        -resolve_trigger_()
        -poll_until_done_(nsamps)
    }

    class Interface {
        +Module
        +find_parameter(name)
    }

    class Parameter {
        +Name
        +Value
        +Type
        +Access
    }

    class Module {
        +Fs
    }

    class RuntimeHost {
        +calibrationAdapter()
    }

    HwAdapter <|-- InterfaceAdapter
    InterfaceAdapter --> Interface : wraps one
    Interface "1" o-- "1..*" Module : owns
    Module "1" o-- "0..*" Parameter : owns
    InterfaceAdapter --> Parameter : caches five handles
    RuntimeHost ..> InterfaceAdapter : calibrationAdapter returns

    note for InterfaceAdapter "Handle class. Fail-fast — all five parameter handles and the sample rate are resolved at CONSTRUCTION, not at the first sweep."
```

`HwAdapter` is `stimgen.calibration.HwAdapter`; `InterfaceAdapter` and `RuntimeHost` are in `stimbridge`; `Interface`, `Module`, and `Parameter` in `hw`. `*` marks an abstract member.

## Inheritance

```matlab
classdef InterfaceAdapter < stimgen.calibration.HwAdapter
```

`stimgen.calibration.Engine` depends only on the abstract class, never on a backend. That is what lets one calibration engine drive a TDT rack here and a sound card elsewhere: `stimgen.calibration.WindowsSoundCardAdapter` is the standalone sibling of this class, and it lives in the submodule because it names nothing of EPsych's.

This class lives in `obj/+stimbridge/` rather than in stimgen for the same reason in reverse — it is written in terms of `hw.Interface`, `hw.Module`, and `hw.Parameter`, and nothing inside `obj/stimgen/` may name those.

> ⚠️ **A method added to `stimgen.calibration.HwAdapter` must be concrete, with a safe default**, or this class becomes unconstructable. `record` is the worked example: it was added concrete, defaulting to a silent `play_and_record`, so every existing subclass satisfied the new contract unchanged. `epsych.SelfTest` check A3 is the tripwire — see [[stimbridge.RuntimeHost|stimbridge.RuntimeHost-Class-Reference]].

## The hardware contract

The wrapped `hw.Interface` must expose five parameters. All five are resolved and cached at construction; any one missing is `stimbridge:InterfaceAdapter:missingParameter`, named.

| Tag | Type | Access | Role |
|---|---|---|---|
| `BufferSize` | Integer | Write | Number of samples to play and record |
| `BufferOut` | Buffer | Write | Output waveform |
| `!Trigger` *or* `x_Trigger` | Boolean | Write | Acquisition start pulse |
| `BufferIndex` | Integer | Read | Acquisition progress counter |
| `BufferIn` | Buffer | Read | Recorded microphone signal |

`examples/stimgen/StimGenCalibration.rcx` is the reference RPvds circuit satisfying it.

## Properties

| Property | Attributes | Role |
|---|---|---|
| `HW` | `SetAccess = private` | The wrapped `hw.Interface` |

Private state: the five cached `hw.Parameter` handles, `Fs_` (the resolved sample rate), and `pollInterval_` — `0.01` s between `BufferIndex` reads.

Private constants: `REQUIRED_PARAMS_` (the four tags that must be present verbatim), `TRIGGER_CANDIDATES_` (`{'!Trigger','x_Trigger'}`, in priority order), and `UNSET_MODULE_FS_ = 1`.

## Methods

| Method | Behavior |
|---|---|
| `InterfaceAdapter(hwInterface)` | Resolves every required handle and the sample rate, and throws if anything is missing |
| `InterfaceAdapter(hwInterface, Fs=value)` | Same, with discovery overridden. `Fs` defaults to `0`, which *means* "discover" |
| `sample_rate()` | The resolved rate in Hz |
| `play_and_record(signal)` | Write `BufferSize` and `BufferOut`, pulse the trigger `1 → 0` with a 1 ms gap, poll `BufferIndex` to completion, and return `BufferIn` truncated to `numel(signal)` |
| `record(nSamples)` | **Inherited, not overridden.** The base class default is a silent `play_and_record` |

Private: `validate_capabilities_` (resolve, cache, discover `Fs`), `resolve_trigger_` (first accepted name wins), `poll_until_done_` (block until `BufferIndex` reaches the sample count or the timeout expires, then log the outcome at level 3).

## Defaults that are decisions

- **Everything is validated at construction, not at the first sweep.** The `HwAdapter` contract asks for fail-fast, and the reason is what a calibration costs: discovering a missing `BufferIn` partway through a frequency sweep wastes the sweep and leaves half a measurement. Constructing the adapter is the cheap place to find out.

- **The trigger has two accepted spellings, and the first match wins.** `!Trigger` is the standard EPsych/RPvds SoftTrg convention (the `ep_MatlabTrigger` macro used by the shipped calibration circuit); `x_Trigger` is the plain-tag convention used by the TDT template. Accepting both is what lets one adapter serve circuits authored under either.

- **A rate of 1 Hz is refused, not used.** `hw.Module.Fs` cannot represent "unset" — its validators forbid `0` and `NaN` — so it defaults to `1` and a naive `Fs > 0` test passes on a module no backend ever measured. Calibrating a rack at 1 Hz would produce a plausible-looking, entirely wrong transfer function, so construction fails with `stimbridge:InterfaceAdapter:noSampleRate` instead. The same reasoning governs [[stimbridge.RuntimeHost|stimbridge.RuntimeHost-Class-Reference]]'s `sampleRate`.

- **`Fs=0` is the sentinel for "discover", not a rate.** That is what lets an explicit `Fs=97656.25` override discovery without a separate flag.

- **`record` is deliberately left to the base class.** The reference measurement puts an acoustic calibrator on the microphone, so playing anything would contaminate it — and a silent `play_and_record` is exactly right on a duplex device, which every interface satisfying this contract is. Overriding it would only be needed for a backend that can acquire without arming its output.

- **The poll timeout is `nsamps/Fs + 1` second.** One second past the expected duration: long enough for scheduling jitter, short enough that a rack that never triggers reports it rather than hanging the calibration.

- **The response is truncated to the excitation length.** `BufferIn` is read whole and cut to `numel(signal)`, because the device's buffer is sized once and outlives any one sweep.

## Usage

Normally obtained from the host rather than constructed:

```matlab
host    = stimbridge.RuntimeHost('MyExperiment.eprot');
host.connect();
adapter = host.calibrationAdapter();     % first interface exposing the five tags
```

Directly, against a live session's interface:

```matlab
adapter = stimbridge.InterfaceAdapter(RUNTIME.HW);
adapter = stimbridge.InterfaceAdapter(RUNTIME.HW, Fs=97656.25);

Fs       = adapter.sample_rate();
response = adapter.play_and_record(0.1 * randn(1, round(0.5*Fs)));
```

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[stimbridge.RuntimeHost Class Reference|stimbridge.RuntimeHost-Class-Reference]] — builds this adapter, and carries the versioning rule for all three contracts
- [[stimbridge.LogBridge Class Reference|stimbridge.LogBridge-Class-Reference]] — the third contract over the same boundary
- [[hw.Interface Class Reference|hw.Interface-Class-Reference]] · [[hw.Parameter Class Reference|hw.Parameter-Class-Reference]] · [[hw.Module Class Reference|hw.Module-Class-Reference]]
- [[Stimuli-and-Calibration]] · [[Stimgen-Integration]] · [[Hardware-Abstraction-Layer]]
- stimgen itself: <https://github.com/dstolz/stimgen> — including its [calibration documentation](https://github.com/dstolz/stimgen/blob/main/documentation/stimgen_calibration.md)
- Repo doc: [stimgen.md](https://github.com/dstolz/epsych2/blob/master/documentation/stimgen.md)
