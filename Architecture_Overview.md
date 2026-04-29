# EPsych Architecture Overview

> Quick links: [Home](Home) | [Getting Started](Getting-Started) | [Developer Guide](Developer-Guide) | [Reference Index](Reference-Index)

This document is a high-level map of the EPsych repository for developers and advanced users who need to understand where functionality lives and how the major pieces relate to each other.

## Design goals reflected in the codebase

EPsych is not a greenfield framework with a single centralized abstraction. It is an evolved toolbox that combines:

- legacy procedural MATLAB code
- GUIDE-era GUIs
- TDT ActiveX integration utilities
- newer object-oriented runtime components
- stand-alone stimulus and calibration utilities
- stand-alone camera and peripheral helpers
- experiment-specific helper functions and utilities

That mixed structure is the key architectural fact to understand before making changes.

## One architectural detail matters more than it first appears

The modern session controller is not a monolith. `epsych.RunExpt` holds GUI state, selected subjects, and callback names, but the actual session lifecycle is delegated into callback functions and timer hooks.

In the current codebase:

- `RunExpt.CONFIG` stores per-subject protocol file paths and subject metadata.
- `RunExpt.FUNCS` stores the configured save function, add-subject function, box GUI function, and timer callback names.
- `RunExpt.ExptDispatch` loads protocol files, chooses the hardware backend, creates `epsych.Runtime`, and starts the timer.
- `PsychTimerStart`, `PsychTimerRunTime`, `PsychTimerStop`, and `PsychTimerError` delegate into the configured `FUNCS.TIMERfcn.*` functions.

That callback indirection is part of the architecture, not just a convenience feature. If a runtime behavior seems to come from `RunExpt` but is hard to find there, the next place to look is usually `runtime/timerfcns/` or `runtime/savefcns/`.

## Top-level layout

### `obj/+epsych/`

Newer object-oriented EPsych APIs and runtime entry points live here.

Important pieces include:

- `epsych.RunExpt`: the main session GUI/controller used to configure and run experiments
- `epsych.Runtime`: the central runtime state container used while a session is active
- `epsych.Helper`: the event hub that declares `NewData`, `NewTrial`, and `ModeChange`
- additional object-oriented utilities that are gradually replacing older procedural flows

### `obj/+hw/`

Hardware abstraction classes live here.

Two important runtime paths are visible in the current code:

- `hw.TDT_Synapse`: interface for Synapse-backed workflows
- `hw.TDT_RPcox`: interface for RPvds/RPco.x-backed workflows

This separation matters because the same high-level EPsych session flow may initialize different hardware backends depending on what is available and how the protocol is configured.

### `design/`

Experiment and protocol authoring tools live here.

Key responsibilities:

- defining protocol structure
- configuring module aliases and hardware mappings
- setting options such as trial selection, connection type, and OpenEx usage
- compiling or preparing protocol definitions for runtime use

Examples:

- `ep_ExperimentDesign.m`
- `ep_CompileProtocol.m`
- `ep_struct2protocol.m`

### `obj/+gui/`

Reusable GUI classes live here.

Important pieces include:

- parameter editors such as `gui.Parameter_Control` and `gui.Parameter_Update`
- live displays such as `gui.History`, `gui.Performance`, and `gui.PsychPlot`
- small but important support classes such as `gui.PhaseSelector` and `gui.StaircaseTraining`

### `runtime/`

Runtime execution helpers, callbacks, timer support, save functions, and experiment services live here.

This area is responsible for work that happens once a session is running, such as:

- timer-driven updates
- data collection helpers
- hardware initialization helpers
- runtime save and cleanup logic
- trial selection and per-trial bookkeeping

Examples:

- `runtime/helpers/SetupDAexpt.m`
- `runtime/helpers/SetupRPexpt.m`
- `runtime/timerfcns/ep_TimerFcn_Start.m`
- `runtime/timerfcns/ep_TimerFcn_RunTime.m`
- `runtime/timerfcns/ep_TimerFcn_Stop.m`
- `runtime/savefcns/ep_SaveDataFcn.m`
- `runtime/savefcns/`
- `runtime/timerfcns/`

### `obj/+stimgen/`

The newer stimulus-generation layer lives here.

This area is responsible for:

- signal objects such as `stimgen.Tone`, `stimgen.FMtone`, `stimgen.Noise`, and `stimgen.ClickTrain`
- playlist scheduling through `stimgen.StimPlay`
- hardware-backed playback GUIs such as `stimgen.StimGenInterface` and `stimgen.StimGenInterface_Simple`
- calibration-aware signal construction through `stimgen.StimCalibration`

### `TDTfun/`

Low-level or lower-level TDT integration utilities live here.

This directory contains helpers for:

- connecting to OpenDeveloper and RPco.x interfaces
- reading TDT device and tank metadata
- working with tags, RPvds circuits, and TDT-specific file structures

Think of this area as a utility layer beneath the higher-level runtime and hardware abstractions.

### `helpers/`

General utilities and support classes live here.

This includes:

- formatting and logging helpers such as `vprintf`
- GUI helpers
- utility functions used across many parts of the codebase
- support classes such as `EPsychInfo`, `VlcRecorder`, and `VlcRecorderGroup`

### `calibration/`

Calibration GUIs and calibration-related workflows live here.

This area matters when protocols or stimulus generation depend on calibrated hardware or output levels.

### `obj/+peripherals/`

Stand-alone device helpers live here.

Examples include:

