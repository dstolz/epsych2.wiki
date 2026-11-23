# <img src="images/icons/calibration.svg" width="26" height="26" alt=""> Stimuli and Calibration

This page covers designing auditory stimuli with the `stimgen` package, previewing and banking them with `stimgen.StimPlayer`, and calibrating your speakers so that requested dB SPL levels are accurate. It is written for experimenters; developer-level integration detail lives in [[Stimgen-Integration]].

## Table of contents

- [What stimgen provides](#what-stimgen-provides)
- [StimPlayer: building and previewing stimulus banks](#stimplayer-building-and-previewing-stimulus-banks)
- [Why calibrate](#why-calibrate)
- [Running a calibration with epsych.calibrate](#running-a-calibration-with-epsychcalibrate)
- [Spot-checking a stimulus before a session](#spot-checking-a-stimulus-before-a-session)
- [How stimuli use calibration files (SPL → voltage)](#how-stimuli-use-calibration-files-spl--voltage)
- [Troubleshooting](#troubleshooting)
- [See also](#see-also)

## What stimgen provides

Stimulus generation in EPsych is handled by **stimgen**, a standalone toolbox that lives in its own repository ([dstolz/stimgen](https://github.com/dstolz/stimgen)) and is attached to EPsych as a git submodule at `obj/stimgen/`. If you cloned EPsych without `--recurse-submodules`, run `git submodule update --init --recursive` — `epsych_startup` warns you if the submodule is missing, and without it protocols containing stimulus parameters load with degraded placeholder values (see [[Installation-and-Setup]]).

stimgen lets you:

- Define waveforms as MATLAB objects — tones, noise, click trains, FM tones, AM noise, swept sines, sound files, and more. Every stimulus class inherits from `stimgen.StimType` and shares common properties (`SoundLevel`, `Duration`, `Fs`, `ApplyCalibration`, `ApplyWindow`).
- Scale those waveforms with measured acoustic calibration data so a requested `SoundLevel` in dB SPL is what actually comes out of the speaker.
- Present stimuli through MATLAB preview audio (your computer speakers) or through experiment hardware.

A minimal example:

```matlab
tone = stimgen.Tone;
tone.Frequency = 4000;      % Hz
tone.SoundLevel = 60;       % dB SPL (meaningful once calibration is attached)
tone.update_signal;
tone.play                   % preview through the computer speakers
```

To present a family of related stimuli (e.g., a frequency × level grid), assign vector values to the relevant properties and use the variant-selection controls on `stimgen.StimType` (`VariantSelectionMode`, `VariantCombinationMode`).

**Stimulus-type catalog:** the set of built-in classes evolves with the stimgen repository, so it is not duplicated here. See [stimgen_StimTypes.md](https://github.com/dstolz/stimgen/blob/main/documentation/stimgen_StimTypes.md) for the full property reference of each class, and the [stimgen documentation index](https://github.com/dstolz/stimgen/tree/main/documentation) for everything else. Within a protocol, stimuli appear as parameters of type `StimType` — see [[Designing-Protocols]].

## StimPlayer: building and previewing stimulus banks

`stimgen.StimPlayer` is the current stimulus-bank editor and player (it replaced the older `StimGenInterface` GUIs):

```matlab
stimgen.StimPlayer
```

From a session window, **Utilities → StimGen → Stimulus Player...** opens the same tool (and **Utilities → StimGen → Stimulus Inspector...** opens `stimgen.StimInspector`). Launched that way it still opens *offline*, unattached to the session's hardware — it plays through the sound card, not the rig.

![stimgen.StimPlayer with a stimulus bank](images/StimPlayer.png)

*The bank list is on the left; selecting an entry generates the property editor on the right from the stimulus class itself, and plots the current waveform above. The status bar reports whether hardware playback is available — here `HW: speaker preview only`, because no host was attached.*

Use it to:

- Create and edit a bank of stimuli, each editable through an auto-generated property editor.
- Preview any stimulus through the computer speakers, with or without hardware attached.
- Save and reload stimulus banks as `.spl` files.
- Inspect a single stimulus in detail — waveform, spectrum, spectrogram, THD and signal metrics — via the StimInspector window.

`StimPlayer` optionally accepts a hardware host for playback through experiment hardware; omit it for speaker-preview-only operation. Hardware playback requires the loaded protocol to expose a specific set of RPvds circuit parameters — if they are missing, the GUI still opens but only speaker preview is available. See [stimgen_StimPlayer.md](https://github.com/dstolz/stimgen/blob/main/documentation/stimgen_StimPlayer.md) and [stimgen_TDT_RPvds.md](https://github.com/dstolz/stimgen/blob/main/documentation/stimgen_TDT_RPvds.md) for the exact contract; demo protocol/config/circuit assets are in [examples/stimgen/](https://github.com/dstolz/epsych2/tree/master/examples/stimgen).

## Why calibrate

Calibration measures the relationship between the voltage your hardware outputs and the SPL it produces at the speaker or earphone. Without it, there is no reliable way to know what level a stimulus is actually delivered at. A calibration session produces a **`.esgc` file**. `.sgc` files are *not* loadable — the engine rejects them with `stimgen:calibration:Engine:wrongFormat` and you must recalibrate. When a stimulus loads a `.esgc` file, requested dB SPL levels are converted to the correct drive voltages automatically.

> ⚠️ **Only `.esgc` files load; the older `.sgc` format is rejected outright.** The engine raises `stimgen:calibration:Engine:wrongFormat` rather than guessing — an old `.sgc` means recalibrating, not converting.

> 🔑 **Without a calibration file, `SoundLevel` in dB SPL is a request nobody honours.** Calibration is what turns a requested level into the drive voltage that actually produces it. Until then the number is nominal.

You need:

- A **measurement microphone** positioned where sound level matters (at the animal's ear, or in the delivery tube).
- An **acoustic calibrator** (pistonphone/sound level calibrator, e.g. 94 dB SPL at 1000 Hz) to measure microphone sensitivity.
- The **speaker or earphone** driven through the same amplifier chain you use experimentally.
- A protocol file (`.eprot`) that includes the calibration-capable hardware interface.

## Running a calibration with epsych.calibrate

`epsych.calibrate` is the EPsych entry point for speaker calibration. It opens `stimgen.calibration.CalibrationGui` already wired to EPsych hardware (via the `stimbridge` adapters), so you never assemble the pieces by hand:

```matlab
epsych.calibrate                        % opens with the host attached, no hardware yet
epsych.calibrate('MyExperiment.eprot')  % loads the protocol, connects, sets Preview
```

The same window is reachable from RunExpt's **Utilities > StimGen > Calibration GUI...** menu (disabled while a session is running, because calibration drives the hardware into Preview mode). Without a protocol, connect from the GUI's **File > Initialize Runtime From Protocol...** menu, or use **Hardware > Attach Adapter** to borrow a live session's `RUNTIME`.

![The calibration GUI before hardware is attached](images/CalibrationGui.png)

*Opened with `epsych.calibrate` and no protocol. Every measurement button is greyed and the status line reads "No adapter attached. Initialize Runtime From Protocol, then Attach Adapter" — this is what "calibration buttons stay disabled" looks like. Load an `.eprot` from the File menu and the buttons enable; results then fill the response, spectrum, and transfer-curve axes on the right.*

The typical GUI workflow (see the [full walkthrough](https://github.com/dstolz/stimgen/blob/main/documentation/stimgen_calibration.md) for every step and option):

1. **Connect hardware** — load your `.eprot` via the File menu; the status bar reports when the adapter is attached and the calibration buttons enable.
2. **Set parameters** — Reference Level (e.g. 94 dB) and Reference Frequency (e.g. 1000 Hz) to match your calibrator, plus Normative Level and Excitation Voltage.
3. **Measure Reference** — with the calibrator seated on the microphone, click **Measure Reference**. Nothing is played; the software records the calibrator tone and computes microphone sensitivity (V/Pa).
4. **Measure Background** (optional, recommended) — with the calibrator removed and the rig in its normal state, records the noise floor: broadband level (unweighted and A-weighted), band levels, tonal components (with mains-hum detection), and acquisition health.
5. **Calibrate Tones** — sweeps a frequency vector (default: 50-point log sweep to Nyquist) and builds the SPL-to-voltage lookup table.
6. **Test Tones** — the verification step: plays tones at the voltages the table asks for at interpolated frequencies and levels, measures them, and reports PASS/FAIL against a 3 dB tolerance. The result is stored in the saved file.
7. Optional extras — **Calibrate Clicks**, **Calibrate Swept Sine** (broadband transfer function), **Design Filter** (equalization FIR), and **Test Filter**.
8. **File > Save .esgc** — use a filename that identifies the rig and date, e.g. `Rig3_earphone_2026-08-08.esgc`.

> 🔑 **Do not skip step 6.** **Test Tones** is the only step that checks the lookup table against reality — it plays at the voltages the table asks for, measures what comes out, and reports PASS/FAIL against a 3 dB tolerance. The verdict is stored in the `.esgc`, so the file documents its own trustworthiness.

Calibration can also be scripted headlessly through `stimgen.calibration.Engine` — see the [programmatic workflow](https://github.com/dstolz/stimgen/blob/main/documentation/stimgen_calibration.md#workflow-2-programmatic).

## Spot-checking a stimulus before a session

A calibration answers *what voltage produces 70 dB SPL at 4 kHz?* It does not answer *does the stimulus about to run in this experiment actually come out of the speaker the way it was asked for?* — a question about a whole waveform rather than a table point, asked minutes before a session rather than during a calibration. **Utilities → StimGen → Spot Check...** (`stimgen.SpotCheck`) is that check: load the stimulus, press Run, and read one number — how far the level that came back is from the level requested. It plays and records through the same acquisition path a calibration uses, shows the two waveforms and spectra side by side, and opens a Stimulus Inspector on each.

Like the Stimulus Player it opens over a bare host, offline until the rig is attached, and like the Calibration GUI it is **disabled while a session is running**, because it plays through the rig. See stimgen's [SpotCheck documentation](https://github.com/dstolz/stimgen/blob/main/documentation/stimgen_SpotCheck.md).

## How stimuli use calibration files (SPL → voltage)

Every `stimgen.StimType` carries:

- a `Calibration` property (a `stimgen.StimCalibration` wrapper holding the loaded calibration data), and
- an `ApplyCalibration` logical flag (default `true`).

When a calibrated stimulus generates its signal, `apply_calibration` asks the calibration for the drive voltage that produces the requested `SoundLevel` — the same lookup you can make yourself:

```matlab
eng = stimgen.calibration.Engine.load('Rig3_earphone_2026-08-08.esgc');
V = eng.compute_adjusted_voltage("tone", 4000, 70);   % volts for a 4 kHz tone at 70 dB SPL
```

Which lookup table answers depends on the stimulus class's `CalibrationType` (`"tone"`, `"noise"`, or `"click"`); if an equalization filter was designed, it is applied to the waveform before level scaling, without shifting the stimulus in time. You normally never call any of this manually — assign the `.esgc` file to the stimulus (in StimPlayer, the ProtocolDesigner's stimulus editor, or code) and the scaling happens on every signal update.

> ⚠️ **A calibration belongs to one rig at one sample rate.** Speaker, amplifier chain, microphone position, and hardware sample rate are all baked in — change any of them and recalibrate. Keep one `.esgc` per rig, named for the rig and the date. An equalization filter run at a rate it was not designed for is refused (`stimgen:util:filterRateMismatch`) rather than silently mis-equalizing.

Practical notes:

- A calibration is specific to a rig: speaker, amplifier chain, microphone position, and hardware sample rate. Recalibrate when any of those change, and keep per-rig files.
- Equalization filters are sample-rate bound. Running a filter at a different rate than it was designed for is refused (`stimgen:util:filterRateMismatch`) rather than silently mis-equalizing; the same measured calibration can be re-fitted for a new rate without re-measuring.
- The saved `.esgc` records its own verification runs (`toneTest`, `filterTest`) and background capture, so the file documents how trustworthy it is.

## Running the equalizer in hardware

`apply_calibration` renormalizes the filtered waveform before scaling it, so in software an equalization filter never changes the output *level* — only its shape. A hardware chain that convolves the taps itself (an RPvds `FIR` fed from a noise source, say) has no renormalization step, so the filter's insertion gain lands straight on the level. `Engine.filter_level_reference` does that accounting once:

```matlab
r = eng.filter_level_reference(1);        % source: 1 V RMS spectrally white noise
```

It returns the same correction in two forms — `r.scale`, a linear factor, and `r.unityGainSpl`, the dB SPL the *unscaled* taps produce at unity gain. In `CalibrationGui` the pair appears as the **Unity-Gain Noise Level** readout, e.g. `72.7 dB SPL (×0.232)`.

> ⚠️ **Anchor the hardware gain to one of them, never both.** `unityGainSpl = NormativeValue − 20·log10(scale)`, so the two are one correction in different units. Either scale the taps (or a trim constant) by `r.scale` and drive the gain from the Normative Value, **or** leave the taps alone and drive it from `r.unityGainSpl`. Doing both applies the insertion gain twice — with the figures above, everything plays 12.7 dB too quiet. See the application note [Equalizer level applied twice in hardware](https://github.com/dstolz/stimgen/blob/main/documentation/calibration_notes/equalizer_hardware_level_double_correction.md).

`Copy Filter Coefficients` exports the taps unscaled, and `r.scale` moves with every `design_filter` — so whichever constant your circuit uses, refresh it after each redesign. The 1 V figure assumes a spectrally white source; pass the actual waveform to `filter_level_reference` when the source is shaped or band-limited ahead of the FIR.

## Troubleshooting

- **Calibration buttons stay disabled** — the loaded protocol does not meet the hardware requirements; see the [CalibrationGui reference](https://github.com/dstolz/stimgen/blob/main/documentation/stimgen_CalibrationGui.md) for the interface contract.
- **`noReferenceTone` error at Measure Reference** — the calibrator is off, not seated, or the microphone is not reaching the acquisition input. The software refuses to store a sensitivity derived from noise.
- **Everything plays about 13 dB too quiet through a hardware FIR** — the equalizer's level correction has been applied twice: once as `r.scale` and again as `r.unityGainSpl`. Use one anchor or the other; see [Running the equalizer in hardware](#running-the-equalizer-in-hardware).
- **Logs** — stimgen's messages go into EPsych's own daily `.error_logs/` file, routed there by the log bridge `epsych_startup` installs, so a StimPlayer or calibration failure is diagnosed from the same log as everything else (**Help → Diagnostics → Open Current Error Log**). Only standalone stimgen, with no EPsych host, falls back to `fullfile(tempdir,'stimgen_error_logs')` — and the RunExpt self-test says which of the two is in effect. See [[Troubleshooting]].

## See also

- [[Designing-Protocols]] — putting `StimType` parameters into a protocol
- [[Running-a-Session]] — where calibration fits in the session workflow
- [[Stimgen-Integration]] — how EPsych and stimgen connect (developer detail)
- [stimgen overview](https://github.com/dstolz/stimgen/blob/main/documentation/stimgen_overview.md) and [documentation/stimgen.md](https://github.com/dstolz/epsych2/blob/master/documentation/stimgen.md) in the repositories
