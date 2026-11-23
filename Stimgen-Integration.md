# <img src="images/icons/stimulus-generation.svg" width="26" height="26" alt=""> Stimgen Integration

How EPsych integrates the independent `stimgen` stimulus-generation package: the submodule boundary, the three abstract contracts EPsych implements in `obj/+stimbridge/`, and the release discipline that keeps the seam verifiable. This page is for developers working on either side of the boundary; for the user-facing view of stimuli and speaker calibration see [[Stimuli-and-Calibration]].

## Table of contents

- [stimgen is a separate product](#stimgen-is-a-separate-product)
- [Pinned-commit release discipline](#pinned-commit-release-discipline)
- [The three contracts and their EPsych implementations](#the-three-contracts-and-their-epsych-implementations)
  - [`stimbridge.RuntimeHost`](#stimbridgeruntimehost)
  - [`stimbridge.InterfaceAdapter`](#stimbridgeinterfaceadapter)
  - [Entry point](#entry-point)
- [The StimType signal pipeline](#the-stimtype-signal-pipeline)
- [Logging](#logging)
- [Example assets](#example-assets)
- [See also](#see-also)

## stimgen is a separate product

`stimgen` lives in its own repository — <https://github.com/dstolz/stimgen> — and is attached to epsych2 as a git submodule at `obj/stimgen/` (the package itself is `obj/stimgen/+stimgen/`).

```bash
git clone --recurse-submodules https://github.com/dstolz/epsych2.git
git submodule update --init --recursive     # existing clone
```

Two rules follow from the split:

1. **stimgen has zero dependency on EPsych.** Never add `epsych.*` or `hw.*` references inside `obj/stimgen/` — the package must stay usable standalone. All translation between the two worlds lives in `obj/+stimbridge/`; nothing inside stimgen names an EPsych type.
2. **Edits under `obj/stimgen/` belong to the stimgen repo.** Commit them there; bumping the submodule pointer in epsych2 is a separate, deliberate commit:

```bash
git submodule update --remote obj/stimgen   # pull latest stimgen main
git add obj/stimgen && git commit           # record the new pin in epsych2
```

> ⚠️ **Nothing inside `obj/stimgen/` may name an EPsych type.** stimgen must stay usable standalone, so every `epsych.*` / `hw.*` reference belongs in `obj/+stimbridge/`. And an edit under `obj/stimgen/` is a commit in the *stimgen* repository — bumping the pointer here is a separate, deliberate commit.

If the submodule is not checked out, `epsych_startup` warns — and this matters, because protocols containing `'StimType'` parameters then load with silently degraded placeholder structs rather than failing outright.

## Pinned-commit release discipline

The submodule pins an exact commit, and stimgen releases independently. Two mechanisms keep that honest:

- **`epsych.SelfTest` check A3** ([obj/+epsych/@SelfTest/checkEnvironment.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bepsych/%40SelfTest/checkEnvironment.m)) verifies the pinned stimgen still satisfies the stimbridge contract: it fails if stimgen has added an abstract method that `stimbridge.RuntimeHost`, `stimbridge.InterfaceAdapter`, or `stimbridge.LogBridge` does not yet implement — the situation where every construction would fail at runtime. The log-seam half of the check is guarded on the pinned stimgen actually defining `stimgen.LogSink`, so a commit predating that seam still passes.
- **`EPsychInfo.stimgenChksum`** ([helpers/@EPsychInfo/EPsychInfo.m](https://github.com/dstolz/epsych2/blob/master/helpers/%40EPsychInfo/EPsychInfo.m)) records the pinned commit, and `EPsychInfo.meta.StimgenChecksum` carries it into saved session metadata alongside the EPsych checksum — so any dataset can be traced to the exact stimulus-generation code that produced it.

> ⚠️ **A new abstract method on a `stimgen` contract makes the `stimbridge` subclass unconstructable.** Anything added to `stimgen.HardwareHost`, `stimgen.calibration.HwAdapter`, or `stimgen.LogSink` must be concrete with a safe default, or every construction fails at runtime. Self-Test check A3 is the tripwire; run it after bumping the submodule pointer.

Because stimgen is pinned and documented in its own repo, this wiki does not duplicate its class inventory or per-class docs; use `stimgen.StimType.list` or the [stimgen documentation index](https://github.com/dstolz/stimgen/tree/main/documentation).

## The three contracts and their EPsych implementations

stimgen defines three abstract classes that a host application implements. EPsych's implementations are the entire seam:

| stimgen contract | EPsych implementation | What it maps |
|---|---|---|
| `stimgen.HardwareHost` | [`stimbridge.RuntimeHost`](https://github.com/dstolz/epsych2/blob/master/obj/%2Bstimbridge/RuntimeHost.m) | Wraps `epsych.Runtime`/`epsych.Protocol` for `stimgen.StimPlayer` and `stimgen.calibration.CalibrationGui` |
| `stimgen.calibration.HwAdapter` | [`stimbridge.InterfaceAdapter`](https://github.com/dstolz/epsych2/blob/master/obj/%2Bstimbridge/InterfaceAdapter.m) | Play-and-record over a single `hw.Interface` for `stimgen.calibration.Engine` |
| `stimgen.LogSink` | [`stimbridge.LogBridge`](https://github.com/dstolz/epsych2/blob/master/obj/%2Bstimbridge/LogBridge.m) | Routes `stimgen.util.vprintf` into the EPsych session log; installed by `epsych_startup` |

### `stimbridge.RuntimeHost`

Holds a `Protocol` (object or loaded from an `.eprot` path) and an `epsych.Runtime`. Its methods are the host-neutral vocabulary stimgen GUIs speak:

- `loadProtocol(protocolInput)` / `hasProtocol()` / `protocolName()`
- `connect()` — builds a Runtime from the protocol's interfaces and connects each one; `release()` drops the Runtime
- `setMode(name)` — maps `"Preview"`/`"Idle"` onto `hw.DeviceState` and sets it on every interface
- `findParameter(name)` — resolves across all interfaces via `Runtime.find_parameter`
- `connectionState()` — `"None" | "Ready" | "Partial" | "NotConnected"`
- `sampleRate()` — first connected module reporting a real rate (`Fs > 1`; `hw.Module.Fs` cannot represent "unset", so 1 Hz means unreported)
- `calibrationAdapter()` — constructs a `stimbridge.InterfaceAdapter` for the first interface exposing the required tags; falls back to a base-workspace `RUNTIME` left by a live session

### `stimbridge.InterfaceAdapter`

Implements `sample_rate()` and `play_and_record(signal)` over one `hw.Interface`. At construction it resolves five required `hw.Parameter` handles and errors immediately if any is absent:

| Tag | Type / Access | Role |
|---|---|---|
| `BufferSize` | Integer, Write | Number of samples to play/record |
| `BufferOut` | Buffer, Write | Output waveform |
| `!Trigger` (or `x_Trigger`) | Boolean, Write | Start pulse (1 → 0) |
| `BufferIndex` | Integer, Read | Acquisition progress counter |
| `BufferIn` | Buffer, Read | Recorded microphone signal |

The sample rate is discovered from the first module with a device-assigned rate (or overridden with `Fs=`); construction fails rather than silently calibrating at the 1 Hz module default.

### Entry point

`epsych.calibrate` (also RunExpt's **Utilities > StimGen > Calibration GUI...**, beside **Stimulus Player...**, **Stimulus Inspector...** and **Spot Check...**) assembles the `RuntimeHost` and calibration engine so callers never wire the seam by hand:

```matlab
epsych.calibrate                          % opens with host attached, no hardware
epsych.calibrate('MyExperiment.eprot')    % loads, connects, sets Preview
```

Everything else in EPsych consumes stimgen as a plain library: `hw.Parameter`, `epsych.Protocol`, and the Protocol Designer treat `stimgen.StimType` as a first-class parameter value type (`Type='StimType'`, supported on every backend — see [[Hardware-Abstraction-Layer]]).

Two runtime behaviors of a `StimType` parameter matter at the trial boundary, both on the EPsych side of the seam:

- **The stimulus regenerates on every dispatch, but is uploaded only when it changed.** `hw.TDT_RPcox` and `hw.TDT_Synapse` compare the generated samples, in single precision, with what the tag was last sent and leave the transfer out when they match (`SkipUnchangedStimulus`, on by default) — about 278 ms per second of stimulus on the RZ6. A stimulus that draws new samples each time is still uploaded each time. Turn it off for a circuit that writes into its own stimulus buffer.
- **The trial record holds the live stimulus object by default.** It is a handle, so every record of a session shows the stimulus as it is at save time, and the journal serializes it whole on every trial. The study setting `RecordStimulusSettings` records `stimgen.StimType.toStruct` instead — class, name and every user property, without the samples ([[Data-and-Save-Functions]]).

## The StimType signal pipeline

Every stimulus subclass implements `update_signal()`; the base class provides the rest. On every update the order is (verified in e.g. [stimgen.Tone](https://github.com/dstolz/stimgen/blob/main/%2Bstimgen/Tone.m)):

```
update_signal()            subclass generates the raw waveform into Signal
  → apply_normalization()  scale to [-1, 1]
  → apply_calibration()    SPL → voltage: optional EQ filter, renormalize, LUT gain
  → apply_gate()           cosine-squared onset/offset window
  → Signal                 final waveform
```

**Calibration precedes gating deliberately.** `apply_calibration` renormalizes the (possibly filtered) waveform before scaling it to the lookup-table voltage — if the gate ramp had already been applied, that renormalization would undo it. The EQ filter is applied group-delay-aligned to the *ungated* signal, and the gate then runs last, guaranteeing the delivered waveform still starts and ends on clean cos² ramps. This order is owned by stimgen; treat [its documentation](https://github.com/dstolz/stimgen/tree/main/documentation) as authoritative.

> ⚠️ **Calibration must precede gating.** `apply_calibration` renormalizes the (possibly filtered) waveform before scaling it to the lookup-table voltage — applying the gate first means that renormalization undoes the ramp. Reordering this pipeline silently changes what comes out of the speaker; the order is owned by stimgen.

Two safety behaviors inside `apply_calibration` are worth knowing when debugging: it warns when the computed output voltage exceeds 10 V, and filter-based calibration refuses to run at a sample rate the filter was not designed for — dropping `Signal` entirely rather than letting a half-processed, uncalibrated waveform be played.

## Logging

stimgen vendors its own logger, `stimgen.util.vprintf` — code inside `obj/stimgen/` calls that, never the bare `vprintf`, because stimgen cannot name an EPsych function. `epsych_startup` installs `stimbridge.LogBridge` as stimgen's log sink, so in any EPsych session those messages land in the same daily `.error_logs/` file as everything else, attributed to their own stimgen call sites. The bridge also defers its verbosity check to `granary.isEnabled`, which makes that the single interpreter of `GVerbosity` across both code bases rather than two gates that happen to agree.

Only when stimgen runs standalone, with no host to install a sink, does it fall back to `fullfile(tempdir,'stimgen_error_logs')`.

`epsych.SelfTest` check **A6 (stimgen logging)** verifies this end to end: it pushes a marker through `stimgen.util.vprintf` and confirms the session log grew, so it proves the bridge works rather than merely reporting that it exists. It warns rather than fails when the pinned stimgen predates the seam — the session still runs, the messages just go to the tempdir fallback. (Check A4 is EPsych's own log-file probe, a separate thing.)

## Example assets

The demo protocol and TDT circuit files stayed in epsych2 at [examples/stimgen/](https://github.com/dstolz/epsych2/tree/master/examples/stimgen) because the `.eprot` files deserialize into `epsych.Protocol` objects and the `.rcx` circuits are TDT-specific — neither is usable from standalone stimgen. The circuit parameter contracts are in [examples/stimgen/README.md](https://github.com/dstolz/epsych2/blob/master/examples/stimgen/README.md).

## See also

- [[Stimuli-and-Calibration]] — user-level workflow (StimPlayer, calibration GUI)
- [[Hardware-Abstraction-Layer]] — the `hw.Interface`/`hw.Parameter` layer the adapters wrap
- [[Runtime-and-Events]] — the `epsych.Runtime` object `RuntimeHost` builds on
- Repo docs: [documentation/stimgen.md](https://github.com/dstolz/epsych2/blob/master/documentation/stimgen.md), [Architecture_Overview.md](https://github.com/dstolz/epsych2/blob/master/documentation/overviews/Architecture_Overview.md)
- stimgen docs: [documentation index](https://github.com/dstolz/stimgen/tree/main/documentation)
