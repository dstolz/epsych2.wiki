# Stimulus Generation

> Quick links: [Home](Home) | [Getting Started](Getting-Started) | [Developer Guide](Developer-Guide) | [Reference Index](Reference-Index)

This page maps the current stimulus-generation and calibration layer in EPsych. Use it when you need to prototype signals directly in MATLAB, calibrate output levels, or schedule playback outside the default `ep_ExperimentDesign` -> `epsych.RunExpt` workflow.

## When to use this part of the repo

- Build or inspect stimulus objects directly in MATLAB.
- Run calibration workflows that attach directly to `stimgen.*` objects.
- Drive RPvds-backed stimulus playback from a live `RUNTIME` rather than from a full subject session.
- Understand the newer stimulus-related work that has grown alongside the core runtime.

## Main pieces

| Area | Main classes and tools | What they do |
| --- | --- | --- |
| Single stimuli | `stimgen.Tone`, `stimgen.FMtone`, `stimgen.Noise`, `stimgen.AMnoise`, `stimgen.AttackModNoise`, `stimgen.ClickTrain`, `stimgen.multiTone` | Generate calibrated waveforms with shared timing, windowing, and level behavior. |
| Base abstractions | `stimgen.StimType`, `stimgen.StimPlay` | Provide shared signal properties plus repetition, ISI, and selection-order scheduling. |
| Calibration | `stimgen.StimCalibration`, `Calibrate`, `ep_CalibrationUtil`, `ep_PostCalibrationUtil` | Measure output/reference levels and attach calibration data to newer or legacy workflows. |
| Full playlist GUI | `stimgen.StimGenInterface` | Build a list of `StimPlay` objects, alternate hardware trigger buffers, trigger playback on a timer, and save stimulus-order logs. |
| Single-stimulus GUI | `stimgen.StimGenInterface_Simple` | Use the same hardware-backed idea with one `StimPlay` object and a lighter UI. |

## Current repo highlights

- `stimgen.FMtone` adds frequency-modulated tone generation to the stimulus family.
- `StimType`, `StimPlay`, and `StimCalibration` now expose struct serialization used by the stimgen GUIs.
- `StimGenInterface` and `StimGenInterface_Simple` save playback order to `SGIData_*.mat`.
- The stimgen GUIs support saved configs (`*.sgi`) and saved calibrations (`*.sgc`).
- The full interface discovers selection strategies from `stimselect_*.m`; the published tree includes serial and shuffle selectors.

## What these tools assume

The stimgen GUIs are not generic audio players. They assume a live `RUNTIME` with hardware parameters that look like the published RPvds-backed stimulation path.

In practice, the interfaces expect things like:

- `TrialNumber`
- alternating buffer size and buffer data parameters such as `BufferSize_0`, `BufferSize_1`, `BufferData_0`, and `BufferData_1`
- alternating trigger parameters such as `x_Trigger_0` and `x_Trigger_1`

If those parameters are not present on `RUNTIME.HW`, the GUI may launch but playback will not be meaningful.

## Quick examples

### Prototype a signal directly in MATLAB

```matlab
stim = stimgen.FMtone;
stim.Fs = 48828.125;
stim.Duration = 0.25;
stim.CarrierFrequency = 4000;
stim.ModulationFrequency = 10;
stim.ModulationDepth = 1000;
stim.update_signal;
stim.plot;
```

If you do not need hardware yet, this is the fastest way to inspect the current signal classes and their shared properties.

### Launch the calibration-aware object workflow

```matlab
cal = stimgen.StimCalibration(RUNTIME);
```

With a live `RUNTIME`, the object reads available hardware parameters, adopts the current sample rate, and opens the calibration GUI immediately. Use the legacy calibration GUIs when you need the older RPvds-oriented workflow that existing protocols already expect.

### Launch the stimgen GUIs

```matlab
sgi = stimgen.StimGenInterface(RUNTIME);
sgs = stimgen.StimGenInterface_Simple(RUNTIME);
```

These controllers read hardware parameters from `RUNTIME.HW`, write stimulus buffers through parameter handles, and drive playback on MATLAB timers. Use the full interface for multi-stimulus playlists. Use the simple interface when one `StimPlay` schedule is enough.

## Saved file formats

- `*.sgi`: saved StimGenInterface configuration
  - full interface saves a struct containing `StimPlayObjs` and `Calibration`
  - simple interface saves a single `StimPlayObj`
- `*.sgc`: saved `stimgen.StimCalibration` object
- `SGIData_*.mat`: presentation-order log written when playback stops

The full interface log stores the selected stimuli, presentation order, trigger times, hardware trial numbers, and display names. The simple interface saves the serialized `StimPlayObj` state.

## How this relates to the default EPsych flow

- The default experiment path is still `ep_ExperimentDesign` -> `epsych.RunExpt`.
- The `stimgen.*` layer is a specialized signal-construction and playback subsystem rather than a replacement for protocol design.
- Calibration data can be attached directly to `stimgen.StimType` objects or stored in legacy protocol-linked calibration files depending on your lab's workflow.

## Common gotchas

- `StimCalibration(RUNTIME)` is not a passive object constructor. When given a runtime, it opens the calibration GUI.
- `StimPlay` handles repetitions, ISI ranges, and selection order; if the playback order looks wrong, check the `StimPlay` object before debugging the GUI.
- `StimGenInterface` and `StimGenInterface_Simple` both write stimulus-order logs when playback stops, so stopping a session normally prompts a save path unless you cancel it.
- These tools depend on the current hardware parameter names and are best treated as hardware-aware utilities, not general-purpose sound design widgets.

## Source entry points

- [obj/+stimgen/StimType.m](https://github.com/dstolz/epsych2/blob/master/obj/+stimgen/StimType.m)
- [obj/+stimgen/FMtone.m](https://github.com/dstolz/epsych2/blob/master/obj/+stimgen/FMtone.m)
- [obj/+stimgen/@StimCalibration/StimCalibration.m](https://github.com/dstolz/epsych2/blob/master/obj/+stimgen/@StimCalibration/StimCalibration.m)
- [obj/+stimgen/@StimGenInterface/StimGenInterface.m](https://github.com/dstolz/epsych2/blob/master/obj/+stimgen/@StimGenInterface/StimGenInterface.m)
- [obj/+stimgen/@StimGenInterface_Simple/StimGenInterface_Simple.m](https://github.com/dstolz/epsych2/blob/master/obj/+stimgen/@StimGenInterface_Simple/StimGenInterface_Simple.m)
- [calibration/ep_CalibrationUtil.m](https://github.com/dstolz/epsych2/blob/master/calibration/ep_CalibrationUtil.m)
- [calibration/ep_PostCalibrationUtil.m](https://github.com/dstolz/epsych2/blob/master/calibration/ep_PostCalibrationUtil.m)

## Read next

- [Toolbox Overview](Toolbox_Overview)
- [Architecture Overview](Architecture_Overview)
- [Reference Index](Reference-Index)
