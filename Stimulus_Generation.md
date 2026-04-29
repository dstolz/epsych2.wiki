# Stimulus Generation

> Quick links: [Home](Home) | [Getting Started](Getting-Started) | [Developer Guide](Developer-Guide) | [Reference Index](Reference-Index)

This page maps the current stimulus-generation and calibration layer in EPsych. Use it when you need to prototype signals, calibrate output levels, or schedule stimulus playback outside the default `ep_ExperimentDesign` -> `epsych.RunExpt` workflow.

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
| Full playlist GUI | `stimgen.StimGenInterface` | Build a list of stimuli, write hardware buffers, trigger playback on a timer, and save stimulus-order logs. |
| Single-stimulus GUI | `stimgen.StimGenInterface_Simple` | Use the same hardware-backed idea with one `StimPlay` object and a lighter UI. |

## Current repo highlights

- `stimgen.FMtone` adds frequency-modulated tone generation to the stimulus family.
- `StimType`, `StimPlay`, and `StimCalibration` now expose struct serialization used by the stimgen GUIs.
- `StimGenInterface` and `StimGenInterface_Simple` save playback order to `SGIData_*.mat`.
- The stimgen GUIs support saved configs (`*.sgi`) and saved calibrations (`*.sgc`).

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

With a live `RUNTIME`, the object reads available hardware parameters, adopts the current sample rate, and opens the calibration GUI. Use the legacy calibration GUIs when you need the older RPvds-oriented workflow that existing protocols already expect.

### Launch the stimgen GUIs

```matlab
sgi = stimgen.StimGenInterface(RUNTIME);
sgs = stimgen.StimGenInterface_Simple(RUNTIME);
```

These controllers read hardware parameters from `RUNTIME.HW`, write stimulus buffers through parameter handles, and drive playback on MATLAB timers. Use the full interface for multi-stimulus playlists. Use the simple interface when one `StimPlay` schedule is enough.

## How this relates to the default EPsych flow

- The default experiment path is still `ep_ExperimentDesign` -> `epsych.RunExpt`.
- The `stimgen.*` layer is a specialized signal-construction and playback subsystem rather than a replacement for protocol design.
- Calibration data can be attached directly to `stimgen.StimType` objects or stored in legacy protocol-linked calibration files depending on your lab's workflow.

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