- `peripherals.WebcamRecorder` for MATLAB-native video capture
- `peripherals.NanoMotorControl` and `peripherals.NanoMotorControlGUI` for commutator control
- device-specific wrappers that are useful beside, not necessarily inside, the main experiment runtime

### `runtime/ephys/`

This is a legacy electrophysiology path centered on `ep_EPhys.m`.

It still matters if your lab maintains an OpenEx-style workflow, but it sits beside the newer `epsych.RunExpt` and `epsych.Runtime` path rather than beneath it.

### `documentation/`

Human-facing documentation lives here.

Use this directory for:

- user walkthroughs
- focused feature notes
- developer-facing overviews such as this document

## Core runtime flow

At a high level, a typical EPsych session looks like this:

1. A protocol is created or edited using `ep_ExperimentDesign()` and saved as a `.prot` file.
2. `epsych.RunExpt` loads or builds a `*.config` session setup and resolves the configured callback names.
3. `ExptDispatch` reloads each saved `.prot` file from disk, normalizes the trial-selection callback, and resets `epsych.Runtime`.
4. EPsych decides which hardware path to use.
5. Hardware is initialized through `hw.TDT_Synapse` or `hw.TDT_RPcox`.
6. `CreateTimer` builds the main `PsychTimer`.
7. `PsychTimerStart` calls the configured start callback, initializes `RUNTIME.TRIALS`, and optionally launches the configured behavior GUI.
8. The runtime callback loop updates parameters, collects data, broadcasts events, and selects the next trial.
9. The session stops, cleanup runs, the stop callback sets hardware idle, and the configured save callback is invoked.

That sequence describes the default session path. The repository also contains stand-alone stimulus, recording, and peripheral utilities that can be used without running a full subject session.

## Hardware path selection

The codebase currently reflects multiple hardware execution paths.

### OpenEx or Synapse-style path

In newer object-oriented runtime code, the session checks whether `Synapse.exe` is running and may choose a Synapse-backed interface.

Relevant components:

- `hw.TDT_Synapse`
- OpenDeveloper-related helpers in `TDTfun/`

### Direct RPvds path

If Synapse is not in use, the runtime can initialize RPvds modules directly through the RPco.x path.

Relevant components:

- `hw.TDT_RPcox`
- `TDTRP`
- protocol module metadata loaded from the saved `*.prot` file

The practical implication is that protocol metadata and runtime assumptions must stay compatible with both higher-level experiment logic and the underlying hardware access path.

### Legacy ephys path

The repository also contains a legacy GUIDE controller under `runtime/ephys/ep_EPhys.m`. It is a separate branch with its own assumptions about tanks, protocols, and TDT connectivity. Treat it as parallel to the newer `RunExpt` path rather than as an implementation detail beneath it.

## Protocol model

Protocols are a central abstraction in EPsych.

In practice, a protocol captures:

- experiment modules and aliases
- parameter values and trial definitions
- runtime options such as connection type and OpenEx usage
- references to RPvds files or buffers
- trial selection and compile-time behavior

Several parts of the codebase depend on protocol structures being stable, so changes to protocol fields tend to have wide impact.

## Practical guidance for contributors

### If you are changing experiment startup or runtime behavior

Look first at:

- `obj/+epsych/@RunExpt/`
- `obj/+epsych/@RunExpt/ExptDispatch.m`
- `obj/+epsych/@RunExpt/PsychTimerStart.m`
- `obj/+epsych/@Runtime/Runtime.m`
- `runtime/helpers/`
- `runtime/timerfcns/`
- `runtime/savefcns/`

### If you are changing protocol loading or compilation

Look first at:

- `design/ep_ExperimentDesign.m`
- `design/ep_CompileProtocol.m`
- `design/ep_struct2protocol.m`

### If you are changing hardware integration

Look first at:

- `obj/+hw/`
- `TDTfun/`
- any runtime helper that prepares DA or RP interfaces

### If you are changing reusable GUI components

Look first at:

- `obj/+gui/`
- [Customized GUI Instructions](Customized_GUI_Instructions)
- any task GUI that composes those shared controls

### If you are changing stimulus generation or calibration

Look first at:

- `obj/+stimgen/`
- `calibration/`
- [Stimulus Generation](Stimulus_Generation)

### If you are changing recording or peripheral utilities

Look first at:

- `obj/+peripherals/`
- `helpers/@VlcRecorder/`
- `helpers/@VlcRecorderGroup/`
- [Recording and Peripherals](Recording_and_Peripherals)

### If you are maintaining the legacy electrophysiology path

Look first at:

- [runtime/ephys/ep_EPhys.m](https://github.com/dstolz/epsych2/blob/master/runtime/ephys/ep_EPhys.m)
- `runtime/ephys/hat/`
- `TDTfun/`

### If you are changing session GUI behavior

Look first at:

- `obj/+epsych/@RunExpt/`
- any related helper GUIs in `design/` or `helpers/`

## Documentation map

- User setup guide: [Installation Guide](Installation_Guide)
- Core workflow guide: [Toolbox Overview](Toolbox_Overview)
- Session walkthrough: [RunExpt GUI overview](RunExpt_GUI_Overview)
- Stimulus and calibration overview: [Stimulus Generation](Stimulus_Generation)
- Camera and peripheral overview: [Recording and Peripherals](Recording_and_Peripherals)
- Runtime event reference: [Event Notifications](Event_Notifications)
- Class and dependency maps: [Class Map](Class_Map)
- General repository landing page: [../README](https://github.com/dstolz/epsych2/blob/master/README.md)
